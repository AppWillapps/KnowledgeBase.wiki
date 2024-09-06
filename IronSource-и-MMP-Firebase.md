# **Подключение IronSource SDK\***

**\* звёздочка \- обязательные пункты**  
**Версия Unity при составлении инструкции 2022.3.22f1 LTS**  
**Версия IronSource SDK при составлении инструкции 8.0.0**  
**Инструкция предназначена именно для подключения к клубному IronSource и не описывает действия для настройки личного аккаунта.**

Подключите **Ads Mediation** из **Package Manager** в разделе **Unity Registry.**

![image1](https://github.com/user-attachments/assets/a751367c-b466-42a3-b066-09bacef0e32d)
![image2](https://github.com/user-attachments/assets/05c573ad-fcbf-4a31-a553-dd6847e08980)
![image3](https://github.com/user-attachments/assets/98682a2a-3cb3-40bd-a714-69ad49b3b4f6)


Если ваш проект не подключен к сервисам Unity, то нужно будет перейти в **Project Settings** и выбрать **организацию**. Если у вас **нет организации**, [создайте её тут](https://id.unity.com/).

![image4](https://github.com/user-attachments/assets/de073185-f1c6-4e8b-8174-d1c932d5bc43)


После подключения проекта к сервисам не забываем ответить на вопрос **Ориентирована ли ваша игра преимущественно на детей меньше 13 лет.**

![image5](https://github.com/user-attachments/assets/d13e68b3-7831-472d-8fc0-9b51bfefce46)


Далее перейдите в **Ads Mediation \-\> Network Manager**. Откроется окно с рекламами сетками. Установите сети в соответствии с скриншотом ниже:

![image6](https://github.com/user-attachments/assets/697c9c02-c97f-47f5-9164-f4cf2738433c)


Откройте в меню **Assets \-\> External Dependency Manager \-\> Android resolver \-\> Delete Resolved Libraries**, после чего в этом же меню **Force Resolve.**

Как только вы подключили Appodeal в Unity, найдите [**в данной таблице**](https://docs.google.com/spreadsheets/d/1awIJkSAygsuEw8-ttPbkXlO8hGzIhXfE7KZM3PE0FkU/edit?gid=0\#gid=0) медиацию **Appodeal** и напишите менеджеру [**Валерию**](https://t.me/lookibed) то, что указано в таблице.

Менеджер пришлет вам 

1) **Admob Android ID** если игра для Google Play  
2) **Admob IOS ID** если игра для App Store  
3) **Android App Key** если игра для Google Play  
4) **IOS App Key** если игра  для App Store

Добавьте их в соответствии с скриншотами ниже.  
⚠️ Не забудьте поставить галочки **Enable Ironsource SDK Init API** и **Enable Admob\!**

![image7](https://github.com/user-attachments/assets/28b0fd2d-1633-4e73-a6bd-5a491d3dc254)
![image8](https://github.com/user-attachments/assets/97711961-5c42-449d-ab61-b7767ced7a09)


# **Подключение MMP Firebase**

Для работы **MMP** нужен [Firebase SDK](https://firebase.google.com/download/unity) а именно **FirebaseAnalytics.unitypackage**  
Интегрируйте SDK в Unity, для работы MMP используйте метод ImpressionSuccessEvent из скрипта ниже.   
Не забудьте подписаться на ивент в **Start()**  
 IronSourceEvents.onImpressionSuccessEvent \+= ImpressionSuccessEvent;  
⚠️ **MMP** нужен в случае, если вы планируете делать **свою** закупку.

# **Скрипт и методы вызова рекламы\***

Создайте пустой **Game Object** на сцене, назовите его “**AdsMediation**”.  
Создайте новый скрипт “**AdsMediation**”.

![image9](https://github.com/user-attachments/assets/3421e0c0-db28-4b11-a677-e3ce4f7f2e97)

Вы можете использовать следующий пример скрипта:  
В данном скрипте есть метод **DontDestroyOnLoad**, поэтому достаточно будет расположить его в меню и при загрузке других сцен объект “**AdsMediation**” не будет разрушаться.  
⚠️ Если вы не используете MMP Firebase, удалите упоминания о нём из кода.

```
using Firebase.Analytics;
using UnityEngine;

public class AdsMediation : MonoBehaviour
{
    public static AdsMediation Instance;

    public void Start()
    {

\#if UNITY\_ANDROID
        string appKey \= "Ваш ключ ID IronSource полученный во втором шаге настоящей инструкции"; // Android
\#elif UNITY\_IPHONE
        string appKey \= "Ваш ключ ID IronSource полученный во втором шаге настоящей инструкции"; // IOS
\#else
        string appKey \= "Ваш ключ ID IronSource полученный во втором шаге настоящей инструкции"; // Другие платформы
\#endif

        Debug.Log("unity-script: IronSource.Agent.validateIntegration");
        IronSource.Agent.validateIntegration();

        Debug.Log("unity-script: unity version" \+ IronSource.unityVersion());

        // SDK init
        Debug.Log("unity-script: IronSource.Agent.init");

        IronSource.Agent.init(appKey);
        IronSource.Agent.init(IronSourceAdUnits.BANNER);
        IronSource.Agent.init(IronSourceAdUnits.REWARDED\_VIDEO);
        IronSource.Agent.init(IronSourceAdUnits.INTERSTITIAL);
        IronSourceEvents.onImpressionSuccessEvent \+= ImpressionSuccessEvent;

        InitReward();
        InitBanner();
        InitInterstitial();
    }

    public void ShowRewardVideo()
    {
        Debug.Log("SHOW REWARD");

        if (IronSource.Agent.isRewardedVideoAvailable())
        {
            IronSource.Agent.showRewardedVideo();
        }
        else
        {
            IronSource.Agent.loadRewardedVideo();
        }
    }

    public void ShowInterstitialAd()
    {
        Debug.Log("SHOW INTERSTITIAL");

        if (IronSource.Agent.isInterstitialReady())
        {
            IronSource.Agent.showInterstitial();
        }
        else
        {
            IronSource.Agent.loadInterstitial();
        }

    }

    private void Awake()
    {
        if (Instance \!= null)
        {
            Destroy(gameObject);
            return;
        }
        else
        {
            Instance \= this;
        }

        Debug.Log("ADS initialized");

        DontDestroyOnLoad(gameObject);
    }

    private void InitBanner()
    {
        IronSourceEvents.onBannerAdLoadFailedEvent \+= BannerAdLoadFailedEvent;
        IronSourceEvents.onBannerAdScreenDismissedEvent \+= BannerAdScreenDismissedEvent;
    }

    private void InitInterstitial()
    {
        IronSourceEvents.onInterstitialAdLoadFailedEvent \+= InterstitialAdLoadFailedEvent;
        IronSourceEvents.onInterstitialAdShowFailedEvent \+= InterstitialAdShowFailedEvent;
        IronSourceEvents.onInterstitialAdClosedEvent \+= InterstitialAdClosedEvent;
        IronSourceEvents.onInterstitialAdOpenedEvent \+= InterstitialAdOpenedEvent;
    }

    private void InitReward()
    {
        IronSourceEvents.onRewardedVideoAdShowFailedEvent \+= RewardedVideoAdShowFailedEEvent;
        IronSourceEvents.onRewardedVideoAdStartedEvent \+= RewardedVideoAdStartedEvent;
        IronSourceEvents.onRewardedVideoAdOpenedEvent \+= RewardedVideoAdOpenedEvent;
        IronSourceEvents.onRewardedVideoAdEndedEvent \+= RewardedVideoAdEndedEvent;
        IronSourceEvents.onRewardedVideoAdClosedEvent \+= RewardedVideoAdClosedEvent;
        IronSourceEvents.onRewardedVideoAdLoadFailedEvent \+= RewardedVideoAdLoadFailedEvent;
    }

    private void ImpressionSuccessEvent(IronSourceImpressionData impressionData)
    {
        if (impressionData \!= null)
        {
            Parameter\[\] AdParameters \={
                    new Parameter("ad\_platform","ironSource"),
                    new Parameter("ad\_source",impressionData.adNetwork),
                    new Parameter("ad\_unit\_name",impressionData.adUnit),
                    new Parameter("ad\_format",impressionData.instanceName),
                    new Parameter("currency","USD"),
                    new Parameter("value",(double)impressionData.revenue)
            };
            FirebaseAnalytics.LogEvent("ad\_impression", AdParameters);
        }
        if (impressionData \!= null)
        {
            Parameter\[\] AdParameters \={
                    new Parameter("ad\_platform","ironSource"),
                    new Parameter("ad\_source",impressionData.adNetwork),
                    new Parameter("ad\_unit\_name",impressionData.adUnit),
                    new Parameter("ad\_format",impressionData.instanceName),
                    new Parameter("currency","USD"),
                    new Parameter("value",(double)impressionData.revenue)
            };
            FirebaseAnalytics.LogEvent("ad\_iron\_source", AdParameters);
        }
    }

    private void OnApplicationPause(bool isPaused)
    {
        IronSource.Agent.onApplicationPause(isPaused);
    }

    private void BannerAdScreenDismissedEvent()
    {
        Debug.Log("failed to load banner");
        Invoke("CreateAndLoad\_Banner", 2);
    }

    void BannerAdLoadFailedEvent(IronSourceError error)
    {
        Invoke("CreateAndLoad\_Banner", 2.5f);
    }


    private void InterstitialAdOpenedEvent()
    {
        Time.timeScale \= 0;
        AudioListener.volume \= 0;
    }

    private void InterstitialAdShowFailedEvent(IronSourceError obj)
    {
        Time.timeScale \= 1;
        AudioListener.volume \= 1;

        Debug.Log("failed to show interstition");
        LoadInterstitial();
    }

    private void InterstitialAdLoadFailedEvent(IronSourceError obj)
    {
        Debug.Log("failed to load interstitial");
    }

    private void InterstitialAdClosedEvent()
    {
        Time.timeScale \= 1;
        AudioListener.volume \= 1;

        Debug.Log("interstitial closed");
        LoadInterstitial();
    }

    private void RewardedVideoAdOpenedEvent()
    {
        Time.timeScale \= 0;
        AudioListener.volume \= 0;

        Debug.Log("Rewarded ad opened");
    }

    private void RewardedVideoAdEndedEvent()
    {
        Debug.Log("reward video ended");
        LoadRewardVideo();
    }

    private void RewardedVideoAdStartedEvent()
    {
        Time.timeScale \= 0;
        AudioListener.volume \= 0;

        Debug.Log("Rewarded ad displayed");
    }

    private void RewardedVideoAdShowFailedEEvent(IronSourceError obj)
    {
        Time.timeScale \= 1;
        AudioListener.volume \= 1;

        Debug.Log("Failed to show reward video");
        LoadRewardVideo();
    }

    private void RewardedVideoAdClosedEvent()
    {
        Time.timeScale \= 1;
        AudioListener.volume \= 1;

        Debug.Log("reward video was closed");
        LoadRewardVideo();
    }

    private void RewardedVideoAdLoadFailedEvent(IronSourceError obj)
    {
        Debug.Log("Failed to load reward video");
    }

    private void LoadRewardVideo()
    {
        if (\!IronSource.Agent.isRewardedVideoAvailable())
            IronSource.Agent.loadRewardedVideo();
    }

    private void LoadInterstitial()
    {
        if (\!IronSource.Agent.isInterstitialReady())
            IronSource.Agent.loadInterstitial();
    }
}
```

Данное решение представлено для ознакомления вы можете использовать свой код или менять этот скрипт в соответствие с вашими ожиданиями 

Теперь вы можете вызывать методы для отображения рекламы из скрипта представленного выше, достаточно обратиться к классу **AdsMediation** и выбрать нужный вам метод, например так:

```
using UnityEngine;

public class TestAdsShow : MonoBehaviour
{
   public void ShowTestAdsReward()
    {
        AdsMediation.Instance.ShowRewardVideo();
    }

    public void ShowTestAdsInterstitial()
    {
        AdsMediation.Instance.ShowInterstitialAd();
    }
}
```

✅ Теперь вы можете разместить и вызывать методы этого скрипта на любой из **Button** на вашем Canvas и протестировать работу вашей рекламной медиации.  
⚠️ В редакторе **Unity** реклама **отображена не будет**, используйте **Debug.Log()**; для отслеживания статуса рекламных объявленийю.  
⚠️Инициализация сервисов IronSource происходит не сразу\! Перед тем как запустить рекламу подождите 30-60 сек.

# **Запросите доступ к личному кабинету\***

Для этого запросите обратитесь к **менеджеру заботы**. Пришлите повторно:

* Ссылку на игру (или bundle id если игра не выложена на стор)  
* Google почту

Как только менеджер заботы уведомит вас что **доступ выдан**, зайдите в [**личный кабинет IronSource**](https://platform.ironsrc.com/partners/dashboard) и проверьте что ваша игра появилась в списке игр.

# Включение тестового режима

Для теста рекламы желательно включить тестовый режим.  
Зайдите в личный кабинет IronSource и откройте пункт [**SDK networks**](https://platform.ironsrc.com/partners/next/mediation/setup).  
В списке рекламных сетей находим **IronSource**, нажимаем на редактирование (карандаш)  
 
<img width="690" alt="image10" src="https://github.com/user-attachments/assets/11a7a948-27c4-40d7-81e6-60a4cf5caf95">

В открывшимся окне активируем **Test Mode** для **нужных вам типов рекламы**  
Вкладки с ними показаны ниже на скриншоте: Rewarded Video / Interstitial / Banner  

<img width="816" alt="image11" src="https://github.com/user-attachments/assets/c39327a7-22b9-437e-8d1a-fb38cd37af95">


# **Настройка Google Play / App Store\***

Заходим в Google Play / AppStore, выбираем игру и добавляем вписываем сайт **https://gardenofdreams.games/**

**⚠️ Это нужно чтобы реклама показывалась без ограничений (если интересно, гуглите app ads.txt)**

![image12](https://github.com/user-attachments/assets/5bdd1be3-c553-4d73-9994-f491d5d00aa6)

![image13](https://github.com/user-attachments/assets/2fcc440e-e4c3-45d2-b5b9-694eae48d809)

# **После выпуска в сторы\***

Как только ваша игра выйдет в Google Play / App Store напишите [**Валере**](https://t.me/lookibed) и скиньте **ссылку на игру**, для того чтобы мы дозаполнили ваш IronSource аккаунт.

# **Креативы для закупки**

Все сделали и написали своему менеджеру заботы? Круто\!  
Подготовьте креативы для бесплатной закупки на 100$\!  
[Подробнее о том как подключать](https://docs.google.com/document/d/1\_G0NYd5653djZLde1Y1aGM2Mn2JKE3CJig25dzdwmYw/edit?usp=sharing)   
**\*Для запуска креативов обязательны вертикальный и горизонтальный формат**

# **Если возникли проблемы**

1\. Убедитесь что у вас используются актуальные настройки вашего редактора Unity  
**Edit \-\> Preferences \-\> External Tools**  

![image14](https://github.com/user-attachments/assets/4ce93357-2090-4b29-97b6-b9c27bcf5c31)


Снимите галочки с каждого из параметра представленного в этом скриншоте и убедитесь что путь указанный в полях соответствует пути при активированных галочках после чего вновь активируйте галки как показано на скриншоте .

2\. Перепроверьте установлен ли **Android Build Support** и **IOS Build Support** в **Unity Hub**.  

![image15](https://github.com/user-attachments/assets/47a82874-ed4a-4586-adae-5625416888bb)
![image16](https://github.com/user-attachments/assets/54715585-f103-484c-bc81-786b63f5eac8)

3\. Установите параметр **Minimum API Level** **API level 22**.  
Установите параметр **Target API Level** не ниже **API level 33\.**  

![image17](https://github.com/user-attachments/assets/5dff470a-7793-4f5f-aeb7-c3e1e4aaa00b)

4\. При отладке подключите ваше устройство к **Unity**. Используйте **Android Logcat** для отладки работы вашего приложения.

5\. В случае если реклама не отображается, создайте на сцене для тестирования пустой объект и разместите на нем данный скрипт 

``` 
using System.Collections.Generic;
using UnityEngine;

/// \<summary\>
/// A console to display Unity's debug logs in-game.
/// \</summary\>
public class Console : MonoBehaviour
{
	struct Log
	{
		public string message;
		public string stackTrace;
		public LogType type;
	}

	/// \<summary\>
	/// The hotkey to show and hide the console window.
	/// \</summary\>
	public KeyCode toggleKey \= KeyCode.BackQuote;

	List\<Log\> logs \= new List\<Log\>();
	Vector2 scrollPosition;
	\[SerializeField\] bool show;
	bool collapse;

	public string stringToEdit;
	// Visual elements:

	static readonly Dictionary\<LogType, Color\> logTypeColors \= new Dictionary\<LogType, Color\>()
	{
		{ LogType.Assert, Color.white },
		{ LogType.Error, Color.red },
		{ LogType.Exception, Color.red },
		{ LogType.Log, Color.white },
		{ LogType.Warning, Color.yellow },
	};

	const int margin \= 20;

	Rect windowRect \= new Rect(margin, margin, Screen.width \- (margin \* 2), Screen.height \- (margin \* 2));
	Rect titleBarRect \= new Rect(0, 0, 10000, 20);
	GUIContent clearLabel \= new GUIContent("Clear", "Clear the contents of the console.");
	GUIContent collapseLabel \= new GUIContent("Collapse", "Hide repeated messages.");

    \[System.Obsolete\]
    void OnEnable()
	{
		Application.RegisterLogCallback(HandleLog);
	}

    \[System.Obsolete\]
    void OnDisable()
	{
		Application.RegisterLogCallback(null);
	}

	void Update()
	{
		if (Input.GetKeyDown(toggleKey))
		{
			show \= \!show;
		}
	}

	void OnGUI()
	{
		if (\!show)
		{
			return;
		}

		windowRect \= GUILayout.Window(123456, windowRect, ConsoleWindow, "Console");
		stringToEdit \= GUI.TextField(new Rect(10, 10, 200, 20), stringToEdit, 25);

        if (Input.GetKeyDown(KeyCode.KeypadEnter))
        {
			//SteamLobby.Instance.LoginToLobby((SteamId)UInt64.Parse(stringToEdit));
		}
	}

	/// \<summary\>
	/// A window that displayss the recorded logs.
	/// \</summary\>
	/// \<param name="windowID"\>Window ID.\</param\>
	void ConsoleWindow(int windowID)
	{
		scrollPosition \= GUILayout.BeginScrollView(scrollPosition);

		// Iterate through the recorded logs.
		for (int i \= 0; i \< logs.Count; i++)
		{
			var log \= logs\[i\];

			// Combine identical messages if collapse option is chosen.
			if (collapse)
			{
				var messageSameAsPrevious \= i \> 0 && log.message \== logs\[i \- 1\].message;

				if (messageSameAsPrevious)
				{
					continue;
				}
			}

			GUI.contentColor \= logTypeColors\[log.type\];
			GUILayout.Label(log.message);
		}

		GUILayout.EndScrollView();

		GUI.contentColor \= Color.white;

		GUILayout.BeginHorizontal();

		if (GUILayout.Button(clearLabel))
		{
			logs.Clear();
		}

		collapse \= GUILayout.Toggle(collapse, collapseLabel, GUILayout.ExpandWidth(false));

		GUILayout.EndHorizontal();

		// Allow the window to be dragged by its title bar.
		GUI.DragWindow(titleBarRect);
	}

	/// \<summary\>
	/// Records a log from the log callback.
	/// \</summary\>
	/// \<param name="message"\>Message.\</param\>
	/// \<param name="stackTrace"\>Trace of where the message came from.\</param\>
	/// \<param name="type"\>Type of message (error, exception, warning, assert).\</param\>
	void HandleLog(string message, string stackTrace, LogType type)
	{
		logs.Add(new Log()
		{
			message \= message,
			stackTrace \= stackTrace,
			type \= type,
		});
	}
}
```

Установите поле **bool show** в статус **True** после чего скомпилируйте приложение, запустите его, вызовите методы для отображения рекламных объявлений, сделайте скриншот экрана, отправьте скриншот вашему менеджеру заботы.

Если вы **по прежнему испытываете проблемы** с билдом проекта, создайте новый чистый проект и повторите шаги указанные в настоящей инструкции  