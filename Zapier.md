Zapier is a universal online automation designer. Each Zap necessarily consists of Trigger (event at which we receive data) and Action (an action that we perform when receiving this data).

## Table of contents
1. [Getting started](#1-Getting-started)
2. [Trigger creation](#2-Create-a-trigger)
3. [Action creation](#3-Action-creation)
4. [Final step](#4-Final-step)
5. [Examples](#5-Examples)
6. [Layout Examples](#6-Layout-Examples)

## 1. Getting started
To get started, you will need to register on [Zapier](https://zapier.com).  
After you log in, click `Make a Zap` or use [link](https://zapier.com/app/editor/) <details><summary>Screenshot</summary>
  ![Getting started (screenshot)](https://user-images.githubusercontent.com/4852791/100540403-461bd880-324e-11eb-9103-ad97a9f02dca.png)
</details>

## 2. Create a trigger
In all of our Zaps, the trigger will be RSS:
- In the `Build-in Apps` section, select `RSS`.
- Then select `New Item in Feed` and click `Save + Continue`<details><summary>Screenshot</summary>
  ![Trigger - RSS (screenshot)](https://user-images.githubusercontent.com/4852791/100540502-bdea0300-324e-11eb-86f7-f77d9c9c235c.png)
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

## 3. Action creation
As an example for an Action, we use Discord, but nothing prevents you from using Telegram or any other service  
- In the `Choose App` section, select Discord, and as the action - `Send Channel Message`<details><summary>Screenshot</summary>
  ![Action - Choose Discord (screenshot)](https://user-images.githubusercontent.com/4852791/100540526-d65a1d80-324e-11eb-9c35-ba17f3503b96.png)
</details>

- Then you need to add the Zapier bot to the server you need - `Add account`. Be careful! - **clear ALL! checkboxes except** `Manage webhooks`. After it click `Continue`. <details><summary>Screenshot</summary>
  ![Action - Choose server (screenshot)](http://puu.sh/F3WmQ/cdfa65e543.png)
</details>

- We added a bot, now we need to send messages. Select the Discord channel (`Channel`), where you want to send messages, and also change the name of the bot (`Bot Name`) to something really cool. You can also add an avatar for the bot.  
To add data to messages, use select with fields which available after you click on the `Message Text` field.<details><summary>Screenshot</summary>
  ![Action - Message (screenshot)](https://user-images.githubusercontent.com/4852791/100540536-e7a32a00-324e-11eb-8a7f-cf60561d15b0.png)
</details>

- To test that messages come to our server - click`Retest & Review`.   
If everything goes well, click `Retest & Review`, and then `Done editing`

## 4. Final step
Turn on our Zap!
Now, when something new appears, you will receive a message in the Discord channel<details><summary>Screenshot</summary>
  ![Final (screenshot)](http://puu.sh/F3Wz6/61c1ad91cc.png)
</details>

## 5. Examples
* News<details><summary>(screenshot)</summary>
&nbsp;
![News(screenshot)](http://puu.sh/FVGH7/a940f0e58a.png)
</details>

* Server status<details><summary>(screenshot)</summary>
&nbsp;
![Server status (screenshot)](http://puu.sh/FVGHx/07d982bce4.png)
</details>

</details>

## 6. Layout Examples
**You will need to replace the text in `{{}}` with the appropriate items from the drop-down list in Zapier**
* News
```
**{{title}}**

Author- {{raw__author__name}}
Link - {{link}}
```
* Server status
```
**{{title}}**

{{content}}

Server status - {{link}}
```