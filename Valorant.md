## Description

This source contains news and server status information for Valorant.

For each locale, 7 RSS files are generated - one for news (`news`) and 6 for server statuses (`status`).
We will describe in more detail how the link is formed below.

In total we support 17 locales:
- Deutsch (`de-DE`)
- English (EUW) (`en-GB`) - only for news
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

## Valorant News and Updates
Contains Valorant News and Updates from official website

An RSS link is formed as 
```txt
https://antosik-lol-rss.s3.eu-central-1.amazonaws.com/valorant/{locale}/news.xml
```  
For example, for the `en-US` locale - https://antosik-lol-rss.s3.eu-central-1.amazonaws.com/valorant/en-US/news.xml

<details>
<summary>Example</summary>

![Example - Valorant News](http://puu.sh/FVA6X/755a2a7d17.jpg)
</details>


## Server status
Be the first to know about maintenance and server issues

There are several servers in Valorant:
- Asia Pacific (`ap`)
- Brazil (`br`)
- Europe (`eu`)
- Korea (`kr`)
- Latin America (`latam`)
- North America (`na`)

And the RSS link is formed as
```txt
https://antosik-lol-rss.s3.eu-central-1.amazonaws.com/valorant/{locale}/{region}.status.xml
```  

For example, for the `en-US` locale and server in Latin America - https://antosik-lol-rss.s3.eu-central-1.amazonaws.com/valorant/en-US/latam.status.xml

**Important!**
If there is no translation for the desired locale, English (`en-US`) is taken by default.

<details>
<summary>Example</summary>

![Example - Valorant LATAM Server Status](http://puu.sh/FVA8B/016828ffec.png)
</details>