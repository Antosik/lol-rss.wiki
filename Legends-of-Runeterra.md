## Description

This source contains information about news and server status for Legends of Runeterra.

For each locale, 4 RSS files are generated with servers' statuses (`status`).

In total, we support 13 locales:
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
- Tiếng việt (`vi-VN`)
- 繁體中文 (`zh-TW`)


## Server status
Be the first to know about maintenance and server issues

There are several servers in Legends of Runeterra:
- Americas (`americas`)
- Asia (`asia`)
- Europe (`europe`)
- Southeast Asia (`sea`)

And the RSS link is formed as
```txt
https://antosik-lol-rss.s3.eu-central-1.amazonaws.com/v3/lor/{locale}/{region}.status.xml
```  

For example, for the `en-US` locale and server in the Americas - https://antosik-lol-rss.s3.eu-central-1.amazonaws.com/v3/lor/en-US/americas.status.xml

**Important!**
If there is no translation for the desired locale, English (`en-US`) is taken by default.

> No example yet