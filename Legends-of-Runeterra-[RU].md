## Описание

Данный источник содержит информацию о новостях и статусе сервера для Legends of Runeterra.  

Для каждой локали (языка) генерируются 4 RSS-файла - для статусов серверов (`status`).  
Подробнее о том, как формируется ссылка мы опишем ниже.  

Всего мы поддерживаем 13 локалей:
- Deutsch (`de-DE`)
- English (NA) (`en-US`)
- Español (EUW) (`es-ES`)
- Español (LATAM) (`es-MX`)
- Français (`fr-FR`)
- Italiano (`it-IT`)
- 日本語 (`ja-JP`)
- 한국어 (`ko-KR`)
- Polski (`pl-PL`)
- Português (`pt-BR`)
- Русский (`ru-RU`)
- Türkçe (`tr-TR`)
- 繁體中文 (`zh-TW`)


## Статус сервера
Первыми узнаем о техническом обслуживании и проблемах с сервером  

В LoR'e несколько серверов:
- Северные и Южная Америка (`americas`)
- Азия (`asia`)
- Европа (`europe`)
- Юго-Восточная Азия (`sea`)

И ссылка на RSS формируется как 
```txt
https://antosik-lol-rss.s3.eu-central-1.amazonaws.com/v4/lor/{locale}/{region}.status.xml
```  

Например для RU-языка и cервера в Европе - https://antosik-lol-rss.s3.eu-central-1.amazonaws.com/v4/lor/ru-RU/europe.status.xml

**Важно!**  
Если перевода записи на нужный язык нет - по умолчанию берется Английский (en-US).

> Примера пока нет