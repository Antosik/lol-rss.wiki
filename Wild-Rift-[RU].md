## Описание

Данный источник содержит информацию о новостях и статусе сервера для Wild Rift.  

Для каждой локали (языка) генерируются - RSS-файлов с новостями (`news`) и для некоторых языков - еще 3 со статусами серверов (`status`).  
Подробнее о том, как формируется ссылка мы опишем ниже.  

Всего мы поддерживаем 20 локалей:
- العربية (`ar-AE`) - не поддерживается статус сервера
- Deutsch (`de-DE`)
- English (EUW) (`en-GB`)
- English (SG) (`en-SG`) - не поддерживается статус сервера
- English (NA) (`en-US`)
- Español (EUW) (`es-ES`)
- Español (LATAM) (`es-MX`)
- Français (`fr-FR`)
- Indonesian (`id-ID`)
- Italiano (`it-IT`)
- 日本語 (`ja-JP`)
- 한국어 (`ko-KR`)
- Malaysian(`ms-MY`)
- Polski (`pl-PL`)
- Português (`pt-BR`) - не поддерживается статус сервера
- Русский (`ru-RU`)
- ภาษาไทย (`th-TH`)
- Türkçe (`tr-TR`)
- Tiếng việt (`vi-VN`)
- 繁體中文 (`zh-TW`)

## Новости и обновления Wild Rift
Все новости и обновления Wild Rift

Ссылка на RSS формируется как 
```txt
https://antosik-lol-rss.s3.eu-central-1.amazonaws.com/v4/wildrift/{locale}/news.xml
```  
Например для RU-языка - https://antosik-lol-rss.s3.eu-central-1.amazonaws.com/v4/wildrift/ru-RU/news.xml

<details>
<summary>Пример записей</summary>

![Пример записи - Новости Wild Rift](https://user-images.githubusercontent.com/4852791/100540308-a1999680-324d-11eb-880d-a36f91819f68.png)
</details>


## Статус сервера
Первыми узнаем о техническом обслуживании и проблемах с сервером  

На текущий момент у Wild Rift'a несколько серверов:
- Europe (`eu`)
- Japan (`jp`)
- Korea (`kr`)
- Middle East (`me`)
- Russia (`ru`)
- Southeast Asia & Oceania (`seaoce`)

Cсылка на RSS формируется как 
```txt
https://antosik-lol-rss.s3.eu-central-1.amazonaws.com/v4/wildrift/{locale}/{region}.status.xml
```  

Например для EN-языка и cервера в Корее - https://antosik-lol-rss.s3.eu-central-1.amazonaws.com/v4/wildrift/en-US/kr.status.xml

**Важно!**  
Если перевод записи на нужный язык отстутствует - по умолчанию берется Английский (en-US).

> Примеров пока нет