# **Подключение Appodeal\***

**\* звёздочка \- обязательные пункты**  
**Версия Unity при составлении инструкции 2022.3.22f1 LTS**  
**Версия Appodeal SDK при составлении инструкции 3.3.1**  
**Инструкция предназначена именно для подключения к клубному Appodeal и не описывает действия для настройки личного аккаунта.**

Перед подключением:

1. [**Интегрируйте Appodeal SDK в Unity**](https://docs.appodeal.com/ru/unity/get-started\#%D1%88%D0%B0%D0%B3-1-%D1%83%D1%81%D1%82%D0%B0%D0%BD%D0%BE%D0%B2%D0%B8%D1%82%D0%B5-sdk) **(Шаг 1\. Установите SDK)**   
   **⚠️ Используйте UPM Distribution**  
2. [**Добавьте метод инициализации Appodeal**](https://docs.appodeal.com/ru/unity/get-started\#%D1%88%D0%B0%D0%B3-3-%D0%B8%D0%BD%D0%B8%D1%86%D0%B8%D0%B0%D0%BB%D0%B8%D0%B7%D0%B8%D1%80%D1%83%D0%B9%D1%82%D0%B5-sdk) **(Шаг 3\. Инициализируйте SDK)**  
3. [**Добавьте методы вызова рекламы в вашем коде**](https://docs.appodeal.com/ru/unity/get-started\#%D1%88%D0%B0%D0%B3-4-%D0%BD%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D1%82%D0%B5-%D1%82%D0%B8%D0%BF%D1%8B-%D1%80%D0%B5%D0%BA%D0%BB%D0%B0%D0%BC%D1%8B) **(Шаг 4\. Настройте типы реклам)**

**Шаг 2\. Настройка проекта** будет описан ниже

Как только вы подключили Appodeal в Unity, найдите [**в данной таблице**](https://docs.google.com/spreadsheets/d/1awIJkSAygsuEw8-ttPbkXlO8hGzIhXfE7KZM3PE0FkU/edit?gid=0\#gid=0) медиацию **Appodeal** и напишите менеджеру [**Валерию**](https://t.me/lookibed) то, что указано в таблице.

Менеджер заботы пришлет вам **Admob ID**. Вставьте его в соответствующее окно в Unity-проекте, как показано ниже на скриншоте.   
Если ваша игра только под Android, то оставьте поле iOS пустым.  
Если ваша игра только под iOS, то оставьте поле Android пустым.

Зайдите в **Appodeal \-\> Appodeal Settings**.   
**Поставьте выделенные красным галочки** также как на скриншоте. Остальные можно поставить на свое усмотрение.

![image1](https://github.com/user-attachments/assets/192e4d57-bc10-4356-b499-bdf0d4d148b8)


Зайдите в **Appodeal \-\> Dependency Manager**.  
В этом же окошке проверьте **все ли сети подключены**.   
Должны быть подключены все, как на скриншотах ниже:

![image2](https://github.com/user-attachments/assets/8cebb8f9-da45-4ea0-9132-0201316dcaf5)
![image3](https://github.com/user-attachments/assets/8f9ee022-cda5-4b77-8192-9ce92d9e2405)
![image4](https://github.com/user-attachments/assets/f3b51ece-ab04-4abf-9285-a6dca35a48c1)
![image5](https://github.com/user-attachments/assets/024a9491-63c6-419b-bf09-a2158ab2e1b7)


# **Запросите доступ к личному кабинету\***

Для этого запросите обратитесь к **менеджеру заботы**. Пришлите повторно:

* Ссылку на игру (или bundle id если игра не выложена на стор)  
* Google почту

Как только менеджер заботы уведомит вас что **доступ выдан**, зайдите в личный кабинет Appodeal в раздел [**Приложения**](https://app.appodeal.com/apps)**.** Откройте окно **All My Apps.**  
В списке должен быть email: **grishakof@gmail.com**  

![image6](https://github.com/user-attachments/assets/cc813b05-390d-46ff-9374-3c08db399e60)
![image7](https://github.com/user-attachments/assets/5570b5d6-9638-4294-ac1f-87f80061510a)


# Включение тестового режима

Для теста рекламы желательно включить тестовый режим.  
Зайдите в личный кабинет Appodeal в раздел [**Приложения**](https://app.appodeal.com/apps) и выберите нужное.  
Выбираем вкладку **Общее**, скролим вниз до **Расширенных настроек**  

![image8](https://github.com/user-attachments/assets/84abd7bf-fff1-4f84-854e-68e44f5fa042)

**Тестовый режим** \-\> **Включен**  

![image9](https://github.com/user-attachments/assets/40d45754-0e3d-436d-8c77-bbe49b44635e)


Проверьте всплывает ли **тестовая реклама Appodeal** **на вашем мобильном устройстве**.  
**⚠️ Не забудьте выключить тестовый режим после теста\!**

**Если все работает, то пришлите менеджеру заботы скриншоты ваших подключенных сетей.**

# **Настройка Google Play / App Store\***

Заходим в Google Play / AppStore, выбираем игру и добавляем вписываем сайт **https://gardenofdreams.games/**

**⚠️ Это нужно чтобы реклама показывалась без ограничений (если интересно, гуглите app ads.txt)**

![image10](https://github.com/user-attachments/assets/764b4e43-1502-4f13-ab4e-bf264fbb4d42)
![image11](https://github.com/user-attachments/assets/10d880b2-8f85-49c3-b2cd-299c369500be)


# **Подключение MMP Adjust**

**Adjust идет вместе с SDK Appodeal**.  
Просто убедитесь что у вас стоит галочка рядом с Adjust:  

![image12](https://github.com/user-attachments/assets/9df3b974-fdfc-4f47-8625-0719f5acd8cc)

⚠️ **MMP** нужен в случае, если вы планируете делать **свою** или **бесплатную клубную закупку** на 100$.

# **После выпуска в сторы\***

Как только ваша игра выйдет в Google Play / App Store напишите [**Валерию**](https://t.me/lookibed) и скиньте **ссылку на игру**, для того чтобы мы дозаполнили ваш Appodeal аккаунт.

# **Подключение In-App**

Подключите **In-App по [инструкции](https://docs.google.com/document/d/1J6BwLExpKWy3KjMa0kj\_hG3VWleOD9eHPzfSHBgY4rA/edit)** (пропускай если тебе In-App тебе пока не нужны)  
После окончания напишите своему менеджеру заботы.

# **Креативы для закупки**

Все сделали и написали своему менеджеру заботы? Круто\!  
Подготовьте креативы для бесплатной закупки на 100$\!  
[Подробнее о том как подключать](https://docs.google.com/document/d/1\_G0NYd5653djZLde1Y1aGM2Mn2JKE3CJig25dzdwmYw/edit?usp=sharing)  
**\*Для запуска креативов обязательны вертикальный и горизонтальный формат**

# **Если возникли проблемы**

1\. Если тесте на мобильном устройстве реклама не всплывает:

- Обратитесь к менеджеру заботы

2\. Если что-то не работает:

- Обратитесь к разделу [Возможные неполадки](https://docs.appodeal.com/ru/unity/get-started\#%D0%B2%D0%BE%D0%B7%D0%BC%D0%BE%D0%B6%D0%BD%D1%8B%D0%B5-%D0%BD%D0%B5%D0%BF%D0%BE%D0%BB%D0%B0%D0%B4%D0%BA%D0%B8)  
- Попробуйте полностью переустановить EDM и Appodeal (в Package Manager и в поиске проекта не должно быть его упоминаний)