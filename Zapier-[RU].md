Zapier — универсальный онлайн-конструктор автоматизаций (Zap'ов).
Каждый Zap обязательно состоит из Trigger'a (событие, при которым мы получаем данные) и Action'a (действие, которое мы выполняем, получив эти данные).


## Оглавление
1. [Начало работы](#1-Начало-работы)
2. [Создание триггера](#2-Создание-триггера)
3. [Создание действия](#3-Создание-действия)
4. [Финальный аккорд](#4-Финальный-аккорд)
5. [Примеры](#5-Примеры)
6. [Примеры разметки](#6-Примеры-разметки)

## 1. Начало работы
Для начала, вам потребуется зарегистрироваться в [Zapier](https://zapier.com).  
После того, как вы войдете в аккаунт, нажмите `Make a Zap` (или на [ссылку](https://zapier.com/app/editor/)) <details><summary>Скриншот</summary>
  ![Начало работы (скриншот)](http://puu.sh/FVCcH/47395ec6a9.png)
</details>

## 2. Создание триггера
Во всех наших Zap'ах триггером будет RSS:
- В разделе `Build-in Apps` выберите `RSS`. 
- Затем выберите `New Item in Feed` и нажмите `Save + Continue`<details><summary>Скриншот</summary>
  ![Trigger - RSS (скриншот)](http://puu.sh/F3WcL/7a1d340aaa.png)
</details>

- В качестве `Feed RSS` используйте ссылку нужной вам RSS.    
Как получить ссылку читайте в спец. разделах - [LoL](https://github.com/Antosik/lol-rss/wiki/League-of-Legends-%5BRU%5D), [Valorant](https://github.com/Antosik/lol-rss/wiki/Valorant-%5BRU%5D), [LoR](https://github.com/Antosik/lol-rss/wiki/Legends-of-Runeterra-%5BRU%5D) или [Wild Rift](https://github.com/Antosik/lol-rss/wiki/Wild-Rift-%5BRU%5D).  
Вставьте эту ссылку и нажмите `Continue`. <details><summary>Скриншот</summary>
  Пример с новостями
  ![Trigger - Ссылка на RSS (скриншот)](https://user-images.githubusercontent.com/4852791/100540586-36e95a80-324f-11eb-90bd-d01273262e5f.png)
</details>

- Теперь вы можете проверить, что получение данных работает, нажав `Test & Review` или просто продолжить, нажав `Test & Continue`.

Примечание: 
Если вы хотите настроить интеграцию со статусом сервера нужно, чтобы в RSS была хотя бы одна запись!

## 3. Создание действия
В качестве примера для Действия мы используем Discord, но ничто не мешает вам использовать Telegram или любой другой сервис
- В разделе `Choose App` выбираем `Discord`, а в качестве действия - `Send Channel Message`<details><summary>Скриншот</summary>
  ![Action - Выбор Discord (скриншот)](http://puu.sh/F3Wkl/8dceb9c3c3.png)
</details>

- Затем вам нужно добавить бота Zapier на нужный вам сервер - `Add account`. Будьте внимательны! - **снимите ВСЕ! галочки кроме** `Управлять вебхуками`. Авторизовали - жмем `Continue`. <details><summary>Скриншот</summary>
  ![Action - Выбор Сервера (скриншот)](http://puu.sh/F3WmQ/cdfa65e543.png)
</details>

- Бота мы добавили, теперь нужно отправлять сообщения. Выберите канал (`Channel`), куда хотите отправлять сообщения, а также измените имя бота (`Bot Name`) на что-то свое. Также можете добавить боту аватарку с:  
Для добавления данных в сообщения используйте select с полями. Он становится виден после того, как вы кликнете на поле `Message Text`<details><summary>Скриншот</summary>
  ![Action - Сообщение (скриншот)](http://puu.sh/FVGBa/dc43fa09b7.png)
</details>

- Тестируем что сообщения приходят на наш сервер - жмем `Retest & Review`. 
Если все будет нормально - жмем `Retest & Review`, а затем `Done editing`

## 4. Финальный аккорд
Включаем наш Zap!  
Теперь, когда появится что-то новое - вы получите сообщение в канале Discord'a<details><summary>Скриншот</summary>
  ![Финал (скриншот)](http://puu.sh/F3Wz6/61c1ad91cc.png)
</details>

## 5. Примеры
* Новости<details><summary>(скриншот)</summary>
&nbsp;
![Новости (скриншот)](http://puu.sh/F3WMB/637ba75737.jpg)
</details>

* Киберспорт<details><summary>(скриншот)</summary>
&nbsp;
![Киберспорт (скриншот)](http://puu.sh/F4Apx/2d638ec39d.png)
</details>

* Статус сервера<details><summary>(скриншот)</summary>
&nbsp;
![Статус сервера (скриншот)](http://puu.sh/F3WTl/cedc54828b.png)
</details>

</details>


## 6. Примеры разметки
**Вам нужно будет заменить текст в `{{}}` на соответствующие элементы из выпадающего списка в Zapier**
* Новости/Киберспорт
```
**{{title}}**

Автор - {{raw__author__name}}
Ссылка на новость - {{link}}
```
* Статус сервера
```
**{{title}}**
{{content}}

Автор - {{raw__author__name}}
Статус сервера - {{link}}
```