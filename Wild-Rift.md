## Description

This source contains news and server status information for Wild Rift.

For each locale, generated one RSS file with news (`news`) and for some locales 3 for server statuses (`status`).

In total we support 20 locales:
- العربية (`ar-AE`)
- Deutsch (`de-DE`)
- English (EUW) (`en-GB`)
- English (SG) (`en-SG`)
- English (NA) (`en-US`) - includes server statuses
- Español (EUW) (`es-ES`)
- Español (LATAM) (`es-MX`)
- Français (`fr-FR`)
- Indonesian (`id-ID`) - includes server statuses
- Italiano (`it-IT`)
- 日本語 (`ja-JP`) - includes server statuses
- 한국어 (`ko-KR`) - includes server statuses
- Malaysian(`ms-MY`) - includes server statuses
- Polski (`pl-PL`)
- Português (`pt-BR`)
- Русский (`ru-RU`)
- ภาษาไทย (`th-TH`) - includes server statuses
- Türkçe (`tr-TR`)
- Tiếng việt (`vi-VN`)
- 繁體中文 (`zh-TW`)

## Wild Rift News and Updates
Contains Valorant News and Updates from official website

An RSS link is formed as 
```txt
https://antosik-lol-rss.s3.eu-central-1.amazonaws.com/v3/wildrift/{locale}/news.xml
```  
For example, for the `en-US` locale - https://antosik-lol-rss.s3.eu-central-1.amazonaws.com/v3/wildrift/en-US/news.xml

<details>
<summary>Example</summary>

![Example - Wild Rift News](https://user-images.githubusercontent.com/4852791/100539677-29c96d00-3249-11eb-809d-df04aaf2863e.png)
</details>


## Server status
Be the first to know about maintenance and server issues

Currently, there are several servers in WildRift:
- JP (`jp`)
- KR (`kr`)
- SEA (`sea`)

And only several locales supported in server status:
- English (`en-US`)
- Indonesian (`id-ID`)
- 日本語 (`ja-JP`)
- 한국어 (`ko-KR`)
- Malaysian(`ms-MY`)
- ภาษาไทย (`th-TH`)


And the RSS link is formed as
```txt
https://antosik-lol-rss.s3.eu-central-1.amazonaws.com/v3/wildrift/{locale}/{region}.status.xml
```  

For example, for the `en-US` locale and SEA server - https://antosik-lol-rss.s3.eu-central-1.amazonaws.com/v3/wildrift/en-US/sea.status.xml

**Important!**
If there is no translation of the message for the desired locale, English (`en-US`) is taken by default.

> No examples yet, stay tuned!