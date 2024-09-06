**\* звёздочка \- обязательные пункты**  
**Версия Unity при составлении инструкции 2022.3.22f1 LTS**  
**Версия Applovin SDK при составлении инструкции 6.5.2**  
**Инструкция предназначена именно для подключения к клубному Applovin и не описывает действия для настройки личного аккаунта.**

Для начала необходимо интегрировать [Applovin SDK](https://developers.applovin.com/en/unity/overview/integration/) в ваш Unity проект.  
После интеграции перейдите в меню: **Applovin \-\> Integration Manager.**

Установите сети и удалите ненужные (если есть) как показано на скриншоте ниже:  

<img width="690" alt="image1" src="https://github.com/user-attachments/assets/b29cc7e8-2ece-4292-8176-68a95860ffeb">


Откройте в меню **Assets \-\> External Dependency Manager \-\> Android resolver \-\> Delete Resolved Libraries**, после чего в этом же меню **Force Resolve.**

Как только вы подключили Appodeal в Unity, найдите [**в данной таблице**](https://docs.google.com/spreadsheets/d/1awIJkSAygsuEw8-ttPbkXlO8hGzIhXfE7KZM3PE0FkU/edit?gid=0\#gid=0) медиацию **Appodeal** и напишите менеджеру [**Валерию**](https://t.me/lookibed) то, что указано в таблице.

Менеджер пришлет вам 

1) **Google Ad Manager Android ID** если игра для Google Play  
2) **Google Ad Manager IOS ID** если игра для App Store  
3) **AppLovin SDK Key**

**Заполните данные в соответствующие поля:**

![image2](https://github.com/user-attachments/assets/3f40e497-747d-4263-ae92-8013d5e61100)
![image3](https://github.com/user-attachments/assets/ff392724-532c-4be6-9564-e26e721ceeae)


# **Подключение MMP Firebase**

Для работы **MMP** нужен [Firebase SDK](https://firebase.google.com/download/unity) а именно **FirebaseAnalytics.unitypackage**  
Интегрируйте SDK в Unity, для работы MMP используйте метод OnRewardedAdRevenuePaidEvent из скрипта ниже.   
Не забудьте подписаться на ивент в **Start()**  
 MaxSdkCallbacks.Rewarded.OnAdRevenuePaidEvent \+= OnRewardedAdRevenuePaidEvent;  
⚠️ **MMP** нужен в случае, если вы планируете делать **свою** закупку.

# **Скрипт и методы вызова рекламы\***

Вы можете использовать следующий пример скрипта:  
⚠️ В скрипте использован **Adjust**, подключить который можно [по данной инструкции](https://docs.google.com/document/d/1jOvz4zOMNC0wtuZBmG\_5Xre0OAc2cvAN2HJc7cs-j60/edit).

```
using UnityEngine;
using UnityEngine.UI;
using AppLovinMax;
using com.adjust.sdk;

public class RewardedAdButton : MonoBehaviour
{
    public enum AdPlacementId
    {
        Dead,
        Store,
        WelcomeBack,
        LevelCompleted
    }

    \[SerializeField\] public Button rewardedAdButton;
    \[SerializeField\] public AdPlacementId PlacementId;

    private const string MaxSdkKey \= "ВАШ APPLOVIN SDK KEY";
    \[SerializeField\] private string RewardedAdUnitId \= "ВАШ AD UNIT ID";
    public event System.Action\<AdPlacementId\> OnAdCompleted;
    public event System.Action\<AdPlacementId\> OnAdSkipped;
    public event System.Action\<AdPlacementId\> OnAdFailed;

    private static RewardedAdButton \_activeButton;

    private void Start()
    {
        Debug.Log("RewardedAdButton: Start");
        MaxSdk.SetSdkKey(MaxSdkKey);
        MaxSdk.InitializeSdk();

        if (rewardedAdButton \== null)
        {
            rewardedAdButton \= GetComponent\<Button\>();
            Debug.Log("RewardedAdButton: Button component was not assigned and has been automatically found.");
        }

        rewardedAdButton.onClick.AddListener(ShowRewardedVideo);

        *// Подписка на события AppLovin*
        SubscribeToApplovinEvents();

        *// Загрузка первой рекламы*
        MaxSdk.LoadRewardedAd(RewardedAdUnitId);
    }

    private void SubscribeToApplovinEvents()
    {
        Debug.Log("RewardedAdButton: Subscribing to Applovin RewardedVideo events.");
        MaxSdkCallbacks.Rewarded.OnAdLoadedEvent \+= OnRewardedAdLoaded;
        MaxSdkCallbacks.Rewarded.OnAdLoadFailedEvent \+= OnRewardedAdFailedToLoad;
        MaxSdkCallbacks.Rewarded.OnAdDisplayFailedEvent \+= OnRewardedAdFailedToShow;
        MaxSdkCallbacks.Rewarded.OnAdHiddenEvent \+= OnRewardedAdClosed;
        MaxSdkCallbacks.Rewarded.OnAdReceivedRewardEvent \+= OnRewardedAdReceivedReward;
        MaxSdkCallbacks.Rewarded.OnAdRevenuePaidEvent \+= OnRewardedAdRevenuePaidEvent;
    }

    private void ShowRewardedVideo()
    {
        Debug.Log("RewardedAdButton: ShowRewardedVideo called.");
        if (MaxSdk.IsRewardedAdReady(RewardedAdUnitId))
        {
            Debug.Log($"RewardedAdButton: Rewarded video for placement '{PlacementId}' is ready, attempting to show.");
            \_activeButton \= this; *// Устанавливаем текущую активную кнопку*
            MaxSdk.ShowRewardedAd(RewardedAdUnitId);
        }
        else
        {
            Debug.Log("RewardedAdButton: Rewarded video is not ready.");
            OnAdFailed?.Invoke(PlacementId);
        }
    }

    private void OnRewardedAdLoaded(string adUnitId, MaxSdkBase.AdInfo adInfo)
    {
        Debug.Log("RewardedAdButton: Rewarded ad loaded.");
        rewardedAdButton.interactable \= true;
    }

    private void OnRewardedAdFailedToLoad(string adUnitId, MaxSdkBase.ErrorInfo errorInfo)
    {
        Debug.Log("RewardedAdButton: Rewarded ad failed to load with error code: " \+ errorInfo.Code);
        rewardedAdButton.interactable \= false;
        if (\_activeButton \== this)
        {
            OnAdFailed?.Invoke(PlacementId);
        }
    }

    private void OnRewardedAdFailedToShow(string adUnitId, MaxSdkBase.ErrorInfo errorInfo, MaxSdkBase.AdInfo adInfo)
    {
        Debug.Log("RewardedAdButton: Rewarded ad failed to show with error code: " \+ errorInfo.Code);
        rewardedAdButton.interactable \= true; *// Re-enable button if desired*
        if (\_activeButton \== this)
        {
            OnAdFailed?.Invoke(PlacementId);
        }
    }

    private void OnRewardedAdClosed(string adUnitId, MaxSdkBase.AdInfo adInfo)
    {
        Debug.Log("RewardedAdButton: Rewarded ad closed.");
        rewardedAdButton.interactable \= true; *// Re-enable button if desired*

        *// Reload the ad for the next time*
        MaxSdk.LoadRewardedAd(adUnitId);
    }

    private void OnRewardedAdReceivedReward(string adUnitId)
    {
        Debug.Log("RewardedAdButton: Rewarded ad received reward.");
        if (\_activeButton \== this)
        {
            OnAdCompleted?.Invoke(PlacementId);
        }
    }

    private void OnRewardedAdRevenuePaidEvent(string adUnitId, MaxSdkBase.AdInfo adInfo)
    {
        *// Rewarded ad revenue paid. Use this callback to track user revenue.*
        Debug.Log("Rewarded ad revenue paid");

        *// Ad revenue*
        double revenue \= adInfo.Revenue;

        *// Miscellaneous data*
        string countryCode \= MaxSdk.GetSdkConfiguration().CountryCode; *// "US" for the United States, etc \- Note: Do not confuse this with currency code which is "USD"\!*
        string networkName \= adInfo.NetworkName; *// Display name of the network that showed the ad (e.g. "AdColony")*
        string adUnitIdentifier \= adInfo.AdUnitIdentifier; *// The MAX Ad Unit ID*
        string placement \= adInfo.Placement; *// The placement this ad's postbacks are tied to*

        TrackAdRevenue(adInfo);
        OnAdRevenuePaidEvent(adUnitId,adInfo);
    }
    private void TrackAdRevenue(MaxSdkBase.AdInfo adInfo)
    {
        AdjustAdRevenue adjustAdRevenue \= new AdjustAdRevenue(AdjustConfig.AdjustAdRevenueSourceAppLovinMAX);

        adjustAdRevenue.setRevenue(adInfo.Revenue, "USD");
        adjustAdRevenue.setAdRevenueNetwork(adInfo.NetworkName);
        adjustAdRevenue.setAdRevenueUnit(adInfo.AdUnitIdentifier);
        adjustAdRevenue.setAdRevenuePlacement(adInfo.Placement);

        Adjust.trackAdRevenue(adjustAdRevenue);
    }

    private void OnAdRevenuePaidEvent(string adUnitId, MaxSdkBase.AdInfo impressionData)
    {
        double revenue \= impressionData.Revenue;
        var impressionParameters \= new\[\] {
            new Firebase.Analytics.Parameter("ad\_platform", "AppLovin"),
            new Firebase.Analytics.Parameter("ad\_source", impressionData.NetworkName),
            new Firebase.Analytics.Parameter("ad\_unit\_name", impressionData.AdUnitIdentifier),
            new Firebase.Analytics.Parameter("ad\_format", impressionData.AdFormat),
            new Firebase.Analytics.Parameter("value", revenue),
            new Firebase.Analytics.Parameter("currency", "USD"), *// All AppLovin revenue is sent in USD*
};
        Firebase.Analytics.FirebaseAnalytics.LogEvent("ad\_impression", impressionParameters);
    }

    private void OnDestroy()
    {
        MaxSdkCallbacks.Rewarded.OnAdLoadedEvent \-= OnRewardedAdLoaded;
        MaxSdkCallbacks.Rewarded.OnAdLoadFailedEvent \-= OnRewardedAdFailedToLoad;
        MaxSdkCallbacks.Rewarded.OnAdDisplayFailedEvent \-= OnRewardedAdFailedToShow;
        MaxSdkCallbacks.Rewarded.OnAdHiddenEvent \-= OnRewardedAdClosed;
        MaxSdkCallbacks.Rewarded.OnAdReceivedRewardEvent \-= OnRewardedAdReceivedReward;
        MaxSdkCallbacks.Rewarded.OnAdRevenuePaidEvent \+= OnRewardedAdRevenuePaidEvent;

        Debug.Log("RewardedAdButton: Unsubscribed from Applovin RewardedVideo events.");
    }
}
```

**⚠️**Данное решение представлено для ознакомления вы можете использовать свой код или менять этот скрипт в соответствие с вашими ожиданиями 

# **Настройка Google Play / App Store\***

Заходим в Google Play / AppStore, выбираем игру и добавляем вписываем сайт **https://gardenofdreams.games/**

**⚠️ Это нужно чтобы реклама показывалась без ограничений (если интересно, гуглите app ads.txt)**

![image4](https://github.com/user-attachments/assets/94aa2a97-5017-4692-8f23-e1e5b40653d1)
![image5](https://github.com/user-attachments/assets/5b8ee2a6-c860-4242-a52d-9be8cdcfbba6)

✅ Готово.

# **После выпуска в сторы\***

Как только ваша игра выйдет в Google Play / App Store напишите [**Валере**](https://t.me/lookibed) и скиньте **ссылку на игру**, для того чтобы мы дозаполнили ваш Applovin аккаунт.

# **Креативы для закупки**

Все сделали и написали своему менеджеру заботы? Круто\!  
Подготовьте креативы для бесплатной закупки на 100$\!  
[Подробнее о том как подключать](https://docs.google.com/document/d/1\_G0NYd5653djZLde1Y1aGM2Mn2JKE3CJig25dzdwmYw/edit?usp=sharing)   
**\*Для запуска креативов обязательны вертикальный и горизонтальный формат**

# **Если возникли проблемы**

1\. Убедитесь что у вас используются актуальные настройки вашего редактора Unity  
**Edit \-\> Preferences \-\> External Tools**  

![image6](https://github.com/user-attachments/assets/ba458c71-97c3-4d4a-9b3a-36eadca95440)

Снимите галочки с каждого из параметра представленного в этом скриншоте и убедитесь что путь указанный в полях соответствует пути при активированных галочках после чего вновь активируйте галки как показано на скриншоте .

2\. Перепроверьте установлен ли **Android Build Support** и **IOS Build Support** в **Unity Hub**.  

![image7](https://github.com/user-attachments/assets/93d200a1-48bf-48e3-a350-1e5f5842051a)
<img width="816" alt="image8" src="https://github.com/user-attachments/assets/abde0fb8-bf5d-41b2-ad1f-d69233c0db4d">

3\. Установите параметр **Minimum API Level** **API level 22**.  
Установите параметр **Target API Level** не ниже **API level 33\.**  

![image9](https://github.com/user-attachments/assets/95ea420c-cbd7-426a-b20c-1a24591ea0d6)

4\. При отладке подключите ваше устройство к **Unity**. Используйте **Android Logcat** для отладки работы вашего приложения.