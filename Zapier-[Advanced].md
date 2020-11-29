Zapier is a universal online automation designer. Each Zap necessarily consists of Trigger (event at which we receive data) and Action (an action that we perform when we receive this data).

This (advanced) version uses Webhooks, which (for now) are Premium features in Zapier.

The first and second steps are no different from the [standard guide](https://github.com/Antosik/lol-rss/wiki/Zapier).

## Table of contents
1. [Getting started](#1-Getting-started)
2. [Trigger creation](#2-Create-a-trigger)
3. [Markup creation](#3-Markup-creation)
4. [Action creation](#4-Action-creation)
5. [Final step](#5-Final-step)
6. [Examples](#6-Examples)
7. [Layout Examples](#7-Layout-Examples)

## 1. Getting started
To get started, you will need to register on [Zapier](https://zapier.com).  
After you log in, click `Make a Zap` or use [link](https://zapier.com/app/editor/) <details><summary>Screenshot</summary>
  ![Getting started (screenshot)](http://puu.sh/FVCcH/47395ec6a9.png)
</details>

## 2. Create a trigger
In all of our Zaps, the trigger will be RSS:
- In the `Build-in Apps` section, select `RSS`.
- Then select `New Item in Feed` and click `Save + Continue`<details><summary>Screenshot</summary>
  ![Trigger - RSS (screenshot)](http://puu.sh/F3WcL/7a1d340aaa.png)
</details>

- As `Feed RSS` use your RSS link.  
How to get the link read in the spec. sections - [LoL](https://github.com/Antosik/lol-rss/wiki/League-of-Legends), [Valorant](https://github.com/Antosik/lol-rss/wiki/Valorant), [LoR](https://github.com/Antosik/lol-rss/wiki/Legends-of-Runeterra) or [Wild Rift](https://github.com/Antosik/lol-rss/wiki/Wild-Rift).    
Paste this link and click `Continue`. <details><summary>Screenshot</summary>
  Example with the League of Legends news
  ![Trigger - Feed URL (screenshot)](https://user-images.githubusercontent.com/4852791/100540489-b0347d80-324e-11eb-887a-f3ff17d81d3e.png)
</details>

- Now you can verify that data acquisition is working by clicking `Test & Review`, or simply continue by clicking `Test & Continue`.

Note:  
If you want to configure integration with server status, you must have at least one entry in RSS!

## 3. Markup creation 
- There is a choice:
  - View a ready-made solution
    - Go to the end of the guide, there will be examples of markup
  - DIY
    - Go to [Embed Visuzualizer](https://leovoel.github.io/embed-visualizer/). 
    - Click `Webhook mode` at the bottom of the screen. Confirm the mode switch by pressing `"yes"`. [(screenshot)](http://puu.sh/FVCtd/3d513c6cf2.png)    
    - On the left side of the window is JSON, and on the right side of the window is the message that will be displayed.
    - Play with the left side. You can substitute the code from ready-made solutions to see how it will look

## 4. Action creation
Select `Webhooks by Zapier` as the application, and `Custom request` as the action. Click `Continue`.<details><summary>Screenshot</summary>
  ![Action - Webhook App (screenshot)](http://puu.sh/F4xso/a010b385b2.png)
</details>

- Now we need to get a webhook link for our channel in Discord
  * Open the settings of the Discord server on which you want to place the bot, and select `Webhooks`. 
  * Click the `Create Webhook` button.
  * Now you need to select the channel in which the messages will be received (for example, `#news`).
  * You can also give the bot a name and avatar picture.
  * Copy the webhook URL and paste on the site in the `URL` field

- In `Headers` in the left field, insert `Content-Type`, and in the right - `application/json`
- Paste the markup obtained in step 3 into the `Data` field and click `Continue`<details><summary>Screenshot</summary>
  ![Action - Webhook App (screenshot)](http://puu.sh/FVILk/d7017a027c.png)
</details>

- To test that messages come to our server - click`Retest & Review`.   
If everything goes well, click `Retest & Review`, and then `Done editing`

## 5. Final step
Turn on our Zap!
Now, when something new appears, you will receive a message in the Discord channel<details><summary>Screenshot</summary>
  ![Final (screenshot)](http://puu.sh/F4xDv/c836b509fb.png)
</details>

## 6. Examples
* News<details><summary>(screenshot)</summary>
&nbsp;
![Server status - example(screenshot)](http://puu.sh/FVIHC/dd82956260.jpg)
</details>

* Server status<details><summary>(скриншот)</summary>
_Thanks for preview, Cr1stalz#1657_
&nbsp;
![Server status - example (screenshot)](http://puu.sh/FVITl/a03f22eebf.jpg)
</details>


## 6. Layout Examples
**You will need to replace the text in `{{}}` with the appropriate items from the drop-down list in Zapier**
* News
```json
{
  "content": "Link - {{link}}",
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
* Server status 

_Thanks for preview, Cr1stalz#1657_

```json
{
  "content": "Server status - {{link}}",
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