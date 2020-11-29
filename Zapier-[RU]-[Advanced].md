Zapier — универсальный онлайн-конструктор автоматизаций (Zap'ов). Каждый Zap обязательно состоит из Trigger'a (событие, при которым мы получаем данные) и Action'a (действие, которое мы выполняем, получив эти данные).

Данная (продвинутая) версия использует Webhooks, которые (на данные момент) являются Premium-фичей в Zapier.  

1-ый и 2-ой шаги никак не отличаются от стандартного гайда с [Zapier](https://github.com/Antosik/lol-rss/wiki/Zapier-%5BRU%5D).

## Оглавление
1. [Начало работы](#1-Начало-работы)
2. [Создание триггера](#2-Создание-триггера)
3. [Создание разметки](#3-Создание-разметки)
4. [Создание действия](#4-Создание-действия)
5. [Финальный аккорд](#5-Финальный-аккорд)
6. [Примеры](#6-Примеры)
7. [Примеры разметки](#7-Примеры-разметки)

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

- Теперь вы можете проверить, что получение данных работает, нажав `Test & Review` или просто продолжить, нажав `Test & Continue`

## 3. Создание разметки 
- Есть выбор:
  - Посмотреть готовое решение
    - Перейдите в конец гайда, там будут примеры разметки
  - Сделать все самим
    - Перейдите в [Embed Visuzualizer](https://leovoel.github.io/embed-visualizer/). 
    - Нажмите Webhook mode в нижней части экрана. Подтвердите переключение режима, нажав "yes". [(скриншот)](http://puu.sh/FVCtd/3d513c6cf2.png)    
    - В левой части окна - JSON, а в правой части окна - сообщение которое будет выведено.
    - Поиграйтесь с выводом. Можете подставить код из готовых решений, чтобы посмотреть, как это будет выглядеть

## 4. Создание действия
- В качестве приложения выбираем `Webhooks by Zapier`, а как App действие - `Custom request`. Жмем Continue. <details><summary>Скриншот</summary>
  ![Action - Webhook App (скриншот)](http://puu.sh/F4xso/a010b385b2.png)
</details>

- Теперь нам нужно получить webhook-ссылку для нашего канала в Discord'e
  * Откройте настройки Discord-сервера, на который вы хотите разместить бота, и выберите `Вебхуки` (Webhooks). 
  * Нажмите кнопку `Создать вебхук`.
  * Теперь вам нужно выбрать канал, в который будут поступать сообщения (например, `#news`).
  * Также вы можете дать боту название и аватарку.
  * Скопируйте URL вебхука и вставьте на сайте в поле `URL`

- В `Headers` в левое поле вставляем `Content-Type`, а в правое - `application/json`
- Вставляем разметку, полученную в шаге 3, в поле `Data` и жмем `Continue`<details><summary>Скриншот</summary>
  ![Action - Webhook App (скриншот)](http://puu.sh/F4xvh/0f6e575748.png)
</details>

- Тестируем что сообщения приходят на наш сервер - жмем `Retest & Review`. 
Если все будет нормально - жмем `Retest & Review`, а затем `Done editing`


## 5. Финальный аккорд
Включаем наш Zap!  
Теперь, когда появится что-то новое - вы получите сообщение в канале Discord'a<details><summary>Скриншот</summary>
  ![Финал (скриншот)](http://puu.sh/F4xDv/c836b509fb.png)
</details>

## 6. Примеры
* Новости<details><summary>(скриншот)</summary>
&nbsp;
![Новости - пример (скриншот)](http://puu.sh/F4Amz/b775668bd5.jpg)
</details>

* Киберспорт<details><summary>(скриншот)</summary>
&nbsp;
![Киберспорт- пример (скриншот)](http://puu.sh/F4AmX/a28367aa1e.jpg)
</details>

* Статус сервера<details><summary>(скриншот)</summary>
_За идею с превью спасибо Cr1stalz#1657_
&nbsp;
![Статус сервера - пример (скриншот)](http://puu.sh/F4AnW/4010a87669.jpg)
</details>

## 7. Примеры разметки
**Вам нужно будет заменить текст в `{{}}` на соответствующие элементы из выпадающего списка в Zapier**
* Новости/Киберспорт
```json
{
  "content": "Ссылка на новость - {{link}}",
  "embeds": [
    {
      "title": "{{title}}",
      "url": "{{link}}",
      "color": 3552007,
      "timestamp": "{{pubDate}}",
      "image": {
        "url": "{{link_enclosure}}"
      },
      "author": {
        "name": "{{raw__author__name}}"
      }
    }
  ]
}
```
* Статус сервера  

_За идею с превью спасибо Cr1stalz#1657_

```json
{
  "content": "Статус сервера - {{link}}",
  "embeds": [
    {
      "title": "{{title}}",
      "description": "{{content}}",
      "url": "{{link}}",
      "color": 3552007,
      "timestamp": "{{pubDate}}",
      "image": {
        "url": "http://puu.sh/F4xQX/12844a5529.jpg"
      },
      "author": {
        "name": "{{raw__author__name}}"
      }
    }
  ]
}
```