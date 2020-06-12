## Описание

Данный источник содержит информацию о новостях и статусе сервера для League of Legends.  

Для каждого сервера генерируются пара RSS-файлов (`news` - с новостями и `status` - статус сервера)  
Всего мы поддерживаем 13 регионов:
- Бразилия (`br`)
- Северная & Восточная Европа (`eune`)
- Западная Европа (`euw`)
- Япония (`jp`)
- Республика Корея (`kr`)
- Северная Латинская Америка (`lan`)
- Южная Латинская Америка (`las`)
- Северная Америка (`na`)
- Океания (`oce`)
- Россия (`ru`)
- Турция (`tr`)

Ссылка на RSS формируется как 
```txt
https://antosik-lol-rss.s3.eu-central-1.amazonaws.com/lol/{region}/{file}.xml
```
Вместо `region` вы подставляете свой регион, а вместо `file` - `news` или `status`  
Например для RU-сервера:
- Новости сервера - https://antosik-lol-rss.s3.eu-central-1.amazonaws.com/lol/ru/news.xml
- Статус сервера - https://antosik-lol-rss.s3.eu-central-1.amazonaws.com/lol/ru/status.xml


## Новости и обновления Лиги
Все новости и обновления Лиги Легенд  

<details>
<summary>Пример записей</summary>

![Пример записи - Новости League of Legends](http://puu.sh/FVyH8/a85d3cf133.PNG)
</details>


## Статус сервера
Первыми узнаем о техническом обслуживании и проблемах с сервером  

<details>
<summary>Пример записей</summary>

![Пример записи - Статус сервера League of Legends](http://puu.sh/FVyRd/45fc7b2e68.png)
</details>


## Новости киберспорта (только для RU-сервера)
Новости киберспорта с https://ru.lolesports.com/

- Ссылка на RSS - https://antosik-lol-rss.s3.eu-central-1.amazonaws.com/lol/ru/esports.xml

<details>
<summary>Пример записей</summary>

![Пример записи - Новости киберспорта](http://puu.sh/FVyWF/3c30d8dd92.jpg)
</details>