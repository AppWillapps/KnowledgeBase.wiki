**\* звёздочка \- обязательные пункты**  
**Версия Unity при составлении инструкции 2022.3.22f1 LTS**  
**Версия In App Purchasing SDK при составлении инструкции 4.11.0**

Для начала необходимо создать проект для использования сервисов Unity.   
Для этого переходим в меню: **Services \-\> General Settings**  
Выбираем организацию, если у вас ее нет, необходимо войти в аккаунт [по ссылке](https://id.unity.com/), нажать на кнопку **Организация (Organizations)** и создать организацию.

⚠️ Организация нужна лишь для **корректной работы Unity и сервисов**. Вы не создадите себе нажатием 2-3 клавиш юр. лицо или вторую Blizzard, никаких денег с вас требовать не будут.

![image1](https://github.com/user-attachments/assets/cd6e4aa7-d2b6-44a0-af5a-a4a37220bff9)

Выбираем пункт **Create a new cloud project**, если проект до этого не создавали

![image2](https://github.com/user-attachments/assets/887a37db-a588-4dbf-bd51-19fd04ddc340)

После создания не забываем ответить на вопрос **Ориентирована ли ваша игра преимущественно на детей меньше 13 лет.**

![image3](https://github.com/user-attachments/assets/1a87b0f1-136d-4069-8d43-b7a58faf845a)

Далее открываем Package Manager через меню: **Window \-\> General \-\> Services.**  
Ищем категорию **Game Economy**, выбираем там **In App Purchasing** и нажимаем кнопочку **Install.**

![image4](https://github.com/user-attachments/assets/2298cebc-1264-4822-ad99-f249cc912bde)

Как установили, жмем кнопку **Configure** и включаем In App.

![image5](https://github.com/user-attachments/assets/3f648fb4-fbf9-421c-9248-a4a83b96bc9b)

✅ Круто\! Сервис включен блин.

# Подключаем In-App к кнопке\*

Далее в проекте создаем кнопку по нажатию которой у вас будет совершаться покупка.

![image6](https://github.com/user-attachments/assets/a5ef7052-3f5b-4906-a2f0-44c5ffe285f7)

На кнопку (или куда угодно) кидаем компонент **IAP Button**

![image7](https://github.com/user-attachments/assets/194051d2-ab74-495f-a357-d8fad9284972)

Далее жмем на компоненте кнопку **IAP Catalog** и открывается окно настройки ваших ин-апов. Сюда добавляем ваш инап, смотря какой вам нужен.

* **Consumable** \- многоразовая покупка, например **\+100 монет**  
* **Non Consumable** \- единоразовая покупка, например **Отключение рекламы**  
* **Subscription** \- подписка, например **Battle Pass**

![image8](https://github.com/user-attachments/assets/ede3e0ef-c08f-4246-8bf1-eec8086339c0)

Далее настраиваем ваш InApp. Если вы разрабатываете под App Store, то необходимо добавить в **Store ID Override** ID-шник отличный от главного (в данном случае Buy100Coins) из\-за мудреной политики Apple. Можно просто добавить “\_apple”.

![image9](https://github.com/user-attachments/assets/abe3319d-e11f-478e-9c45-5735482776b0)

Вы также можете добавить **Локализацию** для вашей покупки нажатием на плюсик.

![image10](https://github.com/user-attachments/assets/bcff6e76-228b-44d1-95d2-cf9092c0bf7e)

После того как добавили ваши инапы не забудьте подключить логику покупки и ошибки покупки к вашему скрипту. Также укажите кнопку в компоненте **IAP Button**.  
После этих действий **IAP Button** будет выглядеть примерно так.

![image11](https://github.com/user-attachments/assets/3cb0c174-cdb1-4f6e-a2f3-9a6ca614a17b)

Также не забываем написать **скрипт для работы инапов**.  
В скрипте нужно будет также **инициализировать инапы**.

Ниже представлен простейший пример:

```
using UnityEngine;
using UnityEngine.Purchasing;

namespace IAPTutorial
{
    public class MegaCoolIapSdk : MonoBehaviour
    {
        private readonly string \_buy100CoinsId \= "Buy100Coins";
        private int \_coins \= 0;


        private void Start()
        {
            var builder \= ConfigurationBuilder.Instance(StandardPurchasingModule.Instance());
            builder.AddProduct(\_buy100CoinsId, ProductType.Consumable);

            UnityPurchasing.Initialize(null, builder);
        }

        public void Add100Coins()
        {
            \_coins \+= 100;
        }

        public void ShowBuyError()
        {
            Debug.Log("Error");
        }
    }
}
```

По хорошему надо изучить видео, различные статьи и написать более продвинутый скрипт)

# Подключение в Google Play\*

Оп-оп, последний шаг, чуть-чуть осталось\!  
Заходим в консоль, открываем вкладку **Контент для продажи** и жмем кнопку **Создать товар**

![image12](https://github.com/user-attachments/assets/e935b049-3e11-4efd-a9e6-8a498985191a)

В панели добавляем товары, которые добавляли ранее в Unity. Важно чтобы **ID, Имя и Описание** совпадали с тем, что вы сделали в юнити.

![image13](https://github.com/user-attachments/assets/e6514fc8-037e-4520-b6cd-b9a79f08a426)

✅ Всё\! Далее можете тестировать работу ваших инапов.