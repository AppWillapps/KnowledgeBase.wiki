**ВАЖНО ⚠️** Перед началом интеграций **SDK Adjust** в проекте обязательно нужно полностью   
снести **SDK Applovin** и все ее следы. В противном случае \- **могут быть ошибки\!**

1. Добавьте **[SDK Adjust](https://help.adjust.com/en/article/get-started-unity-sdk)** в ваш Unity проект. Настройте [инициализацию Adjust SDK](https://dev.adjust.com/en/sdk/unity/#integrate-the-sdk)

**ВАЖНО ⚠️** Для версий плагина выше SDK v5 следующий шаг выполнять не нужно. Библиотека SDK Signature по умолчанию включена в SDK v5.

2. Скачайте последнюю версию плагина [**Signature V3**](https://github.com/adjust/adjust\_signature\_sdk/releases) в ваш Unity проект.

**Для Android:**   
Скачайте файл формата **.aar** (adjust-android-signature-X.XX.X.aar)  
Разместите файл по следующему пути: **Assets/Adjust/Android**  
**Для iOS:** Скачайте файл формата **.a** (AdjustSigSdk-iOS-Static-X.XX.X.a.zip)  
Разместите файл по следующему пути: **Assets/Adjust/iOS**  
Если у вас есть какие-то вопросы по поводу плагина, можно посмотреть [подробную инструкцию](https://drive.google.com/file/d/18cdKwrTJgPyx526FZ9\_40R1ev8dZm0kF/view).

3.  **Для Android** добавьте [следующие API](https://help.adjust.com/en/article/get-started-unity-sdk\#set-up-android-devices):  
* [Google Play Services](https://help.adjust.com/en/article/get-started-unity-sdk\#add-google-play-services) – для использования Google Advertising ID  
* [Google Play Referrer API](https://help.adjust.com/en/article/get-started-unity-sdk\#set-up-install-referrer) – для привязывания установки приложения к источнику. 

**Для iOS** добавьте [следующие фреймворки](https://help.adjust.com/en/article/get-started-unity-sdk\#build-your-app):

* **AdServices.framework** – для отслеживания поисковой рекламы Apple.  
* **AdSupport.framework** – для считывания идентификатора устройства.  
* **AppTrackingTransparency.framework** – для запроса согласия пользователя на отслеживание.  
* **StoreKit.framework** – для взаимодействия с платформой SKAdNetwork.  
4. Настройте окно **AppTrackingTransparency (Только для iOS)**

4.1 \- [Интеграция ATT](https://help.adjust.com/en/article/launch-the-att-consent-prompt)  
4.2 \- [Настройка ATT](https://help.adjust.com/en/article/att-unity-sdk)  
**⚠️** Начиная с iOS 14.5 приложение обязано показывать **ATT запро**с. После запроса, нужно подождать ответа пользователя, далее можно инициализировать **Adjust SDK**.   
Так, если пользователь нажмет "**Разрешить**", Adjust SDK получит **IDFA на установке**.   
Если пользователь нажмет "**Попросить приложение не отслеживать**", SDK также сможет отслеживать активность пользователя, **но без IDFA**.

5. Настройте [трекинг событий](https://help.adjust.com/en/article/measure-events-unity-sdk) после установки в SDK

**⚠️ Adjust SDK** автоматически отслеживает **события установки (первое открытие)** и **сессии (открытие приложения)**, поэтому **не рекомендуется** создавать дубликаты этих событий.  
Для событий покупки передавайте либо валовый, либо чистый доход, но убедитесь, что вы передаете его неизменно по всем продуктам / приложениям для отчетности.

6. Настройте [трекинг удалений и переустановок](https://help.adjust.com/en/article/uninstall-and-reinstall-measurement)

Adjust поддерживает отслеживание удалений **только для Android**.   
Отслеживание удаления на устройствах iOS15+ может быть **ненадежным** из\-за ограничений со стороны Apple.

7. Настройте **передачу рекламного ревенью в Firebase**. Для этого можно использовать [следующий код](https://firebase.google.com/docs/analytics/measure-ad-revenue?hl=ru\#unity)
8. Отправка рекламного дохода в [Adjust](https://dev.adjust.com/en/sdk/unity/features/ad-revenue#example)
9. Если в проекте используется кастомный файл Proguard - модифицируйте [файл Proguard](https://dev.adjust.com/en/sdk/unity/?version=v4\#set-up-proguard) согласно инструкции Adjust   
10. Протестируйте интеграцию SDK. Подробно процесс тестирования описан в [данной документации](https://drive.google.com/file/d/1SBFS0EfpkMlT7aniOATO4thDAnq-CcCH/view). Используйте [консоль для тестов Adjust](https://help.adjust.com/en/article/testing-console)  
11. Протестируйте корректно ли работает **подпись Signature V3**  
12. Подключите [Purchase Verification](https://drive.google.com/file/d/1p81dDJWG2wJyx\_1JcGvG7xs6Z3NomQtg/view) в SDK  
**⚠️ОБНОВЛЕНО**
ДЛЯ V5:
    Используйте [методы верификации покупок](https://dev.adjust.com/en/sdk/unity/features/purchase-verification) для App Store и Google Play
13. Во избежание дубликации платежей добавьте [setTransactionId](https://help.adjust.com/en/article/adjustevent-class-unity-sdk\#settransactionid) в код  
14. Добавьте [бекграунд трекинг](https://help.adjust.com/en/article/background-measurement-unity-sdk) в код  
15. Если в вашем проекте используется **AppMetrica для аналитики** то нужно прокидывать **In-App Revenue и Ad Revenue** согласно [данной инструкции](https://appmetrica.yandex.com/docs/en/data-collection/about-adrevenue)

✅ Поздравляем\! Adjust интегрирован :)

# **Adjust \+ [Applovin](https://docs.google.com/document/d/1e67e25XIMZbQ4zk3pVckAcBQzjT3LGbFwmhP0Y2BDcU/edit?usp=sharing)**

1. Интегрируйте **Adjust SDK** по инструкции выше.  
2. Настройте [**AppLovin SDK-To-SDK**](https://dev.adjust.com/en/sdk/unity/integrations/applovin) трекинг рекламного дохода  
3. Также вам понадобится интегрировать [**Firebase SDK-To-SDK**](https://firebase.google.com/docs/analytics/measure-ad-revenue?hl=ru\#implementation-appLovin)

✅ Поздравляем\! Интеграция Applovin завершена :)

# **Adjust \+ [IronSource](https://docs.google.com/document/d/1VCOP67PmIuPWd0X3\_l\_lzzDTLytm\_Su7q7XCa-ngeI4/edit?usp=sharing)**

1. Интегрируйте **Adjust SDK** по инструкции выше.  
2. Интегрируйте [**IronSource SDK**](https://developers.is.com/ironsource-mobile/unity/levelplay-starter-kit/) в ваш Unity проект.  
3. Интегрируйте передачу рекламного ревенью из **[IronSource](https://appmetrica.yandex.com/docs/en/data-collection/about-adrevenue) в [Appmetrica](https://appmetrica.yandex.com/docs/en/data-collection/about-adrevenue)** 

✅ Поздравляем\! Интеграция IronSource завершена :)


# Пример реализации:
![image_2024-09-11_16-52-33](https://github.com/user-attachments/assets/3bccc698-91fb-4e97-97de-57bf889bc96c)


# Проверка валидации:
![photo_2024-09-14_10-25-25](https://github.com/user-attachments/assets/e8955d0c-3f46-4c9f-bedd-8997ca295d5d)

Бывает, что пурчи трекаются в аджаст, но по статусам валидации нули. Это говорит, о том, что валидация не работает и аджаст трекает все подряд.

![photo_2024-09-14_10-27-17](https://github.com/user-attachments/assets/b9d219af-a41f-47e7-977f-6dd1fd780e34)

