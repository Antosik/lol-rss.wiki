## Description

This source contains information about news and server status for League of Legends.  

A pair of RSS files are generated for each server (`news` - with news and `status` - server-status)  
In total, we support 12 regions and 20 locales:
- Brazil (`br` - `pt-BR`)
- EU Nordic & East (`eune` - `cs-CZ`, `el-GR`, `en-PL`, `hu-HU`, `pl-PL` and `ro-RO`)
- EU West (`euw` - `de-DE`, `en-GB`, `es-ES`, `fr-FR` and `it-IT`)
- Japan (`jp` - `ja-JP`)
- Korea (`kr` - `ko-KR`)
- Latin America North (`lan` - `es-MX`)
- Latin America South (`las` - `es-AR`)
- North America (`na` - `en-US`)
- Oceania (`oce` - `en-AU`)
- Russia (`ru` - `ru-RU`)
- Turkey (`tr` - `tr-TR`)
- PBE (server status only - [see below](#PBE))

An RSS link is formed as
```txt
https://antosik-lol-rss.s3.eu-central-1.amazonaws.com/v3/lol/{region}/{type}.{locale}.xml
```
Instead of `region`, you substitute your region, instead of `locale` - desired locale and instead of `type` - `news` or `status`  
For example, for an `NA` server with locale `en-US`:
- Server news - https://antosik-lol-rss.s3.eu-central-1.amazonaws.com/v3/lol/na/news.en-US.xml
- Server status - https://antosik-lol-rss.s3.eu-central-1.amazonaws.com/v3/lol/na/status.en-US.xml


## News and Updates  
League of Legends news and updates

<details>
<summary>Records Example</summary>

![Records Example - League of Legends News](https://user-images.githubusercontent.com/4852791/100539174-a5291f80-3245-11eb-8c1b-cad23a5285b2.png)
</details>


## Server status
Be the first to know about maintenance and server issues

<details>
<summary>Records Example</summary>

![Records Example - Server Status of League of Legends](https://user-images.githubusercontent.com/4852791/100539217-fafdc780-3245-11eb-95b6-3225599424fc.png)
</details>

### PBE
For the PBE server, only server status is available.   
Supported locales: `cs-CZ`, `de-DE`, `el-GR`, `en-US`, `es-ES`, `es-MX`, `fr-FR`, `hu-HU`, `it-IT`, `ja-JP`, `ko-KR`, `pl-PL`, `pt-BR`, `ro-RO`, `ru-RU`, `tr-TR`.  
RSS link formed as
```txt
https://antosik-lol-rss.s3.eu-central-1.amazonaws.com/v3/lol/pbe/status.{locale}.xml
```

## ESports News (specific for RU-server)
ESports News from https://ru.lolesports.com/

- Link to RSS - https://antosik-lol-rss.s3.eu-central-1.amazonaws.com/v3/lol/ru/esports.ru-RU.xml

<details>
<summary>Records Example</summary>

![Records Example - ESports News on RU-server](https://user-images.githubusercontent.com/4852791/100539253-4e701580-3246-11eb-9573-84c2bda5dd43.png)
</details>