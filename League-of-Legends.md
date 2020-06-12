## Description

This source contains information about news and server status for League of Legends.  

A pair of RSS files are generated for each server (`news` - with news and `status` - server-status)  
In total, we support 13 regions:
- Brazil (`br`)
- EU Nordic & East (`eune`)
- EU West (`euw`)
- Japan (`jp`)
- Korea (`kr`)
- Latin America North (`lan`)
- Latin America South (`las`)
- North America (`na`)
- Oceania (`oce`)
- Russia (`ru`)
- Turkey (`tr`)

An RSS link is formed as
```txt
https://antosik-lol-rss.s3.eu-central-1.amazonaws.com/lol/{region}/{file}.xml
```
Instead of `region`, you substitute your region, and instead of `file` - `news` or `status`  
For example, for an NA server:
- Server news - https://antosik-lol-rss.s3.eu-central-1.amazonaws.com/lol/na/news.xml
- Server status - https://antosik-lol-rss.s3.eu-central-1.amazonaws.com/lol/na/status.xml


## News and Updates  
League of Legends news and updates

<details>
<summary>Records Example</summary>

![Records Example - League of Legends News](http://puu.sh/FVze3/1168ef204b.jpg)
</details>


## Server status
Be the first to know about maintenance and server issues

<details>
<summary>Records Example</summary>

![Records Example - Server Status of League of Legends](http://puu.sh/FVzbl/e3bcc65df5.png)
</details>


## ESports News (specific for RU-server)
ESports News from https://ru.lolesports.com/

- Link to RSS - https://antosik-lol-rss.s3.eu-central-1.amazonaws.com/lol/ru/esports.xml

<details>
<summary>Records Example</summary>

![Records Example - ESports News on RU-server](http://puu.sh/FVyWF/3c30d8dd92.jpg)
</details>