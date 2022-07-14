## Описание

Данный источник содержит информацию о новостях и статусе сервера для League of Legends.  

Для каждого сервера генерируются пара RSS-файлов (`news` - с новостями и `status` - статус сервера)  
Всего мы поддерживаем 12 регионов и 20 локализаций:
- Бразилия (`br` - `pt-BR`)
- Северная & Восточная Европа (`eune` - `cs-CZ`, `el-GR`, `en-PL`, `hu-HU`, `pl-PL` и `ro-RO`)
- Западная Европа (`euw` - `de-DE`, `en-GB`, `es-ES`, `fr-FR` и `it-IT`)
- Япония (`jp` - `ja-JP`)
- Республика Корея (`kr` - `ko-KR`)
- Северная Латинская Америка (`lan` - `es-MX`)
- Южная Латинская Америка (`las` - `es-AR`)
- Северная Америка (`na` - `en-US`)
- Океания (`oce` - `en-AU`)
- Россия (`ru` - `ru-RU`)
- Турция (`tr`)
- PBE (только статус сервера - [см. ниже](#PBE))

Ссылка на RSS формируется как 
```txt
https://antosik-lol-rss.s3.eu-central-1.amazonaws.com/v4/lol/{region}/{type}.{locale}.xml
```
Вместо `region` вы подставляете свой регион, вместо `locale` - нужную локаль, а вместо `type` - `news` или `status`  
Например для RU-сервера:
- Новости сервера - https://antosik-lol-rss.s3.eu-central-1.amazonaws.com/v4/lol/ru/news.ru-RU.xml
- Статус сервера - https://antosik-lol-rss.s3.eu-central-1.amazonaws.com/v4/lol/ru/status.ru-RU.xml


## Новости и обновления Лиги
Все новости и обновления Лиги Легенд  

<details>
<summary>Пример записей</summary>

![Пример записи - Новости League of Legends](https://user-images.githubusercontent.com/4852791/100540066-f76d3f00-324b-11eb-9871-a2e499e9b272.png)
</details>


## Статус сервера
Первыми узнаем о техническом обслуживании и проблемах с сервером  

<details>
<summary>Пример записей</summary>

![Пример записи - Статус сервера League of Legends](https://user-images.githubusercontent.com/4852791/100540088-25eb1a00-324c-11eb-96af-50712a7eafa7.png)
</details>

### PBE
Для PBE сервера доступен только статус сервера.  
Поддерживаемые локализации: `cs-CZ`, `de-DE`, `el-GR`, `en-US`, `es-ES`, `es-MX`, `fr-FR`, `hu-HU`, `it-IT`, `ja-JP`, `ko-KR`, `pl-PL`, `pt-BR`, `ro-RO`, `ru-RU`, `tr-TR`.  

Ссылка на RSS формируется как
```txt
https://antosik-lol-rss.s3.eu-central-1.amazonaws.com/v4/lol/pbe/status.{locale}.xml
```

## Новости киберспорта (только для RU-сервера)
Новости киберспорта с https://ru.lolesports.com/

- Ссылка на RSS - https://antosik-lol-rss.s3.eu-central-1.amazonaws.com/v4/lol/ru/esports.ru-RU.xml

<details>
<summary>Пример записей</summary>

![Пример записи - Новости киберспорта](https://user-images.githubusercontent.com/4852791/100539253-4e701580-3246-11eb-9573-84c2bda5dd43.png)
</details>