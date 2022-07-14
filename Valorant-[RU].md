## Описание

Данный источник содержит информацию о новостях и статусе сервера для Valorant.  

Для каждой локали (языка) генерируются 7 RSS-файлов - один для новостей (`news`) и 6 для статусов серверов (`status`).  
Подробнее о том, как формируется ссылка мы опишем ниже.  

Всего мы поддерживаем 18 локалей:
- العربية (`ar-AE`)
- Deutsch (`de-DE`)
- English (EUW) (`en-GB`) - только для новостей
- English (NA) (`en-US`)
- Español (EUW) (`es-ES`)
- Español (LATAM) (`es-MX`)
- Français (`fr-FR`)
- Indonesian (`id-ID`)
- Italiano (`it-IT`)
- 日本語 (`ja-JP`)
- 한국어 (`ko-KR`)
- Polski (`pl-PL`)
- Português (`pt-BR`)
- Русский (`ru-RU`)
- ภาษาไทย (`th-TH`)
- Türkçe (`tr-TR`)
- Tiếng việt (`vi-VN`)
- 繁體中文 (`zh-TW`)

## Новости и обновления Valorant
Все новости и обновления Valorant 

Ссылка на RSS формируется как 
```txt
https://antosik-lol-rss.s3.eu-central-1.amazonaws.com/v4/valorant/{locale}/news.xml
```  
Например для RU-языка - https://antosik-lol-rss.s3.eu-central-1.amazonaws.com/v4/valorant/ru-RU/news.xml

<details>
<summary>Пример записей</summary>

![Пример записи - Новости Valorant](https://user-images.githubusercontent.com/4852791/100540180-bb86a980-324c-11eb-93a6-72510a36e853.png)
</details>


## Статус сервера
Первыми узнаем о техническом обслуживании и проблемах с сервером  

В Valorant'e несколько серверов:
- Азиатско-Тихоокеанский регион (`ap`)
- Бразилия (`br`)
- Европа (`eu`)
- Республика Корея (`kr`)
- Латинская Америка (`latam`)
- Северная Америка (`na`)

И ссылка на RSS формируется как 
```txt
https://antosik-lol-rss.s3.eu-central-1.amazonaws.com/v4/valorant/{locale}/{region}.status.xml
```  

Например для RU-языка и cервера в Латинской Америке - https://antosik-lol-rss.s3.eu-central-1.amazonaws.com/v4/valorant/ru-RU/latam.status.xml

**Важно!**  
Если перевод записи на нужный язык отстутствует - по умолчанию берется Английский (en-US).

<details>
<summary>Пример для сервера Латинской Америки</summary>

![Пример записи - Статус LATAM сервера League of Legends](http://puu.sh/FVzUz/811dd68d28.png)
</details>