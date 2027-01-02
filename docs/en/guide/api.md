<h1 align="center" padding="100">Open interface</h1>

<p align="center">Create endless possibilities! </p>

> [!NOTE]
> **2027-01-02** These changes are in development on the LifeUp 1.109.7 and LifeUp Cloud 4.0.0 branches. Availability varies by channel. Read the `capabilities` string array from `GET /info` before use. If an older version omits a capability, keep the original value. Never probe with a write. Check again after switching phones or reconnecting.

?> In the v1.90 version, `LifeUp` has opened a variety of functional interfaces, and any external application integration is welcome. <br/>It also provides the “URL” effect for shop items, and users can directly use commodities to call external applications or the interface of `LifeUp`. <br/>These features can give your `LifeUp` unlimited possibilities, but it also requires a little learning understanding and hands-on ability.

**Last updated: 2027/01/02**

The API parameters and definitions in this document are based on **v1.109.7 (in development)**.

Update the App to a matching build before relying on the latest contract. If you have not received it yet, try the membership beta track or wait for rollout.

> [!TIP]
> **AI & MCP — the most powerful way to use this interface.** LifeUp ships an official [MCP server and Skills](/guide/api_mcp.md) (requires LifeUp Cloud). Install it in Cursor, Claude Desktop, Codex, or any MCP client, and the agent connects to your phone over the LAN and works with your data in plain language: sorting today's backlog, breaking down stats, designing tasks from your attribute levels, or building a complete themed gamification setup in one prompt — no coding required. Because MCP is open, you can also build your own client (a self-made web version, for example) on top of it. See **[MCP & Skills](/guide/api_mcp.md)** to get started.

## Scenario example

| Caller | Scenario | Notes |
| ------ | -------- | ----- |
|**LifeUp->Other Applications**<br/>Implemented through the "URL" effect of the shop item| **After using the shop item:**<br/>1. Use a browser to visit a webpage<br/>2. Jump to WeChat and scan Scan, or specify a small program<br/>3. Automatically add accounting records ([such as "Qianji" supports accounting interface](http://docs.qianjiapp.com/plugin/auto_tasker.html))<br/>4. Store the automation tool Tasker configuration (even share it in the Market), and automatically import the configuration into Tasker after use<br/>5. Trigger Tasker to change wallpaper<br/>6. ... (as long as the external application supports this method call) | [Tasker](https://play.google.com/store/apps/details?id=net.dinglisch.android.taskerm&hl=en_US&gl=US) is an automation tool and it supports exporting configuration as Uri |
|**LifeUp->LifeUp**<br/>Implemented through the "URL" effect of the shop item| **After using the shop item:**<br/>1. Open a specific page<br/>2. Increase the ATM interest rate<br/>3. The pop-up window allows the user to select the product and reduce the price of the product (price reduction coupon)<br/>4. Trigger a task to complete<br/>5. Pop up a custom motivational message<br/>6. Create a task reward template: just enter the name to create a task automatically<br/>7. Pop up The window asks the user for branch selection, creating a small contextual interaction<br/>8. More in-app operations... |  |
|**External applications/webpages->LifeUp** | **Configure automation tools:**<br/>1. Determine when the phone is turned on for the first time every day, complete the task of getting up early, or directly trigger the "getting up late" penalty<br/>2. After every 25 words, swipe a specific NFC card and automatically complete the task<br/>3. The GPS determines that a new place is reached, and unlocks the "new place" achievement<br/>4. When connecting to the working WIFI every day, trigger the unlocking condition progress to increase. After accumulating 20 days, unlock the achievement of "Worker"<br/>5. Reward yourself with "arrive home" gold coins when connecting to your home WIFI for the first time every day<br/>6. Capture notifications from other Tomato or Focus applications, and automatically record the timing  to `LifeUp`<br/>7. Capture the completion or end notification of sports and learning software, and automatically issue "strength" and "knowledge" experience points<br/>8. Within the time period set by yourself, every time you open your phone, you will trigger a penalty<br/>9. ...<br/>**External Application linkage/self-developed application:**<br/>1. If you are not satisfied with the Pomodoro of `LifeUp`: you can develop your own timing software, which can be a web application or Android application, and link with "LifeUp" through the interface to Add timing records or add rewards<br/>2. Modify some intelligence mini-games (such as a Wordle example below). When the game is successfully completed, trigger `LifeUp` to send rewards<br/>3. ... |  |

<br/>In other words, all the above scenarios are actually "events" that trigger "actions".

This update of `LifeUp` provides the event trigger point of "use of items", and then provides various "actions" (rewards, completion of tasks, etc.).

if you need

- Click the web button
- Swipe the NFC card
- Wake up every day to unlock the screen for the first time

This kind of event requires the intervention of external applications. For example, do secondary development yourself or use automation tools such as `Tasker` and `MacroDroid`.

**The LifeUp 1.90.2 update will add a series of "events", but these events can be received by automated tools or external applications.**

Can be used to achieve:

After using the item, trigger automated tools such as Tasker to switch the launcher wallpaper.

After completing the task, trigger an automated tool such as Tasker to open an app.

**In the 1.90.2 version, it is possible to realize the "LifeUp event" triggering "Tasker's operation".**

Tasker has extremely high permissions, which can be used to change wallpapers, uninstall apps, increase volume, choose to open specified apps, and more. You can even write UI interaction logic without programming foundation.

---

## Recommendations

**If you are not familiar with programming,** you can search and import special shop items directly in the [World] - [Market] - [Link]/[API]/[Automate] tag. You can also try to edit parameters to meet your needs.

**If you are familiar with computer knowledge,** you can try to read the following interface documentation and edit the desired effect yourself. And use it with automation software such as [*Tasker*](https://play.google.com/store/apps/details?id=net.dinglisch.android.taskerm). Even if you don't edit Tasker's configuration, as long as you can successfully install Tasker, you can import automated configurations shared by others in Market or other communities.

**If you have a programming foundation,** you can try to develop web pages or Android applications to make them integrated with LifeUp. This web page and customized versions of Wordle are some examples. You are also welcome to make and share automation tool configurations.

---

## Call other application

If you want to call an external application in *LifeUp*, you only need to add a "Link" effect to the shop item, **enter a web page or application-specific link**, and then use the shop item to trigger the call.

**The following are some examples (you can also go to "World"-"Market"-"Link" to view public items with interface call effects):**

- Browser to open Google: https://www.google.com
- Facebook: [fb://](fb://)
- Open an app using its package name/app ID: [market://launch?id=net.sarasarasa.lifeup](market://launch?id=net.sarasarasa.lifeup)
- ...

Theoretically, as long as the external APP provides the URL, you can jump by using the shop item.

**You can search for the application link you need by searching `URL Schemes` on Google.**

**These links have nothing to do with `LifeUp`, `LifeUp` only provides the jump URL function.**

**Therefore we do not and do not maintain a list of URLs. But you can view the public shop items containing the link effect on the [World]-[Market]-[Link] page.**

You can find an app's package name (aka ID):

- in its Play Store URL: https://play.google.com/store/apps/details?id=net.sarasarasa.lifeup
- by using an app manager app
- by using the App Info action in Tasker
- by using the Launch App action in Macrodroid

---

## Call LifeUp APIs

If you:

- Need to call the `LifeUp` interface in `LifeUp`. You only need to add a "link" effect to the shop item, input **a specific URL** according to the APIs documents, and then use the shop item to complete the call.
- Calling through the web page, you only need to jump to the LifeUp APIs by hyperlink.
- To call through the APP developed by yourself, you only need to use the Intent to jump to the corresponding interface link.
- Called by an automated tool (such as Tasker), fill in the corresponding API link in Tasker's Browser URL.

**Some examples:**

When you click the link below, "LifeUp" will prompt "You have learned to call APIs!".

<a href="lifeup://api/toast?text=You have learned to call APIs!&type=1&isLong=true">lifeup://api/toast?text=You have learned to call APIs!&type=1&isLong=true</a>

When you click the link below, you will get a coin in "LifeUp", and the reason for it is "Learn API Calls".

<a href="lifeup://api/reward?type=coin&content=Learn API Calls&number=1">lifeup://api/reward?type=coin&content=Learn API Calls&number=1</a>

If you copy the link to the item's "link" effect, using the item can also trigger the same effect.

**An example of external application linkage:**

[Wordle Clone (lifeupapp.fun)](https://wiki.lifeupapp.fun/en/example/wordle/index.html)

Wordle is a little word guessing game: guess words of length 5. Orange represents the word in the answer that contains the letter. Green is included and in the correct position.

**This version of Wordle supports linkage with "LifeUp":**

1. If you guess the word correctly, you can get 10 coins. And there is a customized reason for obtaining it.
2. If you fail to guess the word in the end, there will be a consolation prize of 1 coin.

![](_media/api/wordle.png ':size=30%')

<br/>

**Example of linkage with Tasker:**

> Tasker is invoked by selecting `Action Category`-`Program`-`Shortcut`. Enter the link starting with lifeup:// in the shortcut column.

Unlocking the screen for the first time after 5 o'clock every day can trigger the completion of the task you specify (such as getting up).

**Note: A Task Group Id is required to import this configuration. You can turn on [Developer Mode] in [Settings]-[Labs], and then check the gid on the task details page.**

If you have Tasker installed, [click here to import the configured tasks.](taskerproject://H4sIAAAAAAAAAKVWTW/bOBA9p7+CENCeshZlfcWtzMJts0ABY1EkaS49FKxE20xlSZDG3s2/3xmSku1ELer25OF7Q/LNB0fO7mT3XbUfJEjWtXPPY8Vez73AY7Cfe8mETwLuiRcX2ae2XulSGacG7ejKY3s196bEXmR5IUGJIEl4NONxMAvDMPMtaOiyEdDuFGJoEaKON4RRMA2vMl8NG1alXHcCIWsQpAsRIYA/tNrqgosozXxjEFJtlVgAi9mN6hSwu41iH+Rj5hNO/J3eWvl5XZmY6JqNiPGOjVttBcfV1q7AcOA4MBwYLvPpLMqK79IymqHZORk6yUcc8YDPfiEfsyf5SJ7k42/ddsA+V2Wdf1fFJXtfb5tSgWJU9kNqrveqgkNujmSj7rpAXZxj9MY08ZsNxrwFlNhvDca2JvFh50X2vq4KDbqulrqzV+qVdT/i7HlOSOjoi6zcdOJlpf4tqKy0cHjdiGCa+XXTAy1ymd/2Hpk/nGxF+CcqbEgmkJGaPqgc+po+8B+VNJmm05TPro5LWklM71Kv1OeGyR3ULHfZx8RLl/lGFx229SVV0tgEggGTS2pvsKBRRVLIpuIZSYBGlJyKQRlREiVpMEvO6C9qpmRopqbVVHKUhAYBi3woi8zBZSE9LnNMERzKfAut9W7XhzIOtUPWun10bYdu1DuynHvc859x059w4SmX+VbriOxgRHaY8mPZnRIrWXZYoc4h73ZV4R61icV11D16GRDvHvqzUjApdLUudZdvJrIq2loXEzATdnJzvby+X/xz9/V+cfNx8W55fStelfAGU4E7Fm0rH+0A9l+t4Q12yJln/Z6Ev+CxUeLL8kHu5aSU1Xpi9ZwvwJ7knhtlx700m79nTREMTVHiA9k1r31fNtrvX8jbtS7mL+myr2gNDXNSXPdM72Wr5bd+7u77yZ6XSrb1Dvp6DmvDqv+augWsHY6Jg20ovd3ugA7sdx4Awzf7XLtvmTEdWAhaF8OyEp/wxk4xXTU7YIBfIwqHrVFEwygm4+Tc8d0FVwTp4QQNAgwCPVKJo4zQ0uHO0fl1cBy2W5ncPUmYmSo0Sp6PlHRspHAeh/zHIyXk6TR+OlLSPxsp6W+MlNEmC8Znzhlz5YSLfsLFjgtHuMRxwbNZ1VfC/to/ZOLF/9uCy6GeCQAA)

![](_media/api/tasker_01.png ':size=30%')

![](_media/api/tasker_02.png ':size=30%')

<br/>

**How to use MacroDroid to call LifeUp APIs:**

> [MacroDroid](https://play.google.com/store/apps/details?id=com.arlosoft.macrodroid&hl=en_US&gl=US) is also an automation tool, it is free to download and the UI is easier to use.

1. Add macros, then set the conditions you need (or set them later)
2. Add `Actions`
3. Select `Applications`
4. Select `Open Website`
5. Enter a URL starting with `lifeup://` in the `Enter URL` field
6. **[Uncheck]** all the options below, such as `URL encode parameters`...
7. Save it, you can click the action, and then select the `Test action` to verify

<br/>

**Through this function, you can infinitely expand the possibility of LifeUp, whether you know about programming or not!**

Please see below for specific calling rules.

---

## Interface documentation

### Basics - Examples

| Type             | Description   |
| ---------------- | ------------- |
| Example          | <a href="lifeup://api/toast?text=You learned to call! &type=1&isLong=true">lifeup://api/toast?text=You learned to call! &type=1&isLong=true</a> |
| Interface format | fixed prefix/method name?parameter1=value1&parameter2=value2 |
| Fixed prefix     | lifeup://api/ |
| Method name      | toast         |
| Parameters       | ?text=You learned to call! &type=1&isLong=true |

<br/>

### Basics - Escaping (URL Encode)

If the value of your parameter contains special symbols such as +, space, =, %, &, #, etc., it needs to be escaped:

| Special characters | Meaning                                         | Replace to |
| :----------------- | :---------------------------------------------- | :--------- |
| +                  | The + sign in the URL represents a space        | +          |
| spaces             | spaces in URLs can be + or encoded              | %20        |
| /                  | separates directory and subdirectory            | %2F        |
| ?                  | separates the actual URL and parameters         | %3F        |
| %                  | Specify special characters                      | %          |
| #                  | means bookmark                                  | %23        |
| &                  | Separator between parameters specified in URL   | %26        |
| =                  | The value of the specified parameter in the URL | %3D        |

Take the interface of the above pop-up message as an example. If you want the final prompted text stands: `You have learned to call APIs!`
Then you need to replace the spaces to +, the final effect is:

<a href="lifeup://api/toast?text=You learned to call! &type=1&isLong=true">lifeup://api/toast?text=You learned to call! &type=1&isLong=true</a>
<br/>

**This is a simple coding tool implemented in Javascript:**

<iframe src="guide/html/url_encoded.html" frameborder="0" scrolling="no" width="90%"> </iframe>

<br/>

### Basics - LifeUp Data ID

Almost all data storage in LifeUp has a unique id.

Some of the following interfaces support modifying **specified** shop items and completing **specified** tasks.

For `LifeUp` to find the corresponding data, you need to provide it with an id.

**You can enable "Settings" - "Labs" - "Developer Mode" to view the original id of the data on each detail page in the app.**

For example, the attributes name displayed like "strength (1)", its attribute id is 1.

#### Task id

It can be viewed on the event details page.

id: If it is a repeating task, the id will be updated every time it repeats.

gid: The id of the item group. For the same repetitive task, its gid will not change.

#### List id

After enabling "Developer Mode", view it in the "Select List" pop-up window.

#### Attribute id

After enabling "Developer Mode", view it on the "Custom Attributes" page.

#### Shop item id

After enabling "Developer Mode", click on the shop item to view the details.

#### Achievement condition id

After customizing the unlock condition for the achievement "requires an external API call to unlock", you can see the condition id on the details page.and

<br/>

### Basics - Name Matching

When an API supports looking up tasks, shop items, or subtasks by name, LifeUp first tries an exact name match ignoring case. If no exact match is found, it falls back to fuzzy containment matching.

For example, if both "Coin" and "Coin Box" exist, passing `name=Coin` matches "Coin" first instead of whichever fuzzy result appears earlier.

If duplicate or similar names may be ambiguous, prefer passing the corresponding id.

<br/>

### Basics - Return Values

Some interfaces may have return values.

**If you are developing an Android application,** you can use the `onActivityResult` method to receive the return value.

**If you are using an automation application such as Tasker:**

Generally, such applications cannot receive return values ​​of type Activity. So you need to add a `broadcast` parameter and then use the `received intent` event to receive the return value.

For details, see the broadcast broadcast parameters below.

<br/>

### Basics - Unknown parameters

URL Scheme handlers only read query parameters listed in each method's parameter table. Extra parameters are ignored; the request can still succeed.

### Basics - JSON Data Structure

?> Requires v1.98.0+

This section introduces the commonly used JSON data structures in the API.

#### 1. Item Reward Structure

A JSON array specifying item rewards, each item containing an ID and quantity.

```json
[
    {
        "item_id": 1,
        "amount": 2
    },
    {
        "item_id": 2,
        "amount": 3
    }
]
```

#### 2. Achievement Unlock Condition Structure

Type `7` checks whether the current coin balance reaches `target`. It needs no related object. See the condition table for types that require `related_id`.

```json
[
    {
        "type": 7,
        "related_id": null,
        "target": 1000000
    }
]
```

#### 3. Purchase Limit Structure

`purchase_limit` is a JSON array. Each object represents one restriction rule.

| Field | Meaning | Type | Required | Notes |
| ----- | ------- | ---- | -------- | ----- |
| limitType | Restriction type | number | Yes | See the type table below |
| limitNumber | Primary numeric value | number | No* | Used by quantity/range based rules |
| maxNumber | Upper bound of a range | number | No | Used by attribute level range / owned item quantity range |
| limitId | Related target ID | number | No* | Required for attribute / item / task / task cycle / achievement based rules |
| extendInfo | Extra payload | string | No | Used by time-based rules; the value itself is a JSON string |

**Type definitions**

| limitType | Meaning | Required fields / notes |
| --------- | ------- | ----------------------- |
| 0 | Daily quantity limit | `limitNumber`: max times per day |
| 1 | Weekly quantity limit | `limitNumber`: max times per week |
| 2 | Monthly quantity limit | `limitNumber`: max times per month |
| 3 | Yearly quantity limit | `limitNumber`: max times per year |
| 10 | Attribute level rule | `limitId`: attribute ID<br/>`limitNumber`: minimum level<br/>`maxNumber`: optional maximum level |
| 20 | Daily time range | `extendInfo`: `{"startMinuteOfDay":540,"endMinuteOfDay":1320}` |
| 21 | Weekday selection | `extendInfo`: `{"weekdays":[1,2,3,4,5]}`<br/>Monday = 1, Sunday = 7 |
| 22 | Absolute time range | `extendInfo`: `{"startMillis":1710000000000,"endMillis":1710086400000}` |
| 23 | Month selection | `extendInfo`: `{"months":[1,6,12]}` |
| 24 | Day-of-month selection | `extendInfo`: `{"daysOfMonth":[1,15,31]}` |
| 30 | Owned item quantity rule | `limitId`: target item ID<br/>`limitNumber`: minimum owned count<br/>`maxNumber`: optional maximum owned count |
| 31 | Task completed rule | `limitId`: task ID |
| 32 | Achievement unlocked rule | `limitId`: achievement ID |
| 33 | Task cycle completed rule | `limitId`: repeat task group ID (`groupId`)<br/>Validated against the latest started cycle in that group |

**Notes**

- When `limitType=33`, `limitId` is not a task ID. It must be the repeat task `groupId`.

- Legacy-compatible payloads can omit `maxNumber` and `extendInfo`.
- `extendInfo` is a string field, so when calling the API through a URL, the JSON string inside it usually needs another layer of escaping/encoding.

**Example:**

```json
[
    {
        "limitType": 0,
        "limitNumber": 5
    },
    {
        "limitType": 10,
        "limitId": 1,
        "limitNumber": 5,
        "maxNumber": 10
    }
]
```

#### 4. Item Effect Structure

Effect `2` grants coins. This example sets the range from 100 to 200 coins.

```json
[
    {
        "type": 2,
        "info": {
            "min": 100,
            "max": 200
        }
    }
]
```

#### Effect Type Description

?> Types 10-16 are supported from v1.102.0+.

| Type Code | Meaning | Parameter Description |
| ------- | ---- | ------- |
| 0 | No special effect | No parameters |
| 1 | Not usable | No parameters |
| 2 | Add coins | min: Minimum coins<br/>max: Maximum coins (optional, defaults to min)<br/>using_limit: Whether to apply system limits (optional) |
| 3 | Remove coins | min: Minimum coins<br/>max: Maximum coins (optional, defaults to min)<br/>using_limit: Whether to apply system limits (optional) |
| 4 | Add experience | ids: Skill ID array<br/>value: Experience value (legacy, same as min)<br/>min: Minimum experience (optional, if value is not provided)<br/>max: Maximum experience (optional, defaults to min/value)<br/>using_limit: Whether to use limit (optional, default false) |
| 5 | Remove experience | ids: Skill ID array<br/>value: Experience value (legacy, same as min)<br/>min: Minimum experience (optional, if value is not provided)<br/>max: Maximum experience (optional, defaults to min/value)<br/>using_limit: Whether to use limit (optional, default false) |
| 6 | Simple synthesis | require_number: Required quantity<br/>item_id: Item ID |
| 7 | Open box | items: Item array, each item contains:<br/>- item_id: Item ID<br/>- amount: Quantity<br/>- probability: Probability<br/>- is_fixed_reward: Whether it is a fixed reward |
| 8 | Countdown | seconds: Countdown seconds |
| 9 | Web link | url: Link address<br/>use_web_view: Whether to use the built-in browser (optional, default false) |
| 10 | Record feeling | No parameters |
| 11 | Change coins (increase or decrease) | min: Minimum coins (can be negative)<br/>max: Maximum coins (optional, defaults to min)<br/>using_limit: Whether to apply system limits (optional) |
| 12 | Change experience (increase or decrease) | ids: Skill ID array<br/>value: Experience value (legacy, same as min)<br/>min: Minimum experience (can be negative)<br/>max: Maximum experience (optional, defaults to min/value)<br/>using_limit: Whether to use limit (optional, default false) |
| 13 | Add item stock | item_id: Target item ID<br/>min: Minimum stock change<br/>max: Maximum stock change (optional, defaults to min)<br/>using_limit: Whether to apply stock limits (optional) |
| 14 | Remove item stock | item_id: Target item ID<br/>min: Minimum stock change<br/>max: Maximum stock change (optional, defaults to min)<br/>using_limit: Whether to apply stock limits (optional) |
| 15 | Change item stock (increase or decrease) | item_id: Target item ID<br/>min: Minimum stock change (can be negative)<br/>max: Maximum stock change (optional, defaults to min)<br/>using_limit: Whether to apply stock limits (optional) |
| 16 | Play sound | file_name: Local sound file name (preferred)<br/>uri: Sound URI to import (alternative to file_name)<br/>display_name: Display name (optional) |

**Effect Example:**

Increase random gold:

```json
{
    "type": 2,
    "info": {
        "min": 100,
        "max": 200
    }
}
```

Increase experience points:

```json
{
    "type": 4,
    "info": {
        "ids": [1, 2],
        "value": 50,
        "using_limit": false
    }
}
```

Change coins (random +/-):

```json
{
    "type": 11,
    "info": {
        "min": -10,
        "max": 20
    }
}
```

Change item stock (random +/-):

```json
{
    "type": 15,
    "info": {
        "item_id": 1,
        "min": -3,
        "max": 5
    }
}
```

Play sound:

```json
{
    "type": 16,
    "info": {
        "display_name": "API test sound",
        "uri": "android.resource://net.sarasarasa.lifeup/raw/bellringing"
    }
}
```

Open box effect:

```json
{
    "type": 7,
    "info": {
        "items": [
            {
                "item_id": 1,
                "amount": 1,
                "probability": 50,
                "is_fixed_reward": false
            },
            {
                "item_id": 2,
                "amount": 1,
                "probability": 50,
                "is_fixed_reward": true
            }
        ]
    }
}
```

<br/>

### Popup message

**Method name:** toast

**Description:** Various styles of messages pop up

**Example:** <a href="lifeup://api/toast?text=Live well, eat well!&type=1&isLong=true">lifeup://api/toast?text=Live well, eat well!&type=1&isLong=true</a>

**Explanation:** The prompt "Live well, eat well!" pops up in a bonus style and displays it for a longer time.

> Click on the link of the example to test the effect

| Parameter | Meaning                | Type               | Example              | Required | Notes |
| --------- | ---------------------- | ------------------ | -------------------- | -------- | ----- |
| text      | Text message to prompt | Any text           | You learned to call! | yes      |       |
| type      | Text style type        | Number from 0 to 6 | 1                    | no       | 0 - Normal style<br/>1 - Bonus style<br/>2 - Tomato style<br/>3 - Success style<br/>4 - Prompt style<br/>5 - Warning style<br/>6 - Error style |
| isLong    | Display duration       | true or false      | true                 | no       | true - long<br/>false - short |

<br/>

### Reward

**Method name:** reward

**Description:** Provide the reward directly. The reason for the reward can be customized.

**Example:**

- Get 1 coin, and the reason for getting it is "Learn API Calls". And the reason will be displayed on the gold coin details page:

  <a href="lifeup://api/reward?type=coin&content=Learn API Calls&number=1">lifeup://api/reward?type=coin&content=Learn API Calls&number=1</a>

- Get 300 experience points for "Learning, Creativity" , and the reason for obtaining them is "Learn API Calls". And the reason will be displayed on the EXP details page:

  <a href="lifeup://api/reward?type=exp&content=Learn API Calls&number=300&skills=2&skills=6">lifeup://api/reward?type=exp&content=Learn API Calls&number=300&skills=2&skills=6</a>

- Obtained 1 fuzzy matching "treasure" item, and the reason for getting it is "Learn API Calls". And the reason will be displayed on the inventory history page:

  <a href="lifeup://api/reward?type=item&content=Learn API Calls&number=1&item_name=treasure">lifeup://api/reward?type=item&content=Learn API Calls&number=1&item_name=treasure</a>

| Parameter | Meaning                       | Type                            | Example            | Required | Notes                            |
| --------- | ----------------------------- | ------------------------------- | ------------------ | -------- | -------------------------------- |
| type      | reward type                   | currently only supported following values: <br/>coin<br/>exp<br/>item | coin | yes | coin - coins<br/>exp - experience points<br/>item - shop items |
| content   | reward reason                 | any text                        | Learning API Calls | Yes      |                                  |
| skills    | skills (attributes)           | array of numbers greater than 0 | 1                  | No       | Available only when type is exp<br/>Supported arrays (eg &skills=1&skills=2&skills=3)<br/>For how to obtain, see above The article "Basic Knowledge - LifeUp Data ID" |
| number    | number of rewards             | a number greater than 0         | 1                  | Yes      | If it is a gold coin, the maximum value is 999999<br/>If it is an experience value, the maximum value is 99999<br/>If it is an item, the maximum value is 999999 (values above the limit are clamped)<br/>With Settings → Labs → Reduce App Restrictions enabled, the coin/item limit is 999999999 and the experience limit is 99999999 |
| item_id   | item id                       | number greater than 0           | 1                  | no*      | only available when type is item |
| item_name | item name                     | any text                        | treasure           | no*      | only available when type is item, fuzzy matching with item names |
| silent    | whether to disable UI prompts | true or false                   | false              | no       | default is false                 |

<br/>

### Penalty

**Method name:** penalty

**Description:** Provide a penalty directly. The reason for the penalty can be customized.

**Example:** *Basically the same as the reward interface

- Penalize 1 coin, the reason for obtaining it is "sleep in". And the reason will be displayed on the coin details page:

  <a href="lifeup://api/penalty?type=coin&content=sleep in&number=1">lifeup://api/penalty?type=coin&content=sleep in&number=1</a>

- Penalize 300 "Strength" experience points for "sleep in". And the reason will be displayed on the EXP details page:

  <a href="lifeup://api/penalty?type=exp&content=sleep in&number=300&skills=1">lifeup://api/penalty?type=exp&content=sleep in&number=300&skills=1</a>

- Penalize 1 fuzzy matching "treasure" item for "sleep in". And the reason will be displayed on the inventory history page:

  <a href="lifeup://api/penalty?type=item&content=sleep in&number=1&item_name=treasure">lifeup://api/penalty?type=item&content=sleep in&number=1&item_name=treasure</a>

| Parameter | Meaning                       | Type                                                 | Example  | Required | Notes            |
| --------- | ----------------------------- | ---------------------------------------------------- | -------- | -------- | ---------------- |
| type      | penalty type                  | Currently only supported: <br/>coin<br/>exp<br/>item | coin     | yes      | coin - coins<br/>exp - experience points<br/>item - shop items |
| content   | reason for penalty            | any text                                             | Sleep In | Yes      |                  |
| skills    | skills (attributes)           | array of numbers greater than 0                      | 1        | No       | Available only when type is exp<br/>Supported arrays (eg &skills=1&skills=2&skills=3)<br/>For how to obtain, see above The article "Basic Knowledge - LifeUp Data ID" |
| number    | number of rewards             | a number greater than 0                              | 1        | Yes      | If it is a coin, the maximum value is 999999<br/>If it is an experience value, the maximum value is 99999<br/>If it is an item, the maximum value is 999999 (values above the limit are clamped)<br/>With Settings → Labs → Reduce App Restrictions enabled, the coin/item limit is 999999999 and the experience limit is 99999999 |
| item_id   | item id                       | number greater than 0                                | 1        | no*      | only available when type is item |
| item_name | item name                     | any text                                             | treasure | no*      | only available when type is item, fuzzy matching with item names |
| silent    | whether to disable UI prompts | true or false                                        | false    | no       | default is false |

<br/>

### Edit Coin

**Method name:** edit_coin

**Description:** Edit the user's coin balance directly. The current coin amount will be set to the specified value. The reason for the change can be customized and will be displayed in the coin history.

**Example:**

- Set coins to 1000 with reason "API adjustment": <a href="lifeup://api/edit_coin?coin=1000&content=API adjustment">lifeup://api/edit_coin?coin=1000&content=API adjustment</a>
- Set coins to 500 silently: <a href="lifeup://api/edit_coin?coin=500&silent=true">lifeup://api/edit_coin?coin=500&silent=true</a>

| Parameter | Meaning | Type | Example | Required | Notes |
| --------- | ------- | ---- | ------- | -------- | ----- |
| coin | Target coin amount | number >= 0 | 1000 | Yes | The final coin balance after the operation, maximum value is 999999 |
| content | Reason for change | any text | API adjustment | No | Defaults to system default reason if not provided |
| reason | Reason for change (alias) | any text | API adjustment | No | Alternative to content parameter |
| silent | Disable UI notification | true or false | false | No | Defaults to false, set to true to suppress toast message |

<br/>

### Tasks

#### Add a Task

?> Some fields like `pin` requires v1.98.0+

**Method name:** add_task

**Description:** Create a task directly

When the API creates a negative task (`task_type=2`), it sets both `coin_penalty_factor` and `exp_penalty_factor` to `1`, even if the request or template specifies `0` or another value.

**Example:**
[lifeup://api/add_task?todo=This is an auto-added task&notes=notes&coin=10&coin_var=1&exp=2048&skills=1&skills=2&skills=3&category=0&item_name=coin](lifeup://api/add_task?todo=This is an auto-added task&notes=notes&coin=10&coin_var=1&exp=2048&skills=1&skills=2&skills=3&category=0&item_name=coin)

`lifeup://api/add_task?todo=Yoga&frequency=1&deadline=1924992000000&reminder_before_deadline_ms=600000&repeat_end_mode=0&repeat_target_times=3&repeat_end_behavior=1`

`task.auto_rewards` — Set either flag or both to `true` to calculate rewards from the final `importance` and `difficulty`. XP also uses the number of distinct selectable `skills`. Only the amounts are saved. Omit a flag or pass `false` for normal numeric behavior.

For example, with skill 2 available, this saves 70 coins and 390 XP.

`lifeup://api/add_task?todo=Study&importance=4&difficulty=2&skills=2&auto_coin=true&auto_exp=true`

`/info` → `capabilities` — Check the corresponding capabilities first. Older clients may ignore new parameters and still apply other changes.

- Choose only one of `remind_time`, either relative reminder or clearing the reminder. Offsets require the corresponding time. Zero means at that time.
- An explicit mode selects the matching positive value. Otherwise add prefers a supplied date and edit prefers a positive count. Zero alone never clears a rule. Defaults to termination and an inclusive end.

| Parameter         | Meaning             | Values                | Example   | Required | Notes                           |
| ---------------- | ------------------- | -------------------- | --------- | -------- | ------------------------------- |
| todo             | Task content        | any text             | Write diary | Yes     |                                |
| notes            | Notes               | any text             | Notes      | No       | Defaults to empty               |
| coin             | Coin reward         | number >= 0         | 10         | No       | Defaults to 0, subject to system limits                   |
| coin_var         | Coin reward variance| number >= 0          | 1          | No       | Defaults to 0; if >0, random reward between [coin, coin+coin_var] |
| auto_coin | Calculate coins once | `true`, `false` | true | No | Replaces `coin` and sets `coin_var` to 0. |
| auto_exp | Calculate XP once | `true`, `false` | true | No | Replaces `exp`. No eligible skills means 0 XP. |
| exp              | Experience reward   | number >= 0          | 100        | No       | Defaults to 0, subject to system limits                   |
| skills           | Skill IDs           | array of numbers > 0 | 1          | No       | Supports arrays (e.g., &skills=1&skills=2) |
| category         | List ID             | number >= 0          | 0          | No       | Defaults to 0 (default list); smart lists not allowed |
| frequency        | Repeat frequency    | integer              | 0          | No       | Defaults to 0 (once)<br/>0 - Once<br/>1 - Daily<br/>N (N>1) - Every N days<br/>-1 - Unlimited<br/>-3 - Ebbinghaus (requires v1.99.1)<br/>-4 - Monthly<br/>-5 - Yearly |
| weekdays         | Weekdays            | `1,3,5` or `none`    | 1,3,5      | No       | v1.106.0+; 1=Monday … 7=Sunday, days **to repeat**. If present, frequency must be omitted or 1. `none` is rejected on add; on edit, `none` clears back to daily. All 7 days is treated as daily |
| importance       | Importance level    | [1, 4]              | 1          | No       | Defaults to 1                   |
| difficulty       | Difficulty level    | [1, 4]              | 1          | No       | Defaults to 1                   |
| deadline         | Due time            | timestamp (milliseconds) | 1640995200000 | No |                               |
| no_deadline      | No deadline         | true/false         | true      | No       | v1.104.0+; only valid for repeating tasks. Passing `&no_deadline=true` clears the specific due time |
| color            | Tag color           | color string         | #66CCFF    | No       | # must be escaped as %23        |
| background_url   | Background image URL| web URL             | http://example.com/bg.jpg | No | Must be accessible web image |
| background_alpha | Background opacity  | float between [0, 1] | 0.5        | No       | Defaults to 1.0                |
| enable_outline   | Enable text outline | true or false       | false      | No       | Only valid with background_url, adds outline to text for better readability |
| use_light_remark_text_color | Use light text for notes | true or false | false | No | Only valid with background_url, uses light color for notes text |
| start_time       | Start time          | timestamp (milliseconds) | 1640995200000 | No | Task start time              |
| auto_use_item    | Auto use reward items| true or false      | false      | No       | Automatically use rewards on completion |
| remind_time      | Reminder time       | timestamp (milliseconds) | 1640995200000 | No | Task reminder time          |
| reminder_before_start_ms | Reminder before start | ≥ 0 ms | 0 | No | `task.relative_reminder` |
| reminder_before_deadline_ms | Reminder before deadline | ≥ 0 ms | 600000 | No | `task.relative_reminder` |
| pin              | Pin task            | true or false       | false      | No       | Pin task to top                |
| words            | Completion reward text | any text         | Great job! | No       | Motivational text shown when task is completed |
| frozen           | Freeze status       | true or false       | false      | No       | Defaults to false              |
| freeze_until     | Freeze until        | timestamp (milliseconds) | 1640995200000 | No | Only effective when frozen is true |
| coin_penalty_factor | Coin penalty factor| float between [0, 100) | 0.5    | No       |                               |
| exp_penalty_factor | Experience penalty factor| float between [0, 100) | 0.5 | No    |                               |
| write_feelings   | Enable feelings     | true or false       | false      | No       | Defaults to false              |
| item_id          | Item ID             | number > 0          | 1          | No*      | Either item_id or item_name required |
| item_name        | Item name           | any text            | Treasure   | No*      | Either item_id or item_name required |
| item_amount      | Item quantity       | [1, 99]             | 1          | No       | Defaults to 1                  |
| items            | Item rewards        | JSON text           | See [Item Rewards Structure](#1-item-rewards-structure) | No | Set multiple item rewards |
| task_type        | Task type           | [0, 4]              | 0          | No       | Requires v1.99.1<br/>0 - Normal task<br/>1 - Count task<br/>2 - Negative task<br/>3 - API task<br/>4 - Timed task (v1.102.0+) |
| target_times     | Target times        | number > 0          | 1          | No       | Only valid when task_type is 1 (count task) |
| is_affect_shop_reward | Affect shop reward | true/false      | false    | No       | Only valid when task_type is 1 (count task), whether to affect the reward calculation of items |
| enable_proportional_settlement | Enable proportional settlement | true/false | false | No | v1.104.0+; only valid when task_type is 1 (count task). When enabled, count progress settlement grants rewards proportionally, and final completion will not grant already-settled rewards again |
| expected_focus_minutes | Expected focus minutes | number > 0 | 25 | No | Only valid when task_type is 4 (timed task); defaults to 25 (v1.102.0+) |
| repeat_end_mode | Repeat end mode | 0 or 1 | 0 | No | Only valid for repeating tasks (frequency is not 0 / -1)<br/>0 - End by count<br/>1 - End by date (v1.102.0+) |
| repeat_target_times | Repeat end count | number > 0 | 3 | No | Used when repeat_end_mode=0 (or inferred by presence of this field); do not confuse with target_times (v1.102.0+) |
| repeat_end_date | Repeat end date | timestamp (milliseconds) | 1640995200000 | No | Used when repeat_end_mode=1 (or inferred by presence of this field) (v1.102.0+) |
| repeat_end_behavior | Repeat end behavior | 0 or 1 | 0 | No | 0 - Terminate task after reaching end condition<br/>1 - Freeze task after reaching end condition (v1.102.0+) |
| repeat_end_inclusive | Include end time | `true` / `false` | true | No | `repeat_end_mode=1`<br/>`task.repeat_end_mode` |

**Response:**

| Field    | Type    | Description      | Example | Notes                    |
| -------- | ------- | ---------------- | ------- | ------------------------ |
| task_id  | Number  | Task ID          | 1000    |                          |
| task_gid | Number  | Task group ID    | 1000    |                          |

<br/>

#### Complete a Task

**Method name:** complete

**Description:** Trigger task completion. Only unfinished tasks will be searched.

**Example:**

- Complete the task with id 1: [lifeup://api/complete?id=1](lifeup://api/complete?id=1)
- Complete the task with "task group id" of 1: [lifeup://api/complete?gid=1](lifeup://api/complete?gid=1)
- Search for tasks by name and complete them: <a href="lifeup://api/complete?name=Start using&ui=true">lifeup://api/complete?name=Start using&ui=true</a>

**Explanation:**

Each task has an id.

For repeating tasks, the id will be refreshed every time, but the "task group id" will remain the same.

The method of obtaining the id is to open the "Developer Mode" on the "Labs" page and then view it on the "Task Details" page.

| Parameter | Meaning                         | Type                  | Example | Required | Notes |
| --------- | ------------------------------- | --------------------- | ------- | -------- | ----- |
| id        | task id                         | number greater than 0 | 1       | no*      | task id; if it is a repeating task, the id will be updated every time it repeats. |
| gid       | task group id                   | number greater than 0 | 1       | no*      | task group id; |
| name      | name                            | any text              | get up  | no*      | fuzzy search, only one of the tasks found |
| ui        | Whether to display the popup UI | true or false         | true    | no       | the default is false, only a message is displayed in the background |
| count                    | Count value                        | Number                                                 | 1         | No       | Only applicable to count tasks, please use in conjunction with the `count_set_type` parameter     |
| count_set_type           | How to set the count value         | One of the following:<br/>absolute<br/>relative        | absolute  | No       | Default is relative<br/>absolute - Set the target to the value directly<br/>relative - Add or subtract based on the original value |
| count_force_sum_up       | Force tally of count task rewards  | true or false                                          | true      | No       |                                                                                                    |
| reward_factor            | Reward factor                      | Floating point number greater than 0                   | 1.1       | No       | Not applicable to count tasks<br/>Reward factor affects the amount of experience and coins (not the quantity of goods) |

`/info` → `capabilities` → `complete.freeze`. When a regular local repeating task reaches its end, `repeat_end_behavior=1` creates and freezes the next occurrence. Zero stops repetition.

`lifeup://api/complete?gid=1&ui=false`

With `ui=false`, synchronous completion returns `id` and `operation=complete`. This includes count tasks that finish, but excludes progress-only updates. If another occurrence is created, the response also includes its `next_task_id` and frozen status `next_frozen`.

Punishment tasks are given up and return `id`, `operation=give_up` and `desc`.

**Notice:**

1. In order to be able to match the task, one of id, gid, and name must be provided.
2. Timed tasks cannot be completed manually via this API (v1.102.0+).

<br/>

#### Give up a Task

**Method name:** give_up

**Description:** Trigger the task to give up.

**Example:**

- Search for tasks by name and give up: [lifeup://api/give_up?name=get up early](lifeup://api/give_up?name=get up early)

**Explanation:**

| Parameter | Meaning       | Type                  | Example | Required | Notes |
| --------- | ------------- | --------------------- | ------- | -------- | ----- |
| id        | task id       | number greater than 0 | 1       | no*      | task id; if it is a repeating task, the id will be updated every time it repeats. |
| gid       | task group id | number greater than 0 | 1       | no*      | task group id; |
| name      | name          | any text              | get up  | no*      | fuzzy search, operate on only one matched task |

**Notice:**

1. In order to be able to match the task, one of id, gid, and name must be provided.

<br/>

#### Freeze a task

**Method name:** freeze

**Description:** Trigger task freeze, only for repeating tasks.

**Example:**

- Search for tasks by name and freeze: [lifeup://api/freeze?name=get up early](lifeup://api/freeze?name=get up early)

**Explanation:**

| Parameter | Meaning       | Type                  | Example | Required | Notes |
| --------- | ------------- | --------------------- | ------- | -------- | ----- |
| id        | task id       | number greater than 0 | 1       | no*      | task id; if it is a repeating task, the id will be updated every time it repeats. |
| gid       | task group id | number greater than 0 | 1       | no*      | task group id; |
| name      | name          | any text              | get up  | no*      | fuzzy search, operate on only one matched task |
| time      | Freeze until  | timestamp             | 1661688800682 | no | - |

**Notice:**

1. In order to be able to match the task, one of id, gid, and name must be provided.

<br/>

#### Unfreeze a task

**Method name:** unfreeze

**Description:** Trigger task unfreeze.

**Example:**

- Search for tasks by name and unfreeze: [lifeup://api/unfreeze?name=get up early](lifeup://api/unfreeze?name=get up early)

**Explanation:**

| Parameter | Meaning       | Type                  | Example | Required | Notes |
| --------- | ------------- | --------------------- | ------- | -------- | ----- |
| id        | task id       | number greater than 0 | 1       | no*      | task id; if it is a repeating task, the id will be updated every time it repeats. |
| gid       | task group id | number greater than 0 | 1       | no*      | task group id; |
| name      | name          | any text              | get up  | no*      | fuzzy search, operate on only one matched task |

**Notice:**

1. In order to be able to match the task, one of id, gid, and name must be provided.

<br/>

#### Delete a task

**Method name:** delete_task

**Description:** Delete a task.

**Example:**

- Search for tasks by name and delete it: [lifeup://api/delete_task?name=get up early](lifeup://api/delete_task?name=get up early)

**Explanation:**

| Parameter | Meaning       | Type                  | Example | Required | Notes |
| --------- | ------------- | --------------------- | ------- | -------- | ----- |
| id        | task id       | number greater than 0 | 1       | no*      | task id; if it is a repeating task, the id will be updated every time it repeats. |
| gid       | task group id | number greater than 0 | 1       | no*      | task group id; |
| name      | name          | any text              | get up  | no*      | fuzzy search, operate on only one matched task |

**Notice:**

1. In order to be able to match the task, one of id, gid, and name must be provided.

<br/>

### Edit Task

?> Requires v1.98.0+

**Method name:** edit_task

**Description:** Edit content and properties of an existing task

**Example:**
[lifeup://api/edit_task?id=1&todo=Modified task content&notes=notes&coin=10&exp=20&skills=1&skills=2&category=0](lifeup://api/edit_task?id=1&todo=Modified task content&notes=notes&coin=10&exp=20&skills=1&skills=2&category=0)

`lifeup://api/edit_task?id=1&auto_start=true&clear_reminder=true`

`task.auto_rewards` — Set either flag or both to `true` to calculate rewards from the final `importance` and `difficulty`. XP also uses the number of distinct selectable `skills`. Only the amounts are saved. Omit a flag or pass `false` for normal numeric behavior.

This edit recalculates only coins. Send the flag again on later edits to recalculate.

`lifeup://api/edit_task?id=1&difficulty=3&auto_coin=true`

For monthly or yearly repeats, changing a date updates that day in future cycles. The last day of a month stays at month end.

`/info` → `capabilities` — Check the corresponding capabilities first. Older clients may ignore new parameters and still apply other changes.

- Choose only one of `remind_time`, either relative reminder or clearing the reminder. Offsets require the corresponding time. Zero means at that time.
- An explicit mode selects the matching positive value. Otherwise add prefers a supplied date and edit prefers a positive count. Zero alone never clears a rule. The count must be at least the current cycle. Omitted behavior and inclusivity retain their values, defaulting to termination and an inclusive end.
- Use valid numbers and the flags `true` or `false`. For example, `repeat_target_times=abc` returns `invalid_parameter` and leaves the title and rewards in the same edit unchanged.
- `task.edit_fields` — Omitted fields keep their values. `skills=` clears attributes and `items=[]` clears item rewards. Changing count targets or rewards may reset progress and reverse settled rewards. If changing the target count or attributes resets proportional settlement, previously awarded XP is deducted from the original attributes.
- Unfinished, unfrozen tasks schedule reminders using the saved, recalculated time. Removing the deadline disables the old deadline reminder.
- For local tasks set to start on the due date, changing `deadline` recalculates the start time and relative reminders. Only `start_time` or `auto_start=true` explicitly switches the start mode.

| Parameter           | Meaning              | Values                | Example   | Required | Notes                           |
| ------------------ | -------------------- | -------------------- | --------- | -------- | ------------------------------- |
| id                 | Task ID              | number greater than 0 | 1        | No*      | One of id, gid, or name required |
| gid                | Task group ID        | number greater than 0 | 1        | No*      | One of id, gid, or name required |
| name               | Task name            | any text             | Write diary| No*      | One of id, gid, or name required |
| todo               | Task content         | any text             | Write weekly| No      |                                |
| notes              | Notes                | any text             | Note content| No      |                                |
| coin               | Coin reward          | number >= 0         | 10        | No       | Coins earned upon completion, subject to system limits    |
| coin_var           | Coin variance        | number greater than 0 | 1        | No       | Random reward between [coin, coin+coin_var] |
| auto_coin | Calculate coins once | `true`, `false` | true | No | Replaces `coin` and sets `coin_var` to 0. |
| auto_exp | Calculate XP once | `true`, `false` | true | No | Replaces `exp`. No eligible skills means 0 XP. |
| exp                | Experience reward    | number >= 0          | 20        | No       | Experience points earned, subject to system limits        |
| skills             | Skill IDs            | array of numbers greater than 0 | 1 | No    | Supports arrays (e.g., &skills=1&skills=2) |
| category           | List ID              | number greater than or equal to 0 | 0 | No  | 0 for default list, smart lists not supported |
| frequency          | Repeat frequency     | integer              | 0         | No       | Defaults to 0 (once)<br/>0 - Once<br/>1 - Daily<br/>N (N>1) - Every N days<br/>-1 - Unlimited<br/>-3 - Ebbinghaus (requires v1.99.1)<br/>-4 - Monthly<br/>-5 - Yearly |
| weekdays           | Weekdays             | `1,3,5` or `none`    | 1,3,5     | No       | v1.106.0+; same as add_task. Omit to leave unchanged; `none` clears to daily; setting frequency to a non-1 value also clears weekdays |
| importance         | Importance level     | [1, 4]              | 1         | No       | Defaults to 1                   |
| difficulty         | Difficulty level     | [1, 4]              | 2         | No       | Defaults to 1                   |
| deadline           | Due date             | timestamp (milliseconds) | 1640995200000 | No |                               |
| no_deadline        | No deadline          | true/false         | true     | No       | v1.104.0+; only valid for repeating tasks. Passing `&no_deadline=true` clears the specific due time |
| remind_time        | Reminder time        | timestamp (milliseconds) | 1640995200000 | No |                               |
| reminder_before_start_ms | Reminder before start | ≥ 0 ms | 0 | No | `task.relative_reminder` |
| reminder_before_deadline_ms | Reminder before deadline | ≥ 0 ms | 600000 | No | `task.relative_reminder` |
| clear_reminder | Clear reminder | `true` / `false` | true | No | `remind_time=null` leaves the reminder unchanged.<br/>`edit_task.clear_reminder` |
| auto_start | Restore automatic start | `true` / `false` | true | No | Local non-Ebbinghaus tasks only. Cannot combine with `start_time`<br/>`edit_task.auto_start` |
| clear_background | Remove background | `true` / `false` | true | No | Cannot combine with `background_url`, `background_alpha`, `enable_outline`, `use_light_remark_text_color`<br/>`edit_task.clear_background` |
| start_time         | Start time           | timestamp (milliseconds) | 1640995200000 | No |                               |
| color              | Tag color            | color string         | #66CCFF   | No       | # must be escaped as %23        |
| background_url     | Background image URL | web URL address      | http://example.com/bg.jpg | No |                         |
| background_alpha   | Background opacity   | floating point between [0, 1] | 0.5 | No   |                                |
| enable_outline | Enable text outline | true or false | false | No | Can style an existing background without replacing it |
| use_light_remark_text_color | Use light text for notes | true or false | false | No | Can style an existing background without replacing it |
| item_id            | Item ID              | number greater than 0 | 1        | No*      | One of item_id or item_name required |
| item_name          | Item name            | any text             | Treasure  | No*      | One of item_id or item_name required |
| item_amount        | Item amount          | [1, 99]             | 1         | No       | Defaults to 1                   |
| items              | Items reward JSON    | JSON text           | [{"itemId":1,"amount":1}] | No | Set multiple item rewards |
| auto_use_item      | Auto use item        | true or false        | false     | No       |                                |
| frozen             | Freeze status        | true or false        | false     | No       | Defaults to false              |
| freeze_until       | Freeze until         | timestamp (milliseconds) | 1640995200000 | No | Only effective when frozen is true |
| coin_penalty_factor| Coin penalty factor  | floating point between [0, 100) | 0.5 | No |                                |
| exp_penalty_factor | Experience penalty factor | floating point between [0, 100) | 0.5 | No |                             |
| write_feelings     | Enable feelings      | true or false        | false     | No       |                                |
| pin                | Pin task             | true or false        | false     | No       |                                |
| words              | Completion reward text | any text           | Great job!| No       | Motivational text shown when task is completed |
| task_type        | Task type           | [0, 4]              | 0          | No       | Requires v1.99.1<br/>0 - Normal task<br/>1 - Count task<br/>2 - Negative task<br/>3 - API task<br/>4 - Timed task (v1.102.0+) |
| target_times     | Target times        | number > 0          | 1          | No       | Only valid when task_type is 1 (count task) |
| is_affect_shop_reward | Affect shop reward | true/false      | false    | No       | Only valid when task_type is 1 (count task), whether to affect the reward calculation of items |
| enable_proportional_settlement | Enable proportional settlement | true/false | false | No | v1.104.0+; only valid when task_type is 1 (count task). For existing count tasks, this parameter can be passed alone to turn proportional settlement on or off; changing this setting or reward configuration may reset or roll back settled progress according to app rules |
| expected_focus_minutes | Expected focus minutes | number > 0 | 25 | No | Only valid when task_type is 4 (timed task); defaults to 25 (v1.102.0+) |
| repeat_end_mode | Repeat end mode | 0 or 1 | 0 | No | 0 → `repeat_target_times`, 1 → `repeat_end_date`. `task.repeat_end_mode` |
| repeat_target_times | Repeat end count | number > 0 | 3 | No | `repeat_end_mode=0`, ≥ `current_cycle` (v1.102.0+) |
| repeat_end_date | Repeat end date | timestamp (milliseconds) | 1640995200000 | No | Only valid for repeating tasks (frequency is not 0 / -1) (v1.102.0+) |
| repeat_end_behavior | Repeat end behavior | 0 or 1 | 0 | No | 0 - Terminate task after reaching end condition<br/>1 - Freeze task after reaching end condition (v1.102.0+) |
| repeat_end_inclusive | Include end time | `true` / `false` | true | No | `repeat_end_mode=1`<br/>`task.repeat_end_mode` |
| clear_repeat_end | Remove repeat end | `true` / `false` | true | No | Local non-Ebbinghaus tasks only. Removing the end rule also requires an unfinished task. Cannot combine with `repeat_target_times`, `repeat_end_*`<br/>`edit_task.clear_repeat_end` |
| coin_set_type     | How to set coin value | One of:<br/>absolute<br/>relative | absolute | No | absolute - directly set coin to value<br/>relative - add/subtract from original coin value |
| exp_set_type      | How to set exp value | One of:<br/>absolute<br/>relative | absolute | No | absolute - directly set exp to value<br/>relative - add/subtract from original exp value |

**Response:**

| Field     | Type    | Description      | Example | Notes             |
| --------- | ------- | ---------------- | ------- | ---------------- |
| task_id   | Number  | Task ID          | 1000    |                  |
| task_gid  | Number  | Task group ID    | 1000    |                  |
| current_cycle | Number | Current cycle | 2 |  |
| repeat_end_enabled | `true` / `false` | Repeat end set | true |  |
| repeat_end_mode | Number | Repeat end mode | 0 | `repeat_end_enabled=true` |
| repeat_end_behavior | Number | Repeat end behavior | 1 | `repeat_end_enabled=true` |
| repeat_end_inclusive | `true` / `false` | Include end time | true | `repeat_end_enabled=true` |
| repeat_target_times | Number | Repeat end count | 3 | `repeat_end_mode=0` |
| repeat_end_date | Number | Repeat end date | 1924992000000 | `repeat_end_mode=1` |
| auto_start | `true` / `false` | Automatic start | true |  |
| reminder_enabled | `true` / `false` | Reminder set | true |  |
| background_enabled | `true` / `false` | Custom background set | false |  |

<br/>

### Task Templates

?> Introduced in v1.102.0+

**Method name:** task_template

**Description:** Manage task templates, preview a task or create one from a template.

If the template uses automatic XP and the phone hasn’t hidden automatic rewards, `method=apply` recalculates XP from importance, difficulty and the number of distinct eligible skills selected. For negative tasks, both penalty factors are always `1` on creation.

**Examples:**

- List templates: `lifeup://api/task_template?method=list`
- Create from parameters: `lifeup://api/task_template?method=create&name=MyTemplate&todo=Write diary&frequency=0`
- Create from an existing task: `lifeup://api/task_template?method=create&name=MyTemplate&from_task_id=1`
- Get template: `lifeup://api/task_template?method=get&id=1`
- Update template name: `lifeup://api/task_template?method=update&id=1&name=NewName`
- Update template content from a task: `lifeup://api/task_template?method=update&id=1&from_task_id=1`
- Delete template: `lifeup://api/task_template?method=delete&id=1`
- Update selected fields (`task_template.patch`) → `lifeup://api/task_template?method=update&id=1&importance=3`
- Preview (`task_template.preview`) → `lifeup://api/task_template?method=preview&id=1`
- Create task (`task_template.apply`) → `lifeup://api/task_template?method=apply&id=1`

`/info` → `capabilities` — Check the corresponding capabilities first. Older clients may ignore new parameters and still apply other changes.

`method=update` can rename the template, replace its content from a task or patch only these fields → `todo`, `notes`, `words`, `category`, `category_id`, `importance`, `difficulty`, `exp`, `coin`, `coin_var`, `frequency`, `weekdays`. Do not combine patches with `from_task_id` or `from_task_gid`. `todo` must be nonblank, rewards nonnegative and `weekdays` follows `edit_task` rules.

Preview uses the phone’s time zone and defaults without saving a task. Only applicable time fields are returned. Each application creates a new task with unfinished subtasks.

Preview shows the amounts calculated by the phone, including automatic rewards. Saved one-time and unlimited templates (`frequency=0` and `frequency=-1`) retain inactive repeat end targets and behavior.

Removing the deadline can leave a saved reminder offset. Until a deadline is set again, preview omits that reminder and applying the template schedules no such alarm. Direct task creation or editing rejects `reminder_before_deadline_ms` without a deadline.

| Parameter | Meaning | Value | Example | Required | Notes |
| --------- | ------- | ----- | ------- | -------- | ----- |
| method | Operation | list / get / create / update / delete / preview / apply | list | Yes | - |
| id | Template id | number > 0 | 1 | No* | Required for get/update/delete/preview/apply (`template_id`) |
| template_id | Template id | number > 0 | 1 | No* | Alias of id |
| name | Template name | text | MyTemplate | No* | Required for create, optional for update |
| from_task_id | Build from task id | number > 0 | 1 | No | For create/update |
| from_task_gid | Build from task group id | number > 0 | 1 | No | For create/update |
| todo | Task content | text | Write diary | No* | Required for create when not using from_task_id/from_task_gid |
| notes | Notes | text | Notes | No | Default is empty |
| category | List ID | number >= 0 | 0 | No | Alias: category_id |
| category_id | List ID | number >= 0 | 0 | No | Alias of category |
| frequency | Repeat frequency | integer | 0 | No | Same as add_task |
| weekdays | Weekdays | `1,3,5` | 1,3,5 | No | v1.106.0+; same as add_task; create rejects `none` |
| importance | Importance level | [1, 4] | 1 | No | - |
| difficulty | Difficulty level | [1, 4] | 1 | No | - |
| coin | Coin reward | number | 10 | No | - |
| coin_var | Coin reward variance | number | 1 | No | - |
| exp | Experience reward | number | 100 | No | - |
| skills | Skill IDs | array params | 1 | No | Supports arrays (e.g., &skills=1&skills=2) |
| skill_ids | Skill IDs | JSON array or comma list | [1,2] | No | Alternative to skills |
| deadline | Due time | timestamp (milliseconds) | 1640995200000 | No | - |
| start_time | Start time | timestamp (milliseconds) | 1640995200000 | No | - |
| remind_time | Reminder time | timestamp (milliseconds) | 1640995200000 | No | - |
| words | Completion reward text | text | Great job! | No | - |
| task_type | Task type | [0, 4] | 0 | No | 0 - Normal<br/>1 - Count<br/>2 - Negative<br/>3 - API<br/>4 - Timed |
| target_times | Target times | number > 0 | 10 | No | Only valid when task_type is 1 (count task) |
| is_affect_shop_reward | Affect shop reward | true / false | false | No | Only valid when task_type is 1 (count task) |
| enable_proportional_settlement | Enable proportional settlement | true / false | false | No | v1.104.0+; only valid when task_type is 1 (count task). Tasks created from the template keep this count-task settlement setting |
| expected_focus_minutes | Expected focus minutes | number > 0 | 25 | No | Only valid when task_type is 4 (timed task) |
| repeat_end_mode | Repeat end mode | 0 or 1 | 0 | No | Only valid for repeating tasks (frequency is not 0 / -1)<br/>0 - End by count<br/>1 - End by date |
| repeat_target_times | Repeat end count | number > 0 | 3 | No | Used when repeat_end_mode=0 (or inferred by presence of this field) |
| repeat_end_date | Repeat end date | timestamp (milliseconds) | 1640995200000 | No | Used when repeat_end_mode=1 (or inferred by presence of this field) |
| repeat_end_behavior | Repeat end behavior | 0 or 1 | 0 | No | 0 - Terminate<br/>1 - Freeze |

**Return:**

| Field | Meaning | Type | Notes |
| ----- | ------- | ---- | ----- |
| templates | templates list (JSON string) | text | Only for method=list |
| count | templates count | number | Only for method=list |
| template | template detail (JSON string) | text | Only for method=get |
| id | template id | number | For get/create/update/delete |
| name | template name | text | For get/create/update |
| success | whether success | true / false | For create/update/delete |
| todo | Task content | text | `method=preview` |
| notes | Notes | text | `method=preview` |
| time_zone | Phone time zone | text | `method=preview` |
| subtask_count | Subtask count | number | `method=preview` |
| coin | Base coin reward | Long | `method=preview` |
| coin_var | Additional coin variation | Long | `method=preview` |
| start_time | Start time | number (ms) | `method=preview` |
| deadline | Due time | number (ms) | `method=preview` |
| remind_time | Reminder time | number (ms) | `method=preview` |
| task_id | Task ID | number | `method=apply` |
| task_gid | Task group ID | number | `method=apply` |

<br/>

### History Task Operation

?> Requires v1.98.0+

**Method name:** history_operation

**Description:** Operate on completed/abandoned/expired tasks

**Examples:**

- Delete history task: [lifeup://api/history_operation?id=1&operation=delete](lifeup://api/history_operation?id=1&operation=delete)
- Mark task as given up: [lifeup://api/history_operation?id=1&operation=set_to_give_up](lifeup://api/history_operation?id=1&operation=set_to_give_up)
- Restart task: [lifeup://api/history_operation?id=1&operation=restart](lifeup://api/history_operation?id=1&operation=restart)
- Undo completion: [lifeup://api/history_operation?id=1&operation=undo_complete](lifeup://api/history_operation?id=1&operation=undo_complete)

!> This API is only applicable to non-uncompleted tasks (completed, given up, or expired)

| Parameter      | Meaning           | Values               | Example    | Required | Notes                           |
| ------------- | ----------------- | -------------------- | ---------- | -------- | ------------------------------- |
| id            | Task ID           | number greater than 0 | 1         | Yes      | ID of the history task          |
| operation     | Operation type    | One of:<br/>delete<br/>complete<br/>undo_complete<br/>set_to_give_up<br/>set_to_overdue<br/>edit_completed_time<br/>restart | delete | Yes | delete - Delete task<br/>complete - Mark as completed<br/>undo_complete - Undo completion<br/>set_to_give_up - Mark as given up<br/>set_to_overdue - Mark as expired<br/>edit_completed_time - Modify completion time<br/>restart - Restart task |
| completed_time | Completion time   | timestamp (milliseconds) | 1640995200000 | No* | Required only when operation is edit_completed_time |

**Response:**

| Field    | Type    | Description    | Example | Notes                    |
| -------- | ------- | -------------- | ------- | ------------------------ |
| task_id  | Number  | Task ID        | 1000    | ID of the operated task  |

#### Notes on `undo_complete`

> [!NOTE]
> Cross-day undo for recurring tasks requires **v1.107.3+**.

When `operation` is `undo_complete`:

- If undo is not allowed, the call fails with `error_code=undo_not_allowed` and the task is left unchanged.
- On success, the response still contains `task_id`; the specified history task becomes uncompleted again.

**Non-repeating tasks:** Rules are unchanged from earlier versions.

**Ordinary local repeating tasks** (on a fixed repeat schedule—every N days (including daily or weekly), monthly, or yearly—with a finite deadline for each period; not Ebbinghaus, not team tasks, not unlimited repeat, and not no-deadline):

**Shared conditions** (same completion day and cross-day):

- The target must be the **latest completed period** in its repeat group.
- There is **at most one** active successor, and it must be the **direct** successor of the period you are undoing.

- **Same calendar day as completion:** Undo is allowed when the shared conditions above are met (other same-day behavior is unchanged from earlier versions).
- **Cross-day** (from v1.107.3): Undo is also allowed when the shared conditions above are met and the **deadline of that completed period** has not passed yet. Here “deadline” means the period’s scheduled due time, **not** the actual completion time recorded when you finished the task.
- Cross-day undo additionally requires:
  - No other **ended** subsequent periods exist in the group (given up, overdue, or hidden records count).
  - That direct successor is still pristine: not edited, frozen, or completed.
  - The successor has no count progress, proportional settlement, completed subtasks, or focus (Pomodoro) records tied to it.
- **No new cross-day support** for: no-deadline tasks, unlimited repeat, Ebbinghaus mode, or team tasks. Other existing rules still apply.

When undo succeeds for a repeating task, the completed period is restored to uncompleted, and the original start/deadline settings of that period are kept unchanged. For **cross-day** undo specifically, any unmodified direct successor generated for the next period is also removed.

<br/>

### Shop Settings

**Method name:** shop_settings

**Instructions:** Adjust various store settings

**Example:**

- Set ATM interest rate to 0.01%: [lifeup://api/shop_settings?key=atm_interest&value=0.01](lifeup://api/shop_settings?key=atm_interest&value=0.01)
- Increase interest rate by 0.01% per click: [lifeup://api/shop_settings?key=atm_interest&value=0.01&set_type=relative](lifeup://api/shop_settings?key=atm_interest&value=0.01&set_type=relative)

| Parameter | Meaning              | Type | Example | Required | Notes |
| --------- | -------------------- | ---- | ------- | -------- | ----- |
| key       | type                 | Currently only following values  supported: <br/>atm_interest<br/>credit_interest<br/>line_of_credit<br/>discount_rate_for_returning<br/>atm_balance | atm_interest | yes | atm_interest - ATM daily rate<br/>credit_interest - loan daily rate<br/>line_of_credit - loanable amount<br/>discount_rate_for_returning - return discount Scale<br/>atm_balance - Set ATM balance |
| value     | numeric value        | decimal number or integer | 0.01 | yes | different keys correspond to different value ranges<br/>For example, ATM balances do not support decimal points |
| set_type  | How to set the value | One of the following values:<br/>absolute<br/>relative | absolute | no |absolute - absolute value, that is, directly set the target to value<br/>relative - relative values, adding or subtracting from the original value|
| silent    | Whether to execute silently (without displaying UI) | Boolean | false | No | Supported from v1.93.0-beta01 (502) and later<br/>Default is false, which means it will display UI prompts |

<br/>

### Jump

**Method name:** goto

**Description:** Jump to a page in `LifeUp`

**Example:** [lifeup://api/goto?page=lab](lifeup://api/goto?page=lab)

**Explanation:** Jump to the Labs page

| Parameter | Meaning | Value | Example | Required | Notes |
| --------- | ------- | ----- | ------- | -------- | ----- |
| page | page | One of the following values:<br/>main<br/>setting<br/>about<br/>pomodoro<br/>feelings<br/>achievement<br/>history<br/>add_task<br/>add_achievement<br/>add_achievement_cate<br/>exp<br/>coin<br/>backup<br/>add_item<br/>lab<br/>custom_attributes<br/>pomodoro_record<br/>synthesis<br/>pic_manage<br/>purchase_dialog<br/>task_detail<br/>dlc<br/>new_default<br/>use_item_dialog<br/>achievement_list<br/>user_achievement | lab | yes | `purchase_dialog` refers to the purchase popup<br/> `use_item_dialog` refers to the use item popup<br/>Other entries refer to specific major pages |

#### 1. Jump to the item purchase/use pop-up window

When the `page` parameter is set to `purchase_dialog` or `use_item_dialog`, you can specify the item ID:

For example: `lifeup://api/goto?page=purchase_dialog&id=1`

| Parameter | Meaning | Value            | Example | Required | Notes   |
| --------- | ------- | ---------------- | ------- | -------- | ------- |
| id        | Item ID | Positive integer | 1       | Yes      | Item ID |

<br/>

#### 2. Jump to the subpage of the home page

When the `page` parameter is `main`, you can additionally specify the subpage to jump to:

For example, jump to the store page: `lifeup://api/goto?page=main&sub_page=shop`

| Parameter   | Meaning       | Value | Example | Required | Notes  |
| ----------- | ------------- | ----- | ------- | -------- | ------ |
| sub_page    | sub page name | One of:<br/>todo<br/>shop<br/>inventory<br/>achievement<br/>status<br/>me<br/>statistic<br/>pomodoro<br/>feelings<br/>world | shop    | no       |      |
| category_id | list id       | number | 0      | no       | If `sub_page` is a list page, you can specify the list id to jump to. <br/>Such as shop item list, inventory list, task list. |

<br/>

#### 3. Jump to task details

When the `page` parameter is `task_detail`, you can additionally specify the task id to jump to:

For example, jump to the details page of the specified task id 53: `lifeup://api/goto?page=task_detail&task_id=53`

| Parameter | Meaning       | Value         | Example      | Required | Notes |
| --------- | ------------- | ------------- | ------------ | -------- | ----- |
| task_id   | task id       | task id       | 53           | No*      | task id; if it is a repeating task, the id will be updated every time it is repeated. |
| task_gid  | task group id | task group id | 3            | No*      | task group id |
| task_name | task name     | string        | get up early | No*      | task name, fuzzy match one. |

**Notice:**

1. Only one of the three parameters needs to be provided.
    - If multiple are provided at the same time, there will be an internal priority order. But this is undefined behavior, APP will not guarantee the order.

<br/>

#### 4. Jump to new achievement page

When the `page` parameter is `add_achievement`, you **must** additionally specify the category id:

For example, jump to new achievement page with category id 1: `lifeup://api/goto?page=add_achievement&category_id=1`

| Parameter    | Meaning         | Value         | Example | Required | Notes  |
| ------------ | --------------- | ------------- | ------- | -------- | ------ |
| category_id  | Achievement category id | Achievement category id | 1       | Yes      |        |

#### 5. Jump to specific achievement category page

When the `page` parameter is `user_achievement`, you **must** additionally specify the category id:

For example, jump to achievement category page with id 1: `lifeup://api/goto?page=user_achievement&category_id=1`

| Parameter    | Meaning         | Value         | Example | Required | Notes  |
| ------------ | --------------- | ------------- | ------- | -------- | ------ |
| category_id  | Achievement category id | Achievement category id | 1       | Yes      |        |

#### 6. Jump to specific synthesis category page

When the `page` parameter is `synthesis`, you can optionally specify the category id:

For example, jump to synthesis category page with id 1: `lifeup://api/goto?page=synthesis&category_id=1`

| Parameter    | Meaning         | Value         | Example | Required | Notes  |
| ------------ | --------------- | ------------- | ------- | -------- | ------ |
| category_id  | Synthesis category id | Synthesis category id | 1       | No       |        |

You can also open synthesis page with a filter (v1.102.0+):

For example, filter by product item id 1: `lifeup://api/goto?page=synthesis&filter_type=product&filter_item_id=1&filter_item_name=Gem`

| Parameter        | Meaning           | Value | Example | Required | Notes |
| --------------- | ----------------- | ----- | ------- | -------- | ----- |
| filter_type     | Filter type       | product / ingredient / related | product | No* | Requires filter_item_id |
| filter_item_id  | Filter item id    | number > 0 | 1 | No* | Requires filter_type |
| filter_item_name| Filter item name  | text | Gem | No | Optional, used for display |

### Shop

#### Adding Items

?> Some fields like `effects` requires v1.98.0+

**Method name:** add_item

**Description:** Create a shop item with customizable properties including purchase limits and use effects.

**Example:** [lifeup://api/add_item?name=Take a 10-minute break&desc=Go and take a short break!&price=10&action_text=rest&icon=☕](lifeup://api/add_item?name=Take a 10-minute break&desc=Go and take a short break!&price=10&action_text=rest&icon=☕)

`/info` → `capabilities` → `item.upload_media`

Pass a Cloud LifeUp upload URI with read access. Images must decode and sounds must have an audio track. For existing sounds use a filename without a path.

- `icon` / `set_icon` → `content://net.lifeupapp.lifeup.http.fileprovider/temp_files/icon.png` (jpg, jpeg, png, webp, gif)
- `effects` → `[{"type":16,"info":{"uri":"content://net.lifeupapp.lifeup.http.fileprovider/temp_files/bell.mp3"}}]` (mp3, ogg, m4a, flac, wav, aac)
- `effects` → `[{"type":16,"info":{"file_name":"bell.mp3"}}]`

`purchase_limit` → `[{"limitType":0,"limitNumber":5}]`. One invalid rule rejects the entire change. Specify the type for every rule and the quantity for count limits. → `invalid_parameter`

| Parameter        | Meaning                | Values               | Example       | Required | Notes                           |
| --------------- | --------------------- | -------------------- | ------------- | -------- | ------------------------------- |
| name            | Item name             | any text             | 10 minute break | Yes    |                                 |
| desc            | Description           | any text             | Take a break  | No       |                                 |
| icon | Icon | emoji, http(s) URL, or built-in sample name / `content://…` | ☕ | No | Stored as `emoji_*.webp`, `lifeup_sample_*`, or URL. Name emoji does not set the icon. |
| price           | Price                 | [0, 999999]         | 10            | No       | Default is 0                    |
| stock_number    | Stock quantity        | [-1, 99999]         | -1            | No       | -1 means unlimited              |
| action_text     | Action button text    | any text             | rest          | No       |                                 |
| disable_purchase| Disable purchase      | true or false        | false         | No       | Default is false                |
| disable_use     | Disable use           | true or false        | false         | No       | Default is false                |
| category        | Category ID           | number greater than or equal to 0 | 0 | No    | 0 for default category          |
| order           | Display order         | integer              | 1             | No       | Position in category            |
| purchase_limit  | Restriction rules     | JSON text            | See [Purchase Limit Structure](#3-purchase-limit-structure) | No | Configurable purchase/use restrictions |
| limit_scope     | Restriction scope     | purchase / use / both | purchase | No | Only effective when `purchase_limit` is not empty; defaults to `purchase` |
| effects         | Use effects           | JSON text            | See [Item Effects Structure](#4-item-effects-structure) | No | Item usage effects |
| own_number      | Initial owned quantity | integer             | 0             | No       | Set initial inventory quantity  |
| title_color_string| Title color | color string | #66CCFF | No | Escape `#` as `%23` |
| unlist          | Hide from shop        | true or false        | false         | No       | Default is false                |

**Return Data:**

| Field    | Type    | Description    | Example | Notes                    |
| -------- | ------- | -------------- | ------- | ------------------------ |
| item_id  | Number  | Item ID        | 1000    | ID of the created item   |

> [!NOTE]
> On a single `item` request, if both `disable_use` and `effects` are sent, **`disable_use=true` wins** and forces the item unusable. On `add_item`, avoid expressing disable twice.

<br/>

#### Edit Item

?> Requires v1.98.0+

**Method name:** item

**Description:** Modify existing items, including price, stock, effects, and other properties

**Examples:**

- Adjust price: [lifeup://api/item?id=1&set_price=1&set_price_type=relative](lifeup://api/item?id=1&set_price=1&set_price_type=relative)
- Modify effects: [lifeup://api/item?effects=%5B%7B%22type%22%3A2%2C%22info%22%3A%7B%22min%22%3A100%2C%22max%22%3A200%7D%7D%5D&id=1](lifeup://api/item?effects=%5B%7B%22type%22%3A2%2C%22info%22%3A%7B%22min%22%3A100%2C%22max%22%3A200%7D%7D%5D&id=1)
  - The decoded content of effects parameter is: `[{"type":2,"info":{"min":100,"max":200}}]`

`/info` → `capabilities` → `item.upload_media`

Pass a Cloud LifeUp upload URI with read access. Images must decode and sounds must have an audio track. For existing sounds use a filename without a path.

- `icon` / `set_icon` → `content://net.lifeupapp.lifeup.http.fileprovider/temp_files/icon.png` (jpg, jpeg, png, webp, gif)
- `effects` → `[{"type":16,"info":{"uri":"content://net.lifeupapp.lifeup.http.fileprovider/temp_files/bell.mp3"}}]` (mp3, ogg, m4a, flac, wav, aac)
- `effects` → `[{"type":16,"info":{"file_name":"bell.mp3"}}]`

`purchase_limit` → `[{"limitType":0,"limitNumber":5}]`. One invalid rule rejects the entire change. Specify the type for every rule and the quantity for count limits. → `invalid_parameter`

`/info` → `capabilities` → `item.clear_desc` → `lifeup://api/item?id=1&clear_desc=true`

`/info` → `capabilities` → `item.inventory` / `item.relist`

- `/items?inventory=true` → `ownNumber > 0`. List owned items, including unlisted ones.
- `lifeup://api/item?id=1&relist=true` → `/items?id=1` → `unlist=0`

| Parameter         | Meaning             | Values               | Example   | Required | Notes                           |
| ---------------- | ------------------- | -------------------- | --------- | -------- | ------------------------------- |
| id               | Item ID             | number greater than 0| 1         | No*      | Either id or name required      |
| name             | Item name           | any text             | Treasure  | No*      | For fuzzy search, not renaming  |
| set_name         | Set name            | any text             | Treasure  | No       | Cannot be empty                 |
| set_desc         | Set description     | any text             | Get gift  | No       |                                |
| clear_desc | Clear description | true / false | true | No | Omitted or blank text keeps the description. Do not send nonempty text when clearing it. (`set_desc`) |
| set_icon | Set icon | emoji, http(s) URL, or built-in sample name / `content://…` | ☕ | No | Same as `icon`. Unsupported values return `unsupported_parameter`. |
| set_price        | Adjust price        | integer              | 1         | No       |                                |
| set_price_type   | Price adjust method | absolute or relative | relative  | No       | absolute-set directly<br/>relative-add/subtract |
| own_number       | Adjust owned quantity| integer             | 1         | No       | Supports negative with relative |
| own_number_type  | Own number adjustment| absolute or relative| relative  | No       | absolute-set directly<br/>relative-add/subtract |
| stock_number     | Adjust stock        | [-1, 99999]         | 1         | No       | -1 means unlimited stock        |
| stock_number_type| Stock adjust method | absolute or relative | relative  | No       | absolute-set directly<br/>relative-add/subtract |
| disable_purchase | Disable purchase    | true or false        | false     | No       | Defaults to false              |
| disable_use      | Disable use         | true or false        | false     | No       | Defaults to false              |
| action_text      | Use button text     | any text             | Use       | No       |                                |
| title_color_string| Title color        | color string         | #66CCFF   | No       | # must be escaped as %23<br/>Empty value restores default |
| effects          | Use effects         | JSON text            | See [Item Effects Structure](#4-item-effects-structure) | No | **Omit** to keep; `[]` clears; non-empty replaces the full list. Invalid/unknown entries return `invalid_parameter` (no partial replace) |
| purchase_limit | Restriction rules | JSON text | See [Purchase Limit Structure](#3-purchase-limit-structure) | No | `null` / `[]` → `[]` |
| limit_scope      | Restriction scope   | purchase / use / both | purchase | No | Only updates when this field is provided; cleared automatically when `purchase_limit` becomes empty |
| category_id      | Category ID         | number >= 0          | 1         | No       | 0 for default category         |
| order            | Display order       | integer              | 1         | No       | Position in category           |
| unlist           | Remove from shop    | true or false        | false     | No       | Defaults to false              |
| relist | Relist | true / false | true | No | Only for an unlisted item you still own. Send the ID alone with this flag. |

!> Either id or name parameter must be provided to locate the item to modify

<br/>

#### Adjust the Loot Box effect

**Method name:** loot_box

**Description:** Modify the loot box effect of the specified box item, support adjustment of probability, number of rewards and increase content. (Delete is not supported for now)

**Example:** <a href="lifeup://api/loot_box?name=Coin loot box&sub_name=A big bag of coins&set_type=relative&probability=1&fixed=false">lifeup://api/loot_box?name=Coin loot box&sub_name=A big bag of coins&set_type=relative&probability=1&fixed=false</a>

**Explanation:** Increase the proportion of the [large] bag of gold coins in the gold coin box by 1 point.

| Parameter   | Meaning                               | Type                                                    | Example        | Required | Notes                                                        |
| ----------- | ------------------------------------- | ------------------------------------------------------- | -------------- | -------- | ------------------------------------------------------------ |
| id          | item id                               | a number greater than 0                                 | 1              | no*      | Please refer to the above "Basic Knowledge - LifeUp Data ID" for how to obtain |
| name        | item name                             | any text                                                | Treasure chest | no*      | When used for unknown id, fuzzy search product, not name modification |
| sub_id      | content item id                       | a number greater than 0                                 | 1              | no*      | id of chest contents                                         |
| sub_name    | content item name                     | any text                                                | Get a gift     | no*      | For fuzzy search items when the id of the contents of the box is unknown |
| set_type    | adjustment method (absolute/relative) | one of the following values: <br/>absolute<br/>relative | relative       | no       | absolute - absolute value, that is, directly set the target to value<br/>relative - relative values, adding or subtracting from the original value |
| amount      | number of content item                | number                                                  | 1              | no       | number of rewards for a single item                          |
| probability | probability of the content item       | number                                                  | 1              | no       | -                                                            |
| fixed       | whether it is a fixed reward          | boolean                                                 | true/false     | no       | -                                                            |

**Notice:**

1. In order to search for a product, either id or name must be provided.
1. In order to search for content, either sub_id or sub_name must be provided.
1. `name` and `sub_name` try exact matching first, then fall back to fuzzy matching.
1. The legacy `loot_box` API keeps its compatibility behavior: if the same content item appears multiple times with different amounts, it edits the first matched entry and does not use `sub_amount` for disambiguation. Use `loot_box/v2` when you need amount-specific editing, deletion, or merge behavior.

<br/>

#### Adjust the Loot Box effect (v2)

?> This API was introduced in version v1.104.2.

**Method name:** loot_box/v2

**Description:** An improved version of the loot_box API. Modify the loot box effect of the specified box item, support adjustment of probability, number of rewards, adding content, and **deleting content**.

**Improvements over v1:**
- **`sub_amount` for precise matching**: When the box contains multiple entries of the same item with different amounts (e.g. A x1 50%, A x2 30%), use `sub_amount` to target a specific entry. Default value is `1`. If no matching entry is found, LifeUp looks up the item by `sub_id` / `sub_name` and adds a new entry; if the request is an `amount=0` deletion, no new entry is added.
- **Independent `set_type`**: `amount_set_type` and `probability_set_type` can be controlled independently. The global `set_type` serves as fallback default.
- **Delete support**: Setting `amount=0` with `amount_set_type=absolute` (or computing to `<=0` with `relative`) deletes the matched entry.
- **Duplicate merge**: If changing `amount` would duplicate an existing entry with the same item and amount in the same box, LifeUp merges into the existing entry and continues applying the request's `probability` / `fixed` values.

**Example:** <a href="lifeup://api/loot_box/v2?name=Coin loot box&sub_name=A big bag of coins&sub_amount=2&probability_set_type=relative&probability=10">lifeup://api/loot_box/v2?name=Coin loot box&sub_name=A big bag of coins&sub_amount=2&probability_set_type=relative&probability=10</a>

**Explanation:** Increase the probability of the [large] bag of gold coins (x2) in the gold coin box by 10 points.

| Parameter              | Meaning                               | Type                                                    | Example        | Required | Notes                                                        |
| ---------------------- | ------------------------------------- | ------------------------------------------------------- | -------------- | -------- | ------------------------------------------------------------ |
| id                     | item id                               | a number greater than 0                                 | 1              | no*      | Please refer to the above "Basic Knowledge - LifeUp Data ID" for how to obtain |
| name                   | item name                             | any text                                                | Treasure chest | no*      | When used for unknown id, fuzzy search product, not name modification |
| sub_id                 | content item id                       | a number greater than 0                                 | 1              | no*      | id of chest contents. If both sub_id and sub_name are provided, sub_id takes precedence |
| sub_name               | content item name                     | any text                                                | Get a gift     | no*      | For fuzzy search items when the id of the contents of the box is unknown |
| sub_amount             | content item amount for matching      | number                                                  | 2              | no       | Used to precisely match an entry with this amount. Minimum `1`, default `1`. If no match is found and this is not a deletion request, a new entry is added. |
| set_type               | global adjustment method              | one of: `absolute` / `relative`                         | relative       | no       | Default for `amount_set_type` and `probability_set_type` if not specified |
| amount_set_type        | adjustment method for amount          | one of: `absolute` / `relative`                         | relative       | no       | Overrides `set_type` for the amount field                    |
| probability_set_type   | adjustment method for probability     | one of: `absolute` / `relative`                         | absolute       | no       | Overrides `set_type` for the probability field               |
| amount                 | number of content item                | number                                                  | 1              | no       | number of rewards for a single item. `0` (absolute) or computed `<=0` (relative) deletes the entry |
| probability            | probability of the content item       | number                                                  | 1              | no       | -                                                            |
| fixed                  | whether it is a fixed reward          | boolean                                                 | true/false     | no       | -                                                            |
| query                  | list box contents                     | true or false                                           | true           | no       | v1.105.1+. Returns item JSON only; sub_id / sub_name not required |

**Notice:**

1. In order to search for a product, either id or name must be provided.
1. In order to search for content, either sub_id or sub_name must be provided. Use `query=true` to list contents without sub_id / sub_name.
1. If both `sub_id` and `sub_name` are provided, `sub_id` takes precedence. `sub_name` is used only when no valid `sub_id` is provided.
1. `name` and `sub_name` try exact matching first, then fall back to fuzzy matching.
1. `sub_amount` defaults to `1`. When the box has multiple entries of the same item with different amounts, provide `sub_amount` to target a specific entry. If no match is found and this is not a deletion request, a new entry with `amount=sub_amount` is added.
1. To delete an entry, set `amount=0` with `amount_set_type=absolute`, or use `amount_set_type=relative` with a negative value that brings the total to `<=0`. Deletion only applies to matched entries; if no existing entry is matched, `amount=0` does not add a new entry.
1. If changing an entry's `amount` would duplicate an existing entry with the same item and amount in the same box, LifeUp merges into the existing entry and continues applying the request's `probability` / `fixed` values.
1. When deletion leaves the box empty, the entire loot box effect is soft-deleted (the item itself is preserved and you can re-add loot box entries later).

<br/>

#### Use items

?> This API was introduced in version v1.93.0-beta01 (502).

**Method name:** use_item

**Description:** Use a specified item.

`error_code=provider_only` — Using any guard parameter requires an authorized ContentProvider caller.

**Example:**

- Open a coin box: [lifeup://api/use_item?name=coin_box&use_times=1](lifeup://api/use_item?name=coin_box&use_times=1)

| Parameter | Meaning     | Type                    | Example  | Required | Notes                                                        |
| --------- | ----------- | ----------------------- | -------- | -------- | ------------------------------------------------------------ |
| id        | Item ID     | a number greater than 0 | 1        | No*      | For obtaining the item ID, please refer to the "Basic Knowledge - LifeUp Data ID" section |
| name      | Item name   | Any text                | coin_box | No*      | Used for unknown IDs; performs a fuzzy search for items      |
| use_times | Usage times | a number greater than 0 | 1        | No       | Default is 1 time<br/>For regular items or opening boxes, it corresponds to the quantity of the item<br/>For simple synthesis items, this value corresponds to the "synthesis quantity" rather than the number of consumed items |

Guarded `use_item` (preview) requires `item.profile_guard` and authorized ContentProvider access. Replace `id` or `name` with `guarded_item_id` and include `expected_profile_id` and `expected_item_created_at`. Send all three exactly once each. A mismatch returns `profile_mismatch` or `item_mismatch` before any item is consumed. Verify `api_result: true`, `result=0`, and that the returned `profile_id` and `item_created_at` match the expected values. Ordinary `use_item` calls are unchanged.

**Return:**

!> This API may fail for some reasons, and specific failure reasons may be provided in the return values.

| Parameter | Meaning            | Type     | Example          | Required | Notes                                                        |
| --------- | ------------------ | -------- | ---------------- | -------- | ------------------------------------------------------------ |
| result    | Result code        | a number | 0                | Yes      | 0 - Successful usage<br/>1 - Database exception<br/>2 - Insufficient experience points restriction<br/>3 - Item not found<br/>4 - Running countdown conflict<br/>5 - Insufficient inventory<br/>6 - Unusable item<br/>7 - Coin limit<br/>8 - Target stock limit<br/>9 - Attribute level restriction<br/>10 - Time restriction<br/>11 - Owned item quantity restriction<br/>12 - Task completion restriction<br/>13 - Achievement unlock restriction<br/>14 - Period quantity restriction<br/>15 - Task cycle completed restriction |
| desc      | Result description | Text     | RunningCountDown | Yes      |                                                              |

<br/>

### ATM

**⚠ Only available in v1.91+**

> The deposit and withdrawal operations here will be verified.
>
> If you need to adjust the ATM balance value directly, you can check the "Shop Settings" interface above.

#### Deposit

**Method name:** deposit

**Description:** The deposit will be checked for legality (whether the coin balance is sufficient).

**Example:**[lifeup://api/deposit?amount=500](lifeup://api/deposit?amount=500)

**Explanation:** Deposit 500 coins.

| Parameter | Meaning        | Type                    | Example | Required | Notes |
| --------- | -------------- | ----------------------- | ------- | -------- | ----- |
| amount    | deposit amount | a number greater than 0 | 100     | yes      | -     |

**Return:**

| Parameter | Meaning                              | Type              | Example | Required | Notes |
| --------- | ------------------------------------ | ----------------- | ------- | -------- | ----- |
| result    | Whether the operation was successful | `true` or `false` | true    | yes      | -     |

<br/>

#### Withdraw

**Method name:** withdraw

**Description:** Withdrawals will be checked for legality (whether the ATM balance is sufficient).

**Example:** [lifeup://api/withdraw?amount=500](lifeup://api/withdraw?amount=500)

**Explanation:** Withdraw 500 coins.

| Parameter | Meaning           | Type                    | Example | Required | Notes |
| --------- | ----------------- | ----------------------- | ------- | -------- | ----- |
| amount    | withdrawal amount | a number greater than 0 | 100     | yes      | -     |

**Return:**

| Parameter | Meaning                              | Type              | Example | Required | Notes |
| --------- | ------------------------------------ | ----------------- | ------- | -------- | ----- |
| result    | Whether the operation was successful | `true` or `false` | true    | yes      | -     |

<br/>

### Pomodoro Timer

**Method name:** pomodoro_timer

**Description:** Control the real Pomodoro countdown or count-up timer in LifeUp. This API starts
the same timer session as the app UI; it does not directly add Pomodoro records or tomatoes.

**Examples:**

- Start or resume the default work countdown:
  [lifeup://api/pomodoro_timer?action=start&mode=countdown](lifeup://api/pomodoro_timer?action=start&mode=countdown)
- Start the count-up timer and select task 101:
  [lifeup://api/pomodoro_timer?action=start&mode=count_up&task_id=101](lifeup://api/pomodoro_timer?action=start&mode=count_up&task_id=101)
- Pause the active countdown:
  [lifeup://api/pomodoro_timer?action=pause&mode=countdown](lifeup://api/pomodoro_timer?action=pause&mode=countdown)
- Abandon and reset the Pomodoro lifecycle:
  [lifeup://api/pomodoro_timer?action=abandon&mode=countdown](lifeup://api/pomodoro_timer?action=abandon&mode=countdown)
- Skip the current Pomodoro stage:
  [lifeup://api/pomodoro_timer?action=skip](lifeup://api/pomodoro_timer?action=skip)
- Settle a count-up timer without receiving tomato rewards:
  [lifeup://api/pomodoro_timer?action=complete&mode=count_up&receive_reward=false](lifeup://api/pomodoro_timer?action=complete&mode=count_up&receive_reward=false)
- Query both timer modes:
  [lifeup://api/pomodoro_timer?action=status](lifeup://api/pomodoro_timer?action=status)

**Parameters:**

| Parameter | Meaning | Type / values | Required | Notes |
| --------- | ------- | ------------- | -------- | ----- |
| action | Operation | `start`, `pause`, `abandon`, `skip`, `complete`, `select_task`, `status` | yes | - |
| mode | Timer mode | `countdown`, `count_up` | for `start`, `pause`, `abandon`, and `complete` | `skip` always targets the countdown. |
| stage | Countdown stage | `work`, `short_break`, `long_break` | no | Only valid with `mode=countdown`. If omitted, the active, paused, or staged-next canonical stage is used; a new lifecycle starts with `work`. |
| receive_reward | Whether to receive tomato rewards | `true` or `false` | for `complete` | Strict boolean. `complete` only supports `mode=count_up`. |
| task_id | Task ID | positive integer | no | Cannot be combined with `task_gid` or `task_name`. |
| task_gid | Task group ID | positive integer | no | Can be combined with `task_name` to narrow the match. |
| task_name | Task name | text | no | Exact match is preferred, with fuzzy matching as fallback. |
| clear_task | Clear the timer task | `true` or `false` | no | `true` cannot be combined with a task locator. |
| expected_session_id | Target session | Text | No | `action=status` → `countdown_session_id` / `count_up_session_id` |

First check that `capabilities` in `/info` includes `pomodoro.expected_session_id`. Read the target mode’s session ID with `action=status`. Use `idle` for no session. Omit the parameter to skip the check. A stale ID leaves the timer unchanged and returns the current state with `applied=false`. `skip` checks the countdown. `select_task` defaults to the current mode.

`lifeup://api/pomodoro_timer?action=pause&mode=count_up&expected_session_id=up-1659322800000`

`select_task` requires either a task locator or `clear_task=true`. `start` may include the same
task-selection parameters. Custom duration parameters are not supported: countdowns use the
current default duration or the selected task's Pomodoro duration.

`abandon&mode=countdown` is equivalent to the app's left action: it gives up the current stage,
resets the Pomodoro lifecycle, and returns to a stopped work stage. `skip` is equivalent to the
right action: it advances work to a short/long break, or a break to work, without automatically
starting the next stage. Each `skip` call is a real, non-idempotent action; callers must not retry
it automatically.

`complete&mode=count_up` settles the real count-up session. Sessions shorter than 30 seconds are
consumed without creating a record. With `receive_reward=false`, a record that meets the threshold
is still saved as abandoned but awards no tomatoes.

**Task switching rules:**

- A running work countdown rejects task changes.
- A running count-up timer allows task changes and updates its notification.
- A paused countdown allows task changes and preserves elapsed time while recalculating its total
  duration from the new task settings.

**Successful return values:**

| Parameter | Meaning | Type |
| --------- | ------- | ---- |
| api_result | Whether the API call succeeded | boolean |
| applied | Whether this call changed timer state | boolean |
| mode | Target or currently selected timer mode | `countdown` or `count_up` |
| state | State of `mode` | `running`, `paused`, or `stopped` |
| selected_task_id | Current timer task ID, or `0` | number |
| can_start_in_background | Whether Android currently allows a background timer start | boolean |
| countdown_state | Canonical countdown state | `running`, `paused`, or `stopped` |
| countdown_phase | Countdown lifecycle phase | `idle`, `running`, `paused`, `completing`, `completed`, or `cancelled` |
| countdown_stage | Canonical countdown stage | `work`, `short_break`, or `long_break` |
| countdown_session_id | Canonical countdown session ID | Text / `null`<br/>`countdown_state=stopped` + (`null` / HTTP `"null"`) → `expected_session_id=idle` |
| count_up_session_id | Count-up session ID | Text / `idle` |
| countdown_total_millis | Countdown total duration | milliseconds |
| countdown_remaining_millis | Countdown remaining duration | milliseconds |
| count_up_state | Canonical count-up state | `running`, `paused`, or `stopped` |
| count_up_elapsed_millis | Count-up elapsed duration | milliseconds |
| battery_optimization_ignored | Whether LifeUp is exempt from battery optimization | boolean |

Successful `complete` responses additionally contain `record_created`, `reward_tomatoes`, and
`settled_elapsed_millis`.

Repeated `start`, `pause`, or `abandon` calls that already match the requested state succeed with
`applied=false`. Mutating calls do not provide cross-process retry deduplication.

**Errors:**

Failures return `api_result=false`, `error_code`, and `error_message`. Timer-specific stable error
codes are:

- `invalid_parameter`
- `missing_required_parameter`
- `unsupported_action_for_mode`
- `task_not_found`
- `task_change_not_allowed`
- `timer_mode_locked`
- `timer_state_conflict`
- `background_start_not_allowed`
- `timer_start_failed`
- `timer_settlement_failed`

On Android 12 and later, a background ContentProvider call can start a timer only when LifeUp is
allowed to ignore battery optimization. Otherwise it returns `background_start_not_allowed`
before changing timer state. Opening the URL Scheme through its Activity brings LifeUp to the
foreground before starting. Android may block a third-party app from launching that Activity from
the background; when that happens, LifeUp receives no API call and cannot return an error.

<br/>

### Pomodoro Record

#### Add Pomodoro Record

**Method name:** add_pomodoro

**Description:** Add tomato timing record

`error_code=save_failed` — The new Pomodoro record could not be saved.

**Example:**

- Add a timing record with a duration of 25 minutes (1500000 ms) and point to a task whose name contains learning: [lifeup://api/add_pomodoro?task_name=learning&duration=1500000](lifeup://api/add_pomodoro?task_name=learning&duration=1500000)
- Add timing record for `2022-08-01 11:00:00` - `2022-08-01 12:00:00`: [lifeup://api/add_pomodoro?start_time=1659322800000&end_time=1659326400000](lifeup://api/add_pomodoro?start_time=1659322800000&end_time=1659326400000)

**Explanation:**

| Parameter        | Meaning                    | Type                    | Example       | Required | Notes |
| ---------------- | -------------------------- | ----------------------- | ------------- | -------- | ----- |
| start_time       | timing start time          | timestamp               | 1659322800000 | no*      | If you know nothing about Timestamp, google it! |
| duration         | focus duration             | number (in milliseconds) <br/>must be greater than 30000 | 1500000 | no* | |
| end_time         | timing end time            | timestamp               | 1659326400000 | no*      |       |
| reward_tomatoes  | whether to reward tomatoes | true or false           | true          | no       | default is false |
| task_id          | task id                    | a number greater than 0 | 1             | no       |       |
| task_gid         | task group id              | a number greater than 0 | 1             | no       | Incompatible with `client_record_id` |
| task_name        | name                       | any text                | learning      | no       | fuzzy search, only one of the tasks found<br/> Incompatible with `client_record_id` |
| ui               | Display rewarded tomatoes UI | true or false         | true          | no       | Introduced in v1.94.0, defaults to true |
| client_record_id | Client record ID | Text | desk-42 | No | `pomodoro.client_record_id` |

Without a client ID, `start_time` or `duration` alone implies an end time of now. `end_time` alone is invalid. `0 < start_time < end_time`, `30000 < duration ≤ end_time - start_time` (ms).

First check that `capabilities` in `/info` includes `pomodoro.client_record_id`. Use a nonblank ID and at least two of the three time fields, all positive integers in milliseconds. Only a valid `task_id` can identify a task. Retrying with the same start, end, duration, task and `reward_tomatoes` returns the original record with `duplicate=true` and no extra reward. Differences or a deleted record cause `record_conflict`. `reward_tomatoes=true` / `false`.

An exact retry with the same `client_record_id` returns the original record’s receipt even if its task was later deleted. A new record referencing a missing or deleted task returns `task_not_found`.

`lifeup://api/add_pomodoro?client_record_id=desk-42&start_time=1659322800000&duration=1500000&task_id=101&reward_tomatoes=true`

**Response** `{"record_id":123,"task_id":101,"tomatoes":1,"duplicate":false}`. An unlinked record has `task_id=0`. `tomatoes` is the record’s tomato count. `ui` controls only the notification.

<br/>

#### Edit Pomodoro Record

> Introduced in v1.94.0
> **Method name:** edit_pomodoro

**Description:** Only existing records can be edited. Missing records return `entity_not_found`. Omitted times and task links remain unchanged.

`error_code=save_failed` — The record could not be updated or deleted, or its task link could not be saved.

**Example:**

- Edit a record with a specified ID, set duration to 45 minutes (2700000 ms), and reward tomatoes: [lifeup://api/edit_pomodoro?edit_item_id=123&duration=2700000&reward_tomatoes=true](lifeup://api/edit_pomodoro?edit_item_id=123&duration=2700000&reward_tomatoes=true)
- Edit a record by start and end time: [lifeup://api/edit_pomodoro?start_time=1659322800000&end_time=1659326400000&edit_item_id=456](lifeup://api/edit_pomodoro?start_time=1659322800000&end_time=1659326400000&edit_item_id=456)

**Parameters:**

| Parameter       | Meaning                    | Type                  | Example       | Required | Notes                                            |
| --------------- | -------------------------- | --------------------- | ------------- | -------- | ------------------------------------------------ |
| task_id         | Task ID                    | Number greater than 0 | 101           | No       | Unique identifier for the task                   |
| task_gid | Task group ID | Number greater than 0 | 5 | No |  |
| task_name | Task name | Any text | Study | No |  |
| start_time | Timing start time | Timestamp | 1659322800000 | No | `0 < start_time < end_time` (ms) |
| end_time | Timing end time | Timestamp | 1659326400000 | No |  |
| duration | Focus duration | Number (milliseconds) | 2700000 | No | `30000 < duration ≤ end_time - start_time` (ms) |
| reward_tomatoes | Whether to reward tomatoes | true or false         | true          | No       | Default is false                                 |
| edit_item_id    | ID of the item to edit     | Number greater than 0 | 123           | Yes      | Specifies the record ID to edit                  |
| ui              | Display reward tomatoes UI | true or false         | true          | No       |                                                  |
| delete          | Delete the record          | true or false         | true          | No       | v1.105.1+. Soft-deletes the pomodoro record (`isDel`), same as the app |
| link_only | Edit task link only | boolean | true | No | Default `false` |
| clear_task | Unlink task | boolean | true | No | Default `false` |

First check that `capabilities` in `/info` includes `pomodoro.link_only`. With `link_only=true`, pass `task_id` to switch tasks or omit it to keep the link. Use `clear_task=true` alone to unlink, without `task_id`. Both operations preserve duration and rewards. Omit all of the following. `duration`, `start_time`, `end_time`, `reward_tomatoes`, `task_gid`, `task_name`, `delete=true`.

`reward_tomatoes=true` deducts the previous reward, including half tomatoes, then recalculates the reward in whole tomatoes. `link_only=true` leaves rewards unchanged.

`lifeup://api/edit_pomodoro?edit_item_id=123&link_only=true&task_id=101`

`lifeup://api/edit_pomodoro?edit_item_id=123&clear_task=true`

**Response** An unlinked record has `task_id=0`. `tomatoes` is the record’s tomato count. `ui` controls only the notification.

- `edit_pomodoro` → `record_id`, `task_id`, `tomatoes`
- `link_only=true` / `clear_task=true` → `record_id`, `task_id`
- `delete=true` → `id`

<br/>

### Unlock Achievement Conditions

**Method name:** unlock_condition

**Description:** Unlock achievement condition: requires an external API call to unlock

**Example:**

- Call the unlock condition with unlock id 2: [lifeup://api/unlock_condition?id=2](lifeup://api/unlock_condition?id=2)

| Parameter | Meaning      | Type                  | Example | Required | Notes |
| --------- | ------------ | --------------------- | ------- | -------- |------ |
| id        | condition id | number greater than 0 | 2       | yes      |       |

<br/>

### Complete / Claim Achievement

?> This API was introduced in v1.105.1.

**Method name:** complete_achievement

**Description:** Complete a manual achievement and claim its reward, or claim the reward of an already unlocked automatic achievement. Same behavior as tapping the complete checkbox / claim-reward button in the app.

**Example:**

- Complete or claim the achievement with id 1: [lifeup://api/complete_achievement?id=1](lifeup://api/complete_achievement?id=1)

`/info` → `capabilities` → `achievement.claim_only` → `lifeup://api/complete_achievement?id=1&claim_only=true`

To claim without unlocking, use `claim_only=true` only if the phone explicitly advertises this capability. Otherwise skip the call. Older versions may unlock the achievement.

> [!WARNING]
> `error_code=claim_unconfirmed` — The claim could not be saved. Rewards may already have been issued. Check them first and do not retry automatically.

| Parameter | Meaning        | Type                  | Example | Required | Notes |
| --------- | -------------- | --------------------- | ------- | -------- | ----- |
| id        | achievement id | number greater than 0 | 1       | yes      |       |
| claim_only | Claim only | true / false | true | No | Never unlocks. Returns zero when locked or nothing is pending. Omit for the default behavior below. |

**Return value:**

| Field  | Type   | Description | Example | Notes |
| ------ | ------ | ----------- | ------- | ----- |
| id     | number | achievement ID | 1 | |
| status | number | status after the call | 2 | `0` locked · `1` unlocked, reward unclaimed · `2` unlocked, reward claimed |
| claimedCount | number | Rewards actually claimed | 0 | ≥ 0 |

**Notes:**

1. Manual achievements (no unlock conditions): if still locked, this completes the achievement and grants rewards.
2. Automatic achievements (with unlock conditions): only claims rewards when already unlocked and a reward is still pending. If conditions are not met, the call fails with `error_code=achievement_not_unlocked`.
3. Calling again after the reward is already claimed succeeds with `status=2` and does not grant rewards twice.
4. This is different from `achievement?unlocked=true`, which only writes unlock state and does not grant rewards.

<br/>

### Set the number of steps

**Method name:** step

**Description:** Set the number of steps on the specified date, for example, it can be used to enter the number of steps with a wristband + automation tool. And can be used to modify historical records.

**Example:**

- Adjust the number of steps for 2022-10-21 in GMT+8 time zone to 9999 steps: [lifeup://api/step?count=9999&time=1666282995643](lifeup://api/step?count=9999&time=1666282995643)

| Parameter | Meaning                         | Type                                | Example       | Required | Notes |
| --------- | ------------------------------- | ----------------------------------- | ------------- | -------- | ----- |
| count     | number of steps                 | a number greater than or equal to 0 | 9999          | yes      |       |
| time      | arbitrary timestamp of the date | timestamp (ms)                      | 1666282995643 | yes      |       |

<br/>

### Edit Experience

?> This API was introduced in version v1.93.0-beta01 (502).

**Method name:** edit_exp

**Description:** This API can batch set the current experience values for attributes. It can directly set a specific experience value or a particular level.

**Example:**

> This API affects data, and to prevent accidental usage, direct clickable links are not provided here.

- Reset the experience values for the attributes [Strength] and [Knowledge] to 0: lifeup://api/edit_exp?skills=1&skills=2&exp=0
- Directly adjust the experience value for [Charm] to level 50: lifeup://api/edit_exp?skills=3&level=50

| Parameter | Meaning              | Type                                      | Example | Required | Notes |
| --------- | -------------------- | ----------------------------------------- | ------- | -------- | ----- |
| skills    | Attribute (Skill) ID | Array of numbers greater than 0           | 1       | No       | Supports arrays (i.e., &skills=1&skills=2&skills=3)<br/>For obtaining the attribute ID, please refer to the "Basic Knowledge - LifeUp Data ID" section |
| exp       | Set experience value | Number greater than or equal to 0 (int32) | 9999    | No, but either exp or level must be provided |                                                               |
| level     | Set level            | Number greater than or equal to 0 (int32) | 50      | No, but either exp or level must be provided | Represents the starting experience value for a particular level<br/>and will be affected by custom level gradients. |

<br/>

### Add or edit Feelings

?> This API is available as of version v1.93.4 (536).

**Method name:** feeling

**Description:** It is used to create or update records of feelings.

**Example:**

- Create a new record of feeling: [lifeup://api/feeling?content=Happy&time=1633036800000](lifeup://api/feeling?content=Happy&time=1633036800000)
- Update an existing record of feeling and mark it as a favorite: [lifeup://api/feeling?id=1&is_favorite=true](lifeup://api/feeling?id=1&is_favorite=true)
- Delete a feeling: [lifeup://api/feeling?id=1&delete=true](lifeup://api/feeling?id=1&delete=true)

| Parameter            | Meaning           | Type                               | Example           | Required | Notes                                                                                                                                                                                                                                        |
| -------------------- | ----------------- | ---------------------------------- | ----------------- | -------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| id                   | Feeling Record ID | Number greater than 0              | 1                 | No       | If provided, the method tries to update a specific record. Required when deleting.                                                                                                                                                           |
| content              | Content           | Any text                           | Happy             | No       | Used for creating a new record or updating the content of an existing one                                                                                                                                                                    |
| time | Timestamp | Unix (ms) | 1633036800000 | No | The time of the record, defaults to current time |
| is_favorite          | Favorite Flag     | true or false                      | true              | No       | Marks the record as a favorite or not                                                                                                                                                                                                        |
| delete               | Delete            | true or false                      | true              | No       | v1.105.1+. Soft-deletes the feeling the same way as the app (attachments are removed).                                                                                                                                                       |
| relate_type          | Relation Type     | Number between 0 and 3             | 1                 | No       | Specifies the type of relation associated with the record:<br/>0: Task<br/>1: Custom Achievement<br/>2: No relation<br/>3: Item usage                                                                                                        |
| relate_id | Related ID | ≥ 0 | 2 | No | `relate_type=2` → `0` |
| usage_count | Usage count | ≥ 1 | 1 | No | Only valid when relate_type is 3 (Item usage), records the usage count of the item. |
| image_uris           | Image URIs        | List of URI strings                |                   | No       | Supports local file URIs (file://) or remote web images (http/https). Supports arrays (e.g., &image_uris=uri1&image_uris=uri2). |
| image_uris_update_mode | Update Mode       | append or REPLACE | REPLACE           | No       | Only valid when updating an existing record and providing image_uris.<br/>append: Appends to existing images.<br/>REPLACE: Replaces existing images (default).                                                               |
| expected_update_time | Last update | Unix (ms) | 1633036800000 | No | `/feelings` → `updateTime` |
| expected_revision | Content and relation revision | Text | r1 | No | `/feelings` → `revision` |
| expected_image_revision | Attachment list revision | Text | r2 | No | `/feelings` → `imageRevision` |
| remove_image_uris | Remove images | URI | content://… | No | `/feelings` → `attachments` |

First check that `capabilities` in `/info` includes `feeling.edit_fields`. Create, update and delete return `id`. Changing `relate_type` requires `relate_id`. Unlink with `relate_type=2&relate_id=0`. For item usage, use the shop item ID. `type` → `relate_type`, `relateId` → `relate_id`, `usageCount` → `usage_count`.

For updates or deletions, supply `id` and the values to check from `/feelings`. Timestamps may stay unchanged. Content and attachments have independent revisions. If any check fails, reread before retrying. `error_code=invalid_parameter`, `error_message` → `feeling_revision_conflict`.

First check that `capabilities` in `/info` includes `feeling.image_patch`. URL-encode each URI from `attachments` and repeat the parameter once per occurrence to remove. You can combine removal with `append` but not replacement.

Use lowercase `image_uris_update_mode=append` for compatibility with older versions. With `image_uris`, specifying `REPLACE` or omitting the mode replaces the images. Newer versions reject unknown modes. If a revision-checked deletion fails to save (`database_error`), the entry and images remain intact. Successful deletion preserves images used by other entries.

`image_uris=…&image_uris_update_mode=unknown` → `invalid_parameter`

`lifeup://api/feeling?id=1&relate_type=3&relate_id=42&usage_count=1&expected_revision=r1`

`lifeup://api/feeling?id=1&expected_image_revision=r2&remove_image_uris=content%3A%2F%2Fexample.org%2Fimages%2F7`

<br/>

### Tomato Count

?> Requires v1.98.0+

**Method name:** tomato

**Description:** Adjust the number of tomatoes (increase, decrease, or set to a specific amount)

**Examples:**

- Add 1 tomato: [lifeup://api/tomato?action=increase&number=1](lifeup://api/tomato?action=increase&number=1)
- Remove 2 tomatoes: [lifeup://api/tomato?action=decrease&number=2](lifeup://api/tomato?action=decrease&number=2)
- Set pomodoro count to 10: [lifeup://api/tomato?action=set&number=10](lifeup://api/tomato?action=set&number=10)

| Parameter | Meaning        | Values                                        | Example   | Required | Notes                                                         |
| --------- | -------------- | --------------------------------------------- | --------- | -------- | ------------------------------------------------------------- |
| action    | Operation type | One of:<br/>increase<br/>decrease<br/>set     | increase  | No       | increase - Add pomodoros (default)<br/>decrease - Remove pomodoros<br/>set - Set pomodoro count to specified value |
| number    | Amount         | Integer                                       | 1         | Yes      | Different meanings based on action:<br/>increase/decrease - Amount to add/remove<br/>set - Target amount to set |

**Response:**

| Field    | Type    | Description              | Example |
| -------- | ------- | ------------------------ | ------- |
| tomatoes | Integer | Current pomodoro count   | 10      |

<br/>

### Purchase Item

?> Requires v1.98.0+

**Method name:** purchase_item

**Description:** Purchase a specific item

**Examples:**

- Purchase item ID 1: [lifeup://api/purchase_item?id=1](lifeup://api/purchase_item?id=1)
- Purchase item named "Health Potion": [lifeup://api/purchase_item?name=Health%20Potion](lifeup://api/purchase_item?name=Health%20Potion)
- Purchase 5 copies of item ID 1: [lifeup://api/purchase_item?id=1&purchase_quantity=5](lifeup://api/purchase_item?id=1&purchase_quantity=5)

If the item has `purchase_limit` configured and `limit_scope` includes `purchase`, this API will also enforce those restrictions.

`/info` → `capabilities` → `item.purchase_preview`

`/items` → `maxPurchaseNumber`, `purchaseLimitType`. The estimate accounts for balance, credit, stock and purchase limits. A limit type appears only if it further reduces the maximum. Check the actual purchase result.

When the ownership cap determines the maximum, the preview returns `purchaseLimitType=30`. A purchase exceeding that cap returns `result=6`.

| Parameter         | Meaning          | Values                | Example       | Required | Notes                      |
| ----------------- | ---------------- | --------------------- | ------------- | -------- | -------------------------- |
| id                | Item ID          | number greater than 0 | 1             | No*      | One of id or name required |
| name              | Item name        | any text              | Health Potion | No*      | One of id or name required |
| purchase_quantity | Purchase quantity| number greater than 0 | 5             | No       | Defaults to 1              |

**Response:**

| Field  | Type    | Description        | Example         | Notes                       |
| ------ | ------- | ------------------ | --------------- | --------------------------- |
| itemId | Number  | Item ID            | 1               | Returned on successful buy  |
| result | Integer | Result code        | 0               | See result codes below      |
| desc   | Text    | Result description | PurchaseSuccess | See result codes below      |

**Result Codes:**

| Code | Description               | Notes                         |
| ---- | ------------------------- | ----------------------------- |
| 0    | PurchaseSuccess           | Purchase succeeded            |
| 1    | DatabaseError             | Database error                |
| 2    | NotEnoughCoin             | Not enough coins              |
| 3    | ItemNotFound              | Item not found                |
| 4    | PurchaseAndUseSuccess     | Purchase and use succeeded    |
| 5    | PurchaseSuccessAndUseFailure | Purchase succeeded but use failed |
| 6    | NotPurchaseable           | Purchase was blocked by item settings or restrictions |
| 7    | OutOfStock                | Shop stock is not enough      |

<br/>

### Synthesis

?> Requires v1.98.0+

**Method name:** synthesize

**Description:** Synthesize items using an existing formula

**Examples:**

- Synthesize once using formula ID 1: [lifeup://api/synthesize?id=1](lifeup://api/synthesize?id=1)
- Synthesize 5 times using formula ID 1: [lifeup://api/synthesize?id=1&times=5](lifeup://api/synthesize?id=1&times=5)

**Broadcast behavior:**

- This API is for **recipe synthesis**.
- When `Broadcast events` is enabled and the synthesis succeeds, LifeUp also sends the broadcast event `app.lifeup.synthesis.complete`.
- This event is **not** sent for simple synthesis inside `use_item`; that path still belongs to `app.lifeup.item.use`.

| Parameter | Meaning            | Values                | Example | Required | Notes                    |
| --------- | ----------------- | -------------------- | ------- | -------- | ------------------------ |
| id        | Formula ID        | number greater than 0 | 1       | Yes      | ID of synthesis formula  |
| times     | Number of times   | number greater than 0 | 5       | No       | Defaults to 1           |

**Response:**

| Field           | Type    | Description     | Example          | Notes                    |
| -------------- | ------- | --------------- | ---------------- | ------------------------ |
| formulaId      | Number  | Formula ID      | 1                |                          |
| result         | Integer | Result code     | 0                | See result codes below   |
| desc           | Text    | Result description | SynthesisSuccess | See result codes below |
| synthesisResults| Text   | Synthesis results | {...}           | Only returned on success |

**Result Codes:**

| Code | Description          | Notes                 |
| ---- | ------------------- | --------------------- |
| 0    | SynthesisSuccess    | Synthesis successful  |
| 1    | FormulaNotFound     | Formula not found     |
| 2    | InsufficientMaterials| Not enough materials |
| 3    | DatabaseError       | Database error        |
| 4    | UnknownError        | Other errors         |

<br/>

### Synthesis Formula Management

?> Requires v1.98.0+

**Method name:** synthesis_formula

**Description:** Create, modify, or delete synthesis formulas

**Examples:**

- Create a new formula: [lifeup://api/synthesis_formula?inputItems=%5B%7B%22item_id%22%3A%20296%2C%20%22amount%22%3A%2088%7D%5D&outputItems=%5B%7B%22item_id%22%3A%20295%2C%20%22amount%22%3A%201%7D%5D](lifeup://api/synthesis_formula?inputItems=%5B%7B%22item_id%22%3A%20296%2C%20%22amount%22%3A%2088%7D%5D&outputItems=%5B%7B%22item_id%22%3A%20295%2C%20%22amount%22%3A%201%7D%5D)
  - Here, the inputItems are `[{"item_id": 296, "amount": 88}]`
  - Here, the outputItems are `[{"item_id": 295, "amount": 1}]`
- Delete formula: [lifeup://api/synthesis_formula?id=1&delete=true](lifeup://api/synthesis_formula?id=1&delete=true)

`/info` → `capabilities` → `synthesis_formula.metadata`

Edit the list, ingredients, products and quantities as in the app. Optional API text does not affect crafting quantities. Supported versions keep omitted fields and clear text only on an explicit empty string. Older versions need both arrays and may clear existing text.

- `lifeup://api/synthesis_formula?id=1&category=2`
- `inputItems` / `input_items`, `outputItems` / `output_items` → `[{"itemId":1,"itemCount":2}]` = `[{"item_id":1,"amount":2}]`

| Parameter   | Meaning        | Values                | Example                        | Required | Notes                          |
| ----------- | -------------- | -------------------- | ------------------------------ | -------- | ------------------------------ |
| id          | Formula ID     | number greater than 0 | 1                             | No       | Required for modify or delete  |
| delete      | Delete flag    | true or false        | true                          | No       | Used only for deletion         |
| inputItems | Input items | Item array, see below | [{"item_id":1,"amount":2}] | No* | Required only on creation |
| outputItems | Output items | Item array, see below | [{"item_id":3,"amount":1}] | No* | Required only on creation |
| category    | Category ID    | number greater than 0 | 1                             | No       | Defaults to common category    |
| name | Formula name | any text | Tea | No | `name=` |
| desc | Formula description | any text | 🍵 | No | `desc=` |

!> inputItems and outputItems are JSON arrays where each item contains item_id and amount fields. All item IDs must exist and amounts must be greater than 0

**Response:**

| Field     | Type    | Description      | Example     | Notes                    |
| --------- | ------- | ---------------- | ----------- | ------------------------ |
| formulaId | Number  | Formula ID       | 1           | Returned on success      |
| result    | Integer | Result code      | 0           | See result codes below   |
| desc      | Text    | Result description | AddSuccess | See result codes below   |

**Result Codes:**

| Code | Description     | Notes             |
| ---- | -------------- | ----------------- |
| 0    | Success        | Operation success |
| 1    | Failed         | Operation failed  |

<br/>

### Subtask Management

?> Requires v1.98.0+

**Method name:** subtask

**Description:** Create or edit subtasks

**Examples:**

- Add a subtask to main task ID 1: [lifeup://api/subtask?main_id=1&todo=Complete%20homework](lifeup://api/subtask?main_id=1&todo=Complete%20homework)
- Edit subtask and set rewards: [lifeup://api/subtask?main_id=1&edit_id=2&coin=10&exp=5](lifeup://api/subtask?main_id=1&edit_id=2&coin=10&exp=5)

| Parameter     | Meaning            | Values                | Example    | Required | Notes                           |
| ------------ | ------------------ | -------------------- | ---------- | -------- | ------------------------------- |
| main_id      | Main task ID       | number greater than 0 | 1         | No*      | One of main_id, main_gid, or main_name required |
| main_gid     | Main task group ID | number greater than 0 | 1         | No*      | One of main_id, main_gid, or main_name required |
| main_name    | Main task name     | any text             | Study task | No*      | One of main_id, main_gid, or main_name required |
| edit_id      | Subtask ID to edit | number greater than 0 | 2         | No*      | One of edit_id, edit_gid, or edit_name required when editing; not needed for creation |
| edit_gid     | Subtask group ID   | number greater than 0 | 2         | No*      | One of edit_id, edit_gid, or edit_name required when editing; not needed for creation |
| edit_name    | Subtask name       | any text             | Do homework| No*      | One of edit_id, edit_gid, or edit_name required when editing; not needed for creation |
| todo         | Task content       | any text             | Do homework| No       | Required when creating new subtask |
| remind_time  | Reminder time      | timestamp (milliseconds)| 1640995200000 | No | Pass null to clear reminder    |
| order        | Order              | integer              | 1          | No       | Position in task list           |
| coin         | Coin reward        | [0, 999999]         | 10         | No       | Coins earned upon completion    |
| coin_var     | Coin variance      | integer              | 5          | No       | Random variance in coin reward  |
| exp          | Experience reward  | [0, 99999]          | 5          | No       | Experience points earned        |
| auto_use_item| Auto use item      | true or false        | true       | No       | Whether to use item automatically on completion |
| item_id      | Item ID            | number greater than 0 | 1         | No*      | One of item_id or item_name required |
| item_name    | Item name          | any text             | Health Potion| No*    | One of item_id or item_name required |
| item_amount  | Item amount        | number greater than 0 | 1         | No       | Only valid when setting item reward |
| items        | Items JSON         | JSON text            | [{"item_id":1,"amount":1}] | No | Set multiple item rewards at once |
| coin_set_type     | How to set coin value | One of:<br/>absolute<br/>relative | absolute | No | absolute - directly set coin to value<br/>relative - add/subtract from original coin value |
| exp_set_type      | How to set exp value | One of:<br/>absolute<br/>relative | absolute | No | absolute - directly set exp to value<br/>relative - add/subtract from original exp value |

**Response:**

| Field        | Type    | Description      | Example | Notes            |
| ------------ | ------- | ---------------- | ------- | ---------------- |
| main_task_id | Number  | Main task ID     | 1       |                  |
| subtask_id   | Number  | Subtask ID       | 2       |                  |
| subtask_gid  | Number  | Subtask group ID | 3       | May be empty     |

<br/>

### Category Management

?> Requires v1.98.0+

**Method name:** category

**Description:** Add or edit categories (task lists, achievement lists, shop lists, synthesis lists)

**Examples:**

- Create a task list: [lifeup://api/category?type=tasks&name=Study List](lifeup://api/category?type=tasks&name=Study List)
- Edit a shop list: [lifeup://api/category?type=shop&edit_id=1&name=Equipment Shop&order=1](lifeup://api/category?type=shop&edit_id=1&name=Equipment Shop&order=1)

| Parameter        | Meaning           | Values               | Example    | Required | Notes                           |
| --------------- | ----------------- | -------------------- | ---------- | -------- | ------------------------------- |
| type            | Category type     | One of:<br/>tasks<br/>achievements<br/>shop<br/>synthesis | tasks | Yes | tasks - Task lists<br/>achievements - Achievement lists<br/>shop - Shop lists<br/>synthesis - Synthesis lists |
| edit_id         | Category ID to edit| number greater than 0| 1         | No       | Required when editing           |
| name            | Category name     | any text             | Study List | No       | Required for new categories; optional when editing |
| order           | Sort order        | integer              | 1         | No       | Position in the list            |
| hidden          | Hide category     | true or false        | false     | No       | tasks=archive; shop=shop hide; synthesis=hide. Achievement lists and the synthesis ALL list reject with `unsupported_parameter`. `false` unhides |
| inventory_hidden| Hide in inventory | true or false        | false     | No       | Only supported for shop lists   |
| icon_uri        | Icon URI          | emoji, http(s) URL, content URI, or empty | 🏆 | No | Only supported for achievement lists. Emoji stored as `emoji_*.webp`. Empty clears. |
| desc            | Description       | any text             | This is a description | No | Only supported for achievement lists |
| color           | Tag color         | color string         | #66CCFF   | No       | Only supported for task lists; # must be escaped as %23 |

**Response:**

| Field | Type    | Description    | Example | Notes                    |
| ----- | ------- | -------------- | ------- | ------------------------ |
| id    | Number  | Category ID    | 1000    | ID of new or edited category |

<br/>

### Export Backup

?> Requires v1.98.0+

**Method name:** export_backup

**Description:** Content Provider only. Each export creates a separate ZIP and grants read access to the actual caller. `callingPackage` cannot redirect access. Copy the file promptly.

`error_code=backup_failed` — Backup creation failed. No `backup_file_uri` is returned.

| Parameter      | Meaning        | Values          | Example | Required | Notes                                         |
| ------------- | -------------- | --------------- | ------- | -------- | --------------------------------------------- |
| withMedia     | Include media files | true or false | true    | No       | Whether to include media files (images, sound effects, etc.) in backup<br/>Defaults to true |
| includeAccountSensitiveInfo | Include sensitive account information | boolean | false | No | Default `true` |
| includeEmojiImages | Include emoji images | boolean | true | No | Default `false`, `withMedia=true` |

First check that `capabilities` in `/info` includes `backup.options`. Sensitive account information is included by default. To exclude it, explicitly pass lowercase `false` and verify the effective options in the response. Older versions may ignore new parameters. Disabling media also excludes emoji images.

`lifeup://api/export_backup?withMedia=true&includeAccountSensitiveInfo=false&includeEmojiImages=true`

**Response:**

| Field          | Type   | Description          | Example                                       |
| -------------- | ------ | -------------------- | --------------------------------------------- |
| backup_file_uri | Text | Backup file URI | content://net.sarasarasa.lifeup.provider/cache/LifeUpExport-123.zip |
| withMedia | boolean | Include media files | true |
| includeAccountSensitiveInfo | boolean | Include sensitive account information | false |
| includeEmojiImages | boolean | Include emoji images | true |

<br/>

### Subtask Operation

?> Requires v1.98.0+

**Method name:** subtask_operation

**Description:** Complete, undo completion, or delete subtasks

**Examples:**

- Complete a subtask: [lifeup://api/subtask_operation?main_id=1&edit_id=2&operation=complete](lifeup://api/subtask_operation?main_id=1&edit_id=2&operation=complete)
- Delete a subtask: [lifeup://api/subtask_operation?main_id=1&edit_id=2&operation=delete](lifeup://api/subtask_operation?main_id=1&edit_id=2&operation=delete)
- Undo subtask completion: [lifeup://api/subtask_operation?main_id=1&edit_id=2&operation=undo_complete](lifeup://api/subtask_operation?main_id=1&edit_id=2&operation=undo_complete)

| Parameter     | Meaning          | Values               | Example    | Required | Notes                          |
| ------------ | ---------------- | ------------------- | ---------- | -------- | ------------------------------ |
| main_id      | Main task ID     | number greater than 0| 1         | No*      | One of main_id, main_gid, or main_name required |
| main_gid     | Main task group ID| number greater than 0| 1        | No*      | One of main_id, main_gid, or main_name required |
| main_name    | Main task name   | any text            | Study task | No*      | One of main_id, main_gid, or main_name required |
| edit_id      | Subtask ID       | number greater than 0| 2         | No*      | One of edit_id, edit_gid, or edit_name required |
| edit_gid     | Subtask group ID | number greater than 0| 2         | No*      | One of edit_id, edit_gid, or edit_name required |
| edit_name    | Subtask name     | any text            | Do homework| No*      | One of edit_id, edit_gid, or edit_name required |
| operation    | Operation type   | One of the following:<br/>complete<br/>undo_complete<br/>delete | complete | Yes | complete - Complete task<br/>undo_complete - Undo completion<br/>delete - Delete task |

**Response:**

| Field        | Type    | Description      | Example | Notes            |
| ------------ | ------- | ---------------- | ------- | ---------------- |
| main_task_id | Number  | Main task ID     | 1       |                  |
| subtask_id   | Number  | Subtask ID       | 2       |                  |
| subtask_gid  | Number  | Subtask group ID | 3       | May be empty     |

<br/>

### Achievement Management

?> Requires v1.98.0+

**Method name:** achievement

**Description:** Add or edit custom achievements and achievement subcategories

`error_code=save_failed` — LifeUp could not update or delete the achievement.

**Examples:**

- Create an achievement: [lifeup://api/achievement?name=Collector&desc=Collect 100 items&category_id=1](lifeup://api/achievement?name=Collector&desc=Collect 100 items&category_id=1)
  - You may need to replace `category_id` with your actual available achievement list id to test this example
- Create an achievement with unlock conditions: [lifeup://api/achievement?name=Millionaire&conditions_json=%5B%7B%22type%22%3A7%2C%22target%22%3A1000000%7D%5D&category_id=1](lifeup://api/achievement?name=Millionaire&conditions_json=%5B%7B%22type%22%3A7%2C%22target%22%3A1000000%7D%5D&category_id=1)
  - You may need to replace `category_id` with your actual available achievement list id to test this example
  - The decoded content of `conditions_json` is `[{"type":7,"target":1000000}]`
- Edit existing achievement: [lifeup://api/achievement?edit_id=1&name=New Achievement Name&exp=100](lifeup://api/achievement?edit_id=1&name=New Achievement Name&exp=100)

#### 1. Achievement Parameters

`/info` → `capabilities` → `achievement.condition_ids` / `achievement.secret_masked`

Submit the full condition list on edit. Unique IDs from this achievement preserve progress for unchanged definitions. Changed conditions and rows without IDs start at zero. Omit the list to keep it or send an empty array to clear it.

- `/achievement_conditions/1` → `_ID` → `id`
- `condition_ids=true` + `conditions_json` → `[{"id":12,"type":7,"target":1000000}]`
- `id ≤ 0` / `id ∉ /achievement_conditions/1` → `invalid_parameter`

`/achievements/{categoryId}` → `secret`, `secretMasked`, `color`, `skills`, `exp`, `coin`, `coinVariable`, `items`, `autoUseItem`, `writeFeeling`, `unclaimedCount`. Locked secrets hide content and rewards and return no conditions. For a locked secret, only saving the literal name `???` requires `manage_secret=true`. The flag does not reveal the original values.

- `secretMasked=1` → `name="???"`, `progress=0`, `items=[]`, `unclaimedCount=0`
- `secretMasked=1` + `name=???` → `secret_achievement_masked`

| Parameter      | Meaning           | Values               | Example   | Required | Notes                           |
| ------------- | ----------------- | -------------------- | --------- | -------- | ------------------------------- |
| edit_id       | Achievement ID to edit | number greater than 0 | 1      | No       | Required when editing          |
| is_subcategory| Is subcategory    | true or false        | false     | No       | Defaults to false               |
| name          | Achievement name   | any text             | Collector | No*      | Required for new achievements   |
| desc          | Description       | any text             | Collect 100 items | No |                               |
| icon_uri      | Icon              | emoji, http(s) URL, content URI, or empty | 🏆 | No | Not `icon`. Emoji is stored as an `emoji_` file. Empty clears. |
| order         | Sort order        | integer              | 1         | No       | Position in list                |
| category_id   | Category ID       | number greater than 0 | 1        | No*      | Required when creating subcategory |
| unlocked      | Unlock status     | true or false        | true      | No       | true - unlock immediately<br/>false - reset to locked |
| unlock_time   | Unlock time       | timestamp (milliseconds) | 1640995200000 | No | Only effective when already unlocked |
| delete        | Delete flag       | true or false        | false     | No       |                                |
| secret        | Hidden achievement| true or false        | false     | No       |                                |
| manage_secret | Edit masked content | true / false | true | No | `secret_achievement_masked` |
| write_feeling | Record feelings   | true or false        | false     | No       |                                |
| color         | Title color       | color string         | #66CCFF   | No       | # must be escaped as %23        |
| auto_use_item | Auto use item     | true or false        | false     | No       |                                |
| skills        | Skill IDs         | array of numbers greater than 0 | 1 | No    | Supports arrays (e.g., &skills=1&skills=2) |
| exp           | Experience reward | integer              | 100       | No       |                                |
| item_id       | Item ID           | number greater than 0 | 1        | No*      | One of item_id or item_name required |
| item_name     | Item name         | any text             | Treasure  | No*      | One of item_id or item_name required |
| item_amount   | Item quantity     | [1, 99]             | 1         | No       | Defaults to 1                   |
| items         | Item rewards JSON | JSON text            | [{"item_id":1,"amount":2}] | No | Set multiple item rewards, see format below |
| conditions_json| Unlock conditions JSON | JSON text      | [{"type":7,"target":1000000}] | No | Set unlock conditions, see format below |
| condition_ids | Edit by condition ID | true / false | true | No | `conditions_json` |
| coin         | Coin reward       | [0, 999999]      | 10         | No       | Amount of coins earned when unlocking the achievement |
| coin_var     | Coin reward variation | integer              | 5          | No       | Variation range for coin rewards |
| coin_set_type| How to set coin value | One of:<br/>absolute<br/>relative | absolute | No | absolute - directly set coin to value<br/>relative - add/subtract from original coin value |
| exp_set_type | How to set exp value | One of:<br/>absolute<br/>relative | absolute | No | absolute - directly set exp to value<br/>relative - add/subtract from original exp value |

**Response:**

| Field  | Type    | Description      | Example | Notes                    |
| ------ | ------- | ---------------- | ------- | ------------------------ |
| id     | Number  | Achievement ID   | 1000    | ID of new or edited achievement |

#### 2. Subcategory Parameters

| Parameter     | Meaning           | Values               | Example   | Required | Notes                           |
| ------------ | ----------------- | -------------------- | --------- | -------- | ------------------------------- |
| is_collapsed | Collapse status   | true or false        | false     | No       | Only applies to subcategories   |

Subcategories reject `icon_uri` (including emoji) with `unsupported_parameter`. Editing a subcategory without `is_subcategory=true` returns `is_subcategory_required`.
**Response:**

| Field  | Type    | Description      | Example | Notes                    |
| ------ | ------- | ---------------- | ------- | ------------------------ |
| id     | Number  | Achievement ID   | 1000    | ID of new or edited achievement (subcategory) |

#### 3. Unlock Condition Types

| Type Code | Description             | Requires related_id | related_id Type | target Description  |
| --------- | ----------------------- | ------------------ | --------------- | ------------------ |
| 0         | Task completion count   | Yes                | Task ID         | Number of completions |
| 1         | Task completion streak  | Yes                | Task ID         | Streak count       |
| 3         | Pomodoro count         | No                 | -               | Number of pomodoros |
| 4         | Days using LifeUp      | No                 | -               | Number of days     |
| 5         | Like count             | No                 | -               | Number of likes    |
| 6         | Daily completion streak | No                 | -               | Streak days        |
| 7         | Current coins          | No                 | -               | Amount of coins    |
| 8         | Coins earned in one day| No                 | -               | Amount of coins    |
| 9         | Task pomodoro count    | Yes                | Task ID         | Number of pomodoros |
| 10        | Item purchase count    | Yes                | Item ID         | Purchase count     |
| 11        | Item usage count       | Yes                | Item ID         | Usage count        |
| 12        | Loot box item count    | Yes                | Item ID         | Obtained count     |
| 13        | Skill level reached    | Yes                | Skill ID        | Level value        |
| 14        | Life level            | No                 | -               | Level value        |
| 15        | Total items obtained   | Yes                | Item ID         | Total obtain count |
| 16        | Items from synthesis   | Yes                | Item ID         | Synthesis count    |
| 17        | Current item quantity  | Yes                | Item ID         | Own count          |
| 18        | Task focus duration    | Yes                | Task ID         | Duration (minutes) |
| 19        | ATM savings           | No                 | -               | Savings amount     |
| 20        | External API          | No                 | -               | API defined        |
| 520       | Complete N distinct tasks daily | No         | -               | Distinct task count (deduplicated by group ID; existing type) |
| 524       | Complete N task completions daily | No       | -               | Total valid completion count in a day (v1.104.4+) |

> As of v1.104.4, types `520` and `524` use the following semantics:
>
> - Both share the same completion definition and local calendar day boundary (`TimeRange.today()`).
> - Ordinary tasks count `COMPLETED`; negative tasks count `GIVE_UP`.
> - Type `520` deduplicates by effective `groupId` (falls back to task record id when group id is missing). Completing the same unlimited task multiple times in a day still counts as 1 distinct task.
> - Type `524` counts each valid completion row. Completing the same unlimited task 5 times yields `completionCount = 5`.
> - Existing achievements with `type=520` keep the distinct-task semantics; no migration is required.

#### 4. JSON Format Specifications

##### Unlock Conditions (conditions_json)

Type `10` counts purchases of a specific item. Type `520` counts distinct tasks completed in a day. Type `524` counts all completions that day.

```json
[
    {
        "type": 7,
        "related_id": null,
        "target": 1000000
    },
    {
        "type": 10,
        "related_id": 1,
        "target": 5
    },
    {
        "type": 520,
        "related_id": null,
        "target": 5
    },
    {
        "type": 524,
        "related_id": null,
        "target": 10
    }
]
```

##### Item Rewards (items)

```json
[
    {
        "item_id": 1,
        "amount": 2
    },
    {
        "item_id": 2,
        "amount": 3
    }
]
```

<br/>

### Skill Management

?> Requires v1.98.0+

**Method name:** skill

**Description:** Create or edit custom skills (attributes)

**Examples:**

- Create a skill: [lifeup://api/skill?content=Programming&desc=Coding ability&color=%23FF6B6B](lifeup://api/skill?content=Programming&desc=Coding ability&color=%23FF6B6B)
- Edit skill experience: [lifeup://api/skill?id=1&exp=100](lifeup://api/skill?id=1&exp=100)
- Delete skill: [lifeup://api/skill?id=1&delete=true](lifeup://api/skill?id=1&delete=true)

`/info` → `capabilities` → `skill.clear_desc` → `lifeup://api/skill?id=1&clear_desc=true`

`/info` → `capabilities` → `skill.include_hidden` → `/skills?include_hidden=true`

Include hidden attributes, excluding deleted ones. Change status from 1 to 0 to show one again. `lifeup://api/skill?id=1&status=0`

| Parameter    | Meaning           | Values               | Example    | Required | Notes                           |
| ----------- | ----------------- | -------------------- | ---------- | -------- | ------------------------------- |
| id          | Skill ID          | number greater than 0 | 1         | No       | Required when editing           |
| content     | Skill name        | any text             | Programming| No*      | Required for new skills         |
| desc        | Description       | any text             | Coding ability | No    |                                |
| clear_desc | Clear description | true / false | true | No | Omitted or blank text keeps the description. Do not send nonempty text when clearing it. (`desc`) |
| icon        | Icon              | any text             | 💻         | No       | Can use emoji                   |
| color       | Color             | color string         | #FF6B6B    | No       | # must be escaped as %23        |
| type        | Type              | integer              | 0          | No       |                                |
| order       | Sort order        | integer              | 1          | No       | Raw mixed-list position. When used alone, the skill is placed at that position and the final group is inferred from layout; when used with `group_id`, it is snapped to the nearest legal position inside the target group |
| group_id    | Skill group ID    | integer              | 10         | No       | Requires v1.103.0+; it cannot be less than `0`, and only `0` moves the skill to the ungrouped area. When used alone, new skills are appended to the target group tail, while edited skills keep their current position if already in that group, otherwise they move to the group tail; when used with `order`, `group_id` takes priority |
| status      | Status            | integer              | 0          | No       |                                |
| exp         | Experience points | number greater than or equal to 0 | 100 | No | Current skill experience        |
| delete      | Delete flag       | true or false        | false      | No       | Only valid when editing         |

**Response:**

| Field  | Type    | Description    | Example | Notes                    |
| ------ | ------- | -------------- | ------- | ------------------------ |
| id     | Number  | Skill ID       | 1000    | ID of new or edited skill |

<br/>

### Level rules :id=level_define

**Method name:** level_define

**Description:** Preview, switch or replace level rules

`/info` → `capabilities` → `level_define.source` → `lifeup://api/level_define?query=true&source=custom`

| Parameter | Meaning | Example |
| --- | --- | --- |
| query | Read only. Omit the source for the active rules. | true |
| source | `query=true` → `custom` / `builtin` | custom |
| custom | Switch to custom or built-in rules. | `true` / `false` |
| levels | Save and activate custom rules, overriding the switch. Start at 1 and avoid overlaps. Gaps use the previous range’s XP cost. Fill gaps before sending to older versions. Use positive integer XP per level and generate 1 to 10,000 levels. | `[{"levelStart":1,"levelEnd":10,"perLevelExp":100}]` |

Returns whether the requested rules are custom, whether custom rules are active, and the ranges as JSON.

- `level_define` → `custom`, `activeCustom`, `levels`
- `GET /level_defines?source=builtin` → `custom`, `activeCustom`, `levels`
- ContentProvider → `active_custom`
- `levelStart` / `level_start`, `levelEnd` / `level_end`, `perLevelExp` / `per_level_exp`
- `source` → `invalid_parameter`
- `levels` → `invalid_levels` / `invalid_level_row`
- `error_code=database_error` — Saving the custom rules or level table failed. Changes to both were rolled back.

<br/>

### Skill Group Management :id=skill_group_management

Requires v1.103.0+

**Method name:** skill_group

**Description:** Create, edit, delete, or reorder skill groups. The sort API also supports mixed ordering of groups and skills.

**Examples:**

- Create a group: [lifeup://api/skill_group?content=Combat](lifeup://api/skill_group?content=Combat)
- Edit a group: [lifeup://api/skill_group?id=10&content=Combat&order=20&collapsed=true](lifeup://api/skill_group?id=10&content=Combat&order=20&collapsed=true)
- Delete a group: [lifeup://api/skill_group?id=10&delete=true](lifeup://api/skill_group?id=10&delete=true)
- Sort groups and skills together:

```text
lifeup://api/skill_group?sort_json=[{"type":"skill","id":2},{"type":"group","id":10},{"type":"skill","id":3}]
```

| Parameter | Meaning | Values | Example | Required | Notes |
| --------- | ------- | ------ | ------- | -------- | ----- |
| id | Skill group ID | number greater than 0 | 10 | No* | Required when editing or deleting |
| content | Group name | any text | Combat | No* | Required when creating |
| order | Sort order | integer | 20 | No | Raw `orderInCategory` value; it must be unique in the mixed skill/group list |
| collapsed | Collapse state | true or false | true | No | Whether the group is collapsed |
| delete | Delete flag | true or false | false | No | Only valid when editing |
| sort_json | Mixed sort nodes | JSON array | `[{"type":"skill","id":2},{"type":"group","id":10}]` | No* | When provided, CRUD parameters are ignored and the mixed sort plan is applied. Partial sorting is supported: unspecified nodes keep their relative order |

`sort_json` node format:

| Field | Meaning | Values |
| ----- | ------- | ------ |
| type | Node type | `skill` / `group` |
| id | Entity ID | number greater than 0 |

**Response:**

| Field | Type | Description | Example | Notes |
| ----- | ---- | ----------- | ------- | ----- |
| id | Number | Skill group ID | 10 | Returned for create / edit / delete |
| count | Number | Number of sorted nodes | 3 | Returned for `sort_json` requests |

<br/>

### App Settings

?> Requires v1.98.0+

**Method name:** app_settings

**Description:** Adjust app interface settings

**Examples:**

- Enable compact mode: [lifeup://api/app_settings?is_enable_compact_mode=true](lifeup://api/app_settings?is_enable_compact_mode=true)
- Enable Material You theme: [lifeup://api/app_settings?is_enable_material_you=true](lifeup://api/app_settings?is_enable_material_you=true)
- Change settings and restart UI immediately: [lifeup://api/app_settings?is_enable_compact_mode=true&restart_activities=true](lifeup://api/app_settings?is_enable_compact_mode=true&restart_activities=true)

| Parameter              | Meaning           | Values          | Example | Required | Notes                           |
| --------------------- | ----------------- | --------------- | ------- | -------- | ------------------------------- |
| is_enable_compact_mode| Enable compact mode| true or false  | true    | No       | Simplify interface elements     |
| is_enable_material_you| Enable Material You| true or false  | true    | No       | Enable Material You theme       |
| restart_activities    | Restart interface | true or false   | true    | No       | Apply interface changes immediately |
| broadcast_event | LifeUp Labs broadcast events | true or false | true | No | Default off. Same switch as Settings → Labs |
| exp_punishment_factor | Experience penalty factor | float [0, 10] | 0.2 | No | Default 0.2 |
| coin_punishment_factor | Coin penalty factor | float [0, 10] | 0 | No | Default 0 |

All settings are validated before saving. Factors must be finite. Values below 0 or above 10 are clamped to 0 or 10.

`lifeup://api/query?key=punishment` → `exp_factor`, `coin_factor`

**Response:**

| Field  | Type    | Description  | Example | Notes                    |
| ------ | ------- | ------------ | ------- | ------------------------ |
| result | Integer | Result code  | 0       | 0 indicates success      |

<br/>

### Simple Query

!> The functions here are used with automated tools/secondary development. If you need to query a complete list of data, you can refer to our [`LifeUp SDK`, `LifeUp Cloud`](https://github.com/Ayagikei/LifeUp-SDK) and [`LifeUp Desktop`.](https://github.com/Ayagikei/LifeUp-Desktop)

**Method name:** query

**Description:** query parameters

`error_code=provider_only` — `query?key=profile` requires an authorized ContentProvider caller.

**Example:** - Query the current number of coins: [lifeup://api/query?key=coin](lifeup://api/query?key=coin)
- Query broadcast events switch: [lifeup://api/query?key=broadcast](lifeup://api/query?key=broadcast) → `{enabled}`

| Parameter   | Meaning              | Type                                                         | Example | Required                                    | Notes                                                        |
| ----------- | -------------------- | ------------------------------------------------------------ | ------- | ------------------------------------------- | ------------------------------------------------------------ |
| key         | type of query        | Only one of the following values:<br/>coin<br/>atm<br/>item<br/>item_id_list<br/>tomato<br/>task<br/>broadcast<br/>achievement<br/>credit_limit<br/>punishment<br/>capabilities<br/>profile | coin    | yes                                         | coin - current amount of coins<br/>atm - current ATM balance<br/>item - Item information for the specified `itemId`<br/>item_id_list - List of item IDs specified by `categoryI...
| achievement_id | Achievement ID | integer | 12 | Only for `key=achievement` | > 0 |
| item_id     | the id of the item   | a number greater than 0                                      | 1       | When the key is `item`, it must be provided |                                                              |
| category_id | the Shop category id | Number greater than or equal to 0                            | 0       | no*                                         | Required only when the key is `item_id_list`, representing the ID of the list to be queried. |
| task_id / taskId | Task ID          | Number greater than 0                                        | 1       | When key is `task`, one of three* is required | Queried task ID |
| task_gid / taskGid / task_group_id / taskGroupId | Task group ID | Number greater than 0 | 1 | When key is `task`, one of three* is required | Queried task group ID |
| task_name / taskName | Task name      | Any text                                                     | Study   | When key is `task`, one of three* is required | Fuzzy-matched task name |
| withSubTasks | Include sub-tasks   | true or false                                                | true    | No                                          | Available only when key is `task`; defaults to true |

An authorized ContentProvider caller can use `lifeup://api/query?key=capabilities` to read phone features. The `capabilities` extra is a JSON array encoded as text. For Cloud requests use `/info`, which accounts for the bridge.

With authorized ContentProvider access, `lifeup://api/query?key=profile` returns `profile_id`, the UUID of the current save. Optionally pass a positive `item_id` to also get `item_name` and `item_created_at` (milliseconds since the Unix epoch) when available.

`lifeup://api/query?key=achievement&achievement_id=12`

- `achievement_id`, `name`, `desc`, `progress`, `status`, `unlocked_time`, `color`, `secret`, `secretMasked`, `unclaimedCount`, `exp`, `coin`, `coinVariable`, `items` (JSON array as text). A locked secret achievement has `secretMasked=true`. Never write its placeholders back.
- Only when visible — `skills` (JSON array as text), `autoUseItem`, `writeFeeling`.
- `key=credit_limit` → `value`. `key=punishment` → `exp_factor`, `coin_factor`.

**`key=task` (ContentProvider)** — Authorized task queries also return the following editing fields. Treat missing optional values as unknown.

- `taskType`, `currentCycle`, `isAutoStart`, `startAtDeadline`, `isTeamTask`, `isFrozen`, `importance`, `difficulty`, `autoUseItem`, `writeFeelings`.
- `countProgressCurrent`, `countProgressTarget`, `isAffectShopReward`, `enableProportionalSettlement`, `expectedFocusMinutes`.
- `reminderBeforeStartMillis`, `reminderBeforeDeadlineMillis`.
- `repeatEndMode` (`COUNT`, `DATE`), `repeatEndBehavior` (`TERMINATE`, `FREEZE`), `repeatEndTargetCycleCount`, `repeatEndDateMillis`, `repeatEndInclusive`.

**Return Value:**

Only supported since version 1.90.2

When querying coin/atm:

| Parameter | Meaning                             | Type               | Example | Required | Notes |
| --------- | ----------------------------------- | ------------------ | ------- | -------- | ----- |
| value     | Numeric value returned by the query | number             | 1000    | yes      |       |

When querying an item:

| Parameter        | Meaning                         | Type     | Example   | Required | Notes |
| ---------------- | ------------------------------- | -------- | --------- | -------- | ----- |
| item_id          | the id of the item              | number   | 1         | yes      |       |
| name             | the name of the item            | any text | Coffee    | yes      |       |
| desc             | description                     | any text |           | no       |       |
| icon             | icon URL                        | any text | icon.webp | no       | If it is a local file, only the file name is returned |
| category_id      | category data id                | number   | 1         | yes      |       |
| stock_number     | shop stock quantity             | number   | -1        | yes      | `-1` represents infinite shop inventory |
| own_number       | the own number in the Inventory | number   | 10        | yes      |       |
| price            | the price                       | number   | 100       | yes      |       |
| order            | sort by                         | number   | 100       | yes      | Weight value when custom sorting |
| disable_purchase | Whether to disable purchase     | true or false | true | yes |       |
| purchase_limit   | Restriction rules               | JSON text | [{"limitType":0,"limitNumber":5}] | yes | Current restriction list |
| limit_scope      | Restriction scope               | purchase / use / both | use | yes | Returned as API text value |
| title_color_string | Title color | string | #66CCFF | yes |  |
| action_text | Use button text | string | "" | yes |  |
| unlist | Unlisted | boolean | false | yes |  |
| disable_use | Use disabled | boolean | false | yes |  |

When querying item_id_list:

| Parameter | Meaning                           | Type   | Example | Required | Notes |
| --------- | --------------------------------- | ------ | ------- | -------- | ----- |
| item_ids  | Comma-separated item ID array     | string | 1,2,3,4 | yes      |       |

When querying tomato:

| Parameter | Meaning                  | Type   | Example | Required | Notes |
| --------- | ------------------------ | ------ | ------- | -------- | ----- |
| total     | Total tomato count       | number | 100     | yes      |       |
| available | Available tomato count   | number | 50      | yes      |       |
| exchanged | Exchanged tomato count   | number | 50      | yes      |       |

When querying task (v1.101.0+):

| Parameter   | Meaning                      | Type        | Example | Required | Notes                           |
| ----------- | ---------------------------- | ----------- | ------- | -------- | ------------------------------- |
| _ID         | Task ID                      | number      | 1       | yes      | -                               |
| _GID        | Task group ID                | number      | 1       | yes      | -                               |
| name        | Task name                    | text        | Study   | yes      | -                               |
| notes       | Notes                        | text        | -       | no       | May be empty                    |
| status      | Task status                  | number      | 0       | yes      | 0=incomplete, 1=completed       |
| startTime   | Start time                   | number      | -       | yes      | Unix timestamp (milliseconds)   |
| deadline    | Deadline time                | number      | -       | no       | Unix timestamp (milliseconds), may be empty |
| remindTime  | Remind time                  | number      | -       | no       | Unix timestamp (milliseconds), may be empty |
| frequency   | Repetition frequency         | number      | -       | yes      | -                               |
| weekdays    | Weekdays                     | text        | 1,3,5   | no       | v1.106.0+; empty when not weekday mode. 1=Monday … 7=Sunday |
| exp         | EXP reward                   | number      | -       | yes      | -                               |
| skillIds    | Skill ID list                | JSON text   | -       | yes      | JSON array format               |
| coin        | Coin reward                  | number      | -       | no       | May be empty                    |
| coinVariable| Random coin reward           | number      | -       | no       | May be empty                    |
| itemId      | First reward item ID         | number      | -       | no       | May be empty                    |
| itemCount   | First reward item count      | number      | -       | no       | Returned when itemId exists     |
| items       | Item reward list             | JSON text   | -       | yes      | JSON array format               |
| words       | Completion incentive words   | text        | -       | no       | May be empty                    |
| categoryId  | Category ID                  | number      | -       | no       | May be empty                    |
| order       | Order                        | number      | -       | yes      | -                               |
| name_extended | Extended name              | text        | -       | yes      | Same as name                    |
| subTasks    | Sub-task list                | JSON text   | -       | yes      | JSON array format, see below    |

**Sub-tasks (subTasks) field description:**

The `subTasks` field is a JSON array, each element contains the following fields:

- `id`: Sub-task ID
- `gid`: Sub-task group ID
- `todo`: Sub-task content
- `status`: Sub-task status (0=incomplete, 1=completed)
- `remindTime`: Remind time (Unix timestamp, milliseconds)
- `exp`: EXP reward
- `coin`: Coin reward
- `coinVariable`: Random coin reward
- `items`: Item reward list
- `order`: Order
- `autoUseItem`: Whether to automatically use item

> [!NOTE]
> The tables above describe **URL Scheme Activity** `query` and **broadcast extras**. They do **not** include `effects` or `background`, to avoid leaking local image URLs. Authorized Content Provider reads, Cloud, and MCP with `detail=true` are covered below.

### Authorized reads: `effects` and task background :id=authorized-read-effects-background

Requires App **v1.109.6+** and updated Cloud/SDK.

| Read path | Item `effects` | Task `background` |
| --------- | -------------- | ------------------- |
| Authorized Content Provider (`query` with `key=item` / `key=task`) | JSON string `[{type,info}]`, same shape as `item` writes | JSON string `{"url","alpha","enableOutline","useLightRemarkTextColor"}`; **per-task custom background only** (not global/history) |
| Cloud `GET /items`, `GET /tasks` `data` entries | Structured array/object (not a nested string) | Same |
| Missing / `null` | **Unavailable** (old client or not exported), not an empty list | Missing/not exported: read **unavailable** (older provider or export limits)—**not** proof the App has no task background |
| `[]` (effects only) | No use effects | — |

**Icons and background URLs**

- Local `content://` URIs: display via Cloud `GET /files/{encodeURIComponent(uri)}`; remote `https://` links may be shown directly.
- When Cloud auth is enabled, send `Authorization` **only to Cloud**, never to third-party image hosts; display links omit the token and are **not** write parameters for `item` / `edit_task`.
- MCP with `detail=true` returns `effects`, `background`, plus display-only **`iconUrl` / `backgroundUrl`**; compact lists omit them. Full HTTP fields: [API reference](/guide/api-reference).

- URLs in effect `info` and some background reads may include private query parameters; do not share them or auto-fetch them in untrusted contexts.
**Also on authorized reads (v1.109.6+):** `schemeFrequency` on `query` `key=task` and `/tasks` — recurrence for writes (Ebbinghaus `-3`; legacy `frequency` may still read `1`).

**Edit/write notes:** reward writes accept `amount` where reads use `itemCount`. Editing tasks, subtasks, or achievements rejects non-existent item IDs and invalid condition/skill sets; explicit empty arrays clear those collections. Count-type targets require a **positive** `target_times`.


<br/>

### Query Attributes :id=query_skill

!> The functions here are used with automated tools/secondary development.

**Method name:** query_skill

**Description:** Query the basic information, raw sort fields, and level/experience data of a specified skill.

It is possible to use this api to customize your attributes widgets.

**Example:**

- Query strength attribute: [lifeup://api/query_skill?id=1](lifeup://api/query_skill?id=1)

| Parameter | Meaning              | Type                    | Example | Required | Notes |
| --------- | -------------------- | ----------------------- | ------- | -------- | ----- |
| id        | attribute (skill) id | a number greater than 0 | 1       | yes      | For the acquisition method, please refer to the above "Basic Knowledge - Person Level Data ID" |

**Return Value:**

Only supported since version 1.90.6

| Parameter            | Meaning                              | Type   | Example  | Required | Notes |
| -------------------  | ------------------------------------ | ------ | -------- | -------- | ----- |
| id                   | skill id                             | number | 1        | yes      | Added to `query_skill` in v1.103.0+ |
| name                 | attribute name                       | string | strength | yes      |       |
| order                | raw sort order                       | number | 20       | yes      | Added in v1.103.0+; `orderInCategory` |
| group_id             | skill group ID                       | number | 10       | yes      | Added in v1.103.0+; returns `0` when the skill is not in a group |
| status               | status                               | number | 0        | yes      | Added in v1.103.0+; `0` = normal, `1` = hidden |
| level                | level                                | number | 10       | yes      |       |
| total_exp            | total experience points              | number | 10000    | yes      |       |
| until_next_level_exp | EXP required to reach the next level | number | 99       | yes      |       |
| current_level_exp    | Earned EXP above current level       | Number | 1000     | Yes      |       |

<br/>

### Query Skill Group :id=query_skill_group

Requires v1.103.0+

**Method name:** query_skill_group

**Description:** Query a single skill group and return its raw sort and collapsed state.

**Example:**

- Query a skill group: [lifeup://api/query_skill_group?id=10](lifeup://api/query_skill_group?id=10)

| Parameter | Meaning | Type | Example | Required | Notes |
| --------- | ------- | ---- | ------- | -------- | ----- |
| id | Skill group ID | number greater than 0 | 10 | yes | - |

**Return Value:**

| Parameter | Meaning | Type | Example | Required | Notes |
| --------- | ------- | ---- | ------- | -------- | ----- |
| id | Skill group ID | number | 10 | yes | - |
| content | Group name | string | Combat | yes | - |
| order | Raw sort order | number | 20 | yes | `orderInCategory` |
| collapsed | Collapse state | string | true | yes | Returned as `true` / `false` text |

<br/>

<br/>

### Special interface

#### Random

?> This API is released in v1.93.0.

**Method name:** random

**Description:** A simple random interface that can trigger one of multiple APIs at random.

**Example:**

- Equally likely to randomly display `scissors`, `rock`, or `paper`: [lifeup://api/random?api=lifeup:%2F%2Fapi%2Ftoast%3Ftext%3Drock&api=lifeup:%2F%2Fapi%2Ftoast%3Ftext%3Dscissors&api=lifeup:%2F%2Fapi%2Ftoast%3Ftext%3Dpaper](lifeup://api/random?api=lifeup:%2F%2Fapi%2Ftoast%3Ftext%3Drock&api=lifeup:%2F%2Fapi%2Ftoast%3Ftext%3Dscissors&api=lifeup:%2F%2Fapi%2Ftoast%3Ftext%3Dpaper)

- 90% probability to display `rock`, 5% probability for `scissors`, and 5% probability for `paper`: [lifeup://api/random?api=lifeup:%2F%2Fapi%2Ftoast%3Ftext%3Drock&api=lifeup:%2F%2Fapi%2Ftoast%3Ftext%3Dscissors&api=lifeup:%2F%2Fapi%2Ftoast%3Ftext%3Dpaper&weight=90&weight=5&weight=5](lifeup://api/random?api=lifeup:%2F%2Fapi%2Ftoast%3Ftext%3Drock&api=lifeup:%2F%2Fapi%2Ftoast%3Ftext%3Dscissors&api=lifeup:%2F%2Fapi%2Ftoast%3Ftext%3Dpaper&weight=90&weight=5&weight=5)

| Parameter | Meaning    | Values                 | Example                                | Required | Notes |
| --------- | ---------- | ---------------------- | -------------------------------------- | -------- | ----- |
| api       | Random API | Any text               | lifeup:%2F%2Fapi%2Ftoast%3Ftext%3Drock | Yes      | Supports calling in array form (i.e., multiple api parameters, as seen in the examples above) |
| weight    | Weight     | Numbers greater than 0 | 1                                      | No       | Supports calling in array form.<br/><br/>If weight is not specified, all weights are equal (equal probability).<br/>If weights are specified, they are assigned sequentially: e.g., the first weight corresponds to the first api parameter.<br/><br/>**Please ensure that the number of weight parameters matches the number of api parameters, or it may not take effect.** |

<br/>

#### Confirm Dialog

**Method name:** confirm_dialog

**Description:** A pop-up selection window pops up. You can customize the title, text, positive button, and negative button. Other interfaces can also be called when the button is clicked.

**Example:**

- [<a href="lifeup://api/confirm_dialog?title=Do you believe in love&positive_action=lifeup:%2F%2Fapi%2Ftoast%3Ftext%3Dbelieve&negative_action=lifeup:%2F%2Fapi%2Ftoast%3Ftext%3Ddo not believe">lifeup://api/confirm_dialog?title=Do you believe in love&positive_action=lifeup:%2F%2Fapi%2Ftoast%3Ftext%3Dbelieve&negative_action=lifeup:%2F%2Fapi%2Ftoast%3Ftext%3Ddo not believe</a>](lifeup://api/confirm_dialog?title=Do you believe in love&positive_action=lifeup:%2F%2Fapi%2Ftoast%3Ftext%3Dbelieve&negative_action=lifeup:%2F%2Fapi%2Ftoast%3Ftext%3Ddo not believe)
- Other usage scenarios:
  - Choice of rewards
  - Event branch selection

| Parameter       | Meaning              | Type     | Example  | Required | Notes |
| --------------- | -------------------- | -------- | -------- | -------- | ----- |
| title           | popup title          | any text | Title    | yes      |       |
| message         | detailed description of the popup window | any text | This is the content of the popup window | no |  |
| positive_text   | positive button text | any text | YES      | no       |       |
| negative_text   | negative button text | any text | NO       | no       |       |
| neutral_text    | neutral button text  | any text | QUESTION | no       |       |
| positive_action | the link response of the positive button | URL (other interface) | lifeup:%2F%2Fapi%2Ftoast%3Ftext%3D You clicked OK | no | It is actually the escaped text of the popup message interface. For escape rules, please refer to `Basic Knowledge - Escape`. |
| negative_action | the link response of the negative button | URL (other interface) | Same as above | no |  |
| neutral_action  | the link response of the neutral button  | URL (other interface) | Same as above | no |  |
| cancel_action   | the link response of the cancel action   | URL (other interface) | Same as above | no |  |

<br/>

#### No Action

**Method name:** placeholder

**Note:** This interface itself does not handle any logic, but you can use it with callback and broadcast.

**Example:**

- [lifeup://api/placeholder?broadcast=app.lifeup.item.rest](lifeup://api/placeholder?broadcast=app.lifeup.item.rest)

<br/>

#### Variable Placeholder

`LifeUp` provides user intervention processing methods for parameters.

| Placeholder                          | Meaning                                                      | Example                                                      |
|--------------------------------------|--------------------------------------------------------------|--------------------------------------------------------------|
| [$text\|title]                       | Text placeholder                                             | [$text\|Enter task name]                                     |
| [$number\|Title]                     | Number placeholder (without decimal point)                   | [$number\|Enter price]                                       |
| [$number\|Title\|signed]             | Number placeholder (without decimal point), show sign        | [$number\|Enter price\|signed]                               |
| [$decimal\|title]                    | Number placeholder (with decimal point)                      | [$decimal\|Enter ATM rate]                                   |
| [$decimal\|title\|signed]            | Number placeholder (with decimal point), show sign           | [$decimal\|Enter ATM rate\|signed]                           |
| [$item]                              | Select an item, it will be replaced with item id              | [$item]                                                      |
| [$task_category]                     | Select task list, which will be replaced with task list id    | [$task_category]                                             |
| [$time\|Anchor Time\|Offset in Milliseconds(optional)] | Time Placeholder<br/><br/>Possible values for Anchor Time:<br/>`current`, `today`, `this_monday`, `last_monday`, `this_month`, `last_month`, `this_year`, `last_year` <br/><br/>Offset in milliseconds should be an integer, default is 0 milliseconds | Midnight today: [$time\|today]<br/>Midnight tomorrow: [$time\|today\|86400000] |
| [$random_number\|Min\|Max]           | Random number placeholder (without decimal point)             | [$random_number\|0\|3000]                                    |
| [$random_decimal\|Min\|Max]          | Random number placeholder (with decimal point)                | [$random_decimal\|1.0\|2.0]                                  |

**Example 1: When using, select an item to reduce the price by 1 coin**

For instance, after setting the API for price reduction of a specific shop item, you may want to allow the user to select the specified item when calling instead of preset the id.

The following API can only reduce the price of the shop item with id 1 by 1 coin:

````url
lifeup://api/item?id=1&set_price=-1&set_price_type=relative
````

You only need to modify the item id to a placeholder [$item], and when the call is made, the user can actively select the item that they want to reduce the price:

<a href="lifeup://api/item?id=[$item]&set_price=-1&set_price_type=relative">lifeup://api/item?id=[$item]&set_price=-1&set_price_type=relative</a>

**Example 2: Task template, just enter the task name and selection list to create a pre-set reward template**

<a href="lifeup://api/add_task?todo=[$text|Enter a task name]&notes=This is a reward template for a task&coin=10&coin_var=10&exp=2048&skills=1&skills=2&skills=3&category=[$task_category]]">lifeup://api/add_task?todo=[$text|Enter a task name]&notes=This is a reward template for a task&coin=10&coin_var=10&exp=2048&skills=1&skills=2&skills=3&category=[$task_category]]</a>

<br/>

#### End Callback

You can add the callback parameter to all interfaces to implement the processing of calling back the URL after the call.

This can also be used to splice multiple interfaces, for example, if you want to implement a prompt after the jump:

lifeup://api/goto?page=lab + lifeup://api/toast?text=callback

You can use the callback parameter. Please also refer to the above **Basics - Escaping**. You can write this kind of processing:

<a href="lifeup://api/goto?page=lab&callback=lifeup:%2F%2Fapi%2Ftoast%3Ftext%3Dtest callback">lifeup://api/goto?page=lab&callback=lifeup:%2F%2Fapi%2Ftoast%3Ftext%3Dtest callback</a>

Of course, you can add multiple links to a shop item to achieve this effect.

Besides, this callback is more used for:

X application -> LifeUp -> X application

or

X application -> LifeUp -> Y application

<br/>

#### Broadcast return value

!> The functions here are used with automated tools/secondary development, and there are certain thresholds.

By adding this parameter, the original return value of the API can also be sent by broadcasting. so that automated tools such as Tasker can receive it.

The value of broadcast is equivalent to the value of the operation column of "Intentions Received" in Tasker. You can fill in any text, as long as the two correspond.

**For example, using the API for querying gold coins with Tasker ([If you're using MacroDroid, please check this link.](https://github.com/Ayagikei/LifeUp/issues/43)):**

[lifeup://api/query?key=coin](lifeup://api/query?key=coin)

1. Add the broadcast parameter to enable it to broadcast the return value to the Tasker, which can be any text, such as `app.lifeup.query.coin`.

   [lifeup://api/query?key=coin&broadcast=app.lifeup.query.coin](lifeup://api/query?key=coin&broadcast=app.lifeup.query.coin)

2. Add event in Tasker -> "Intent Received", fill in "app.lifeup.query.coin" in the action column

3. The task in Tasker can then receive the return value of `value` in the form of a `%value` variable.

4. Then you can judge the number of gold coins in Tasker to achieve various effects. (For example, change the desktop wallpaper according to the number of gold coins?)

![](_media/api/broadcast_01.png ':size=30%')

![](_media/api/broadcast_02.png ':size=30%')

![](_media/api/broadcast_03.png ':size=30%')

![](_media/api/broadcast_04.png ':size=30%')

<br/>

---

## Broadcast Event Notification

!> The functions here are used with automated tools/secondary development.

> In version 1.90.2, we will broadcast various events to the outside world. You can use automation tools such as Tasker to receive these events to trigger Tasker actions.
>
### Enable

**By default, broadcast events are turned off.**

You can enable it in `Settings`-`Labs`-`Developer mode`-`Broadcast events`.

### Example: Change wallpaper with an item

1. Create a new item called "Change Wallpaper".
2. In Tasker, go to `Configuration file`->`Event`->`System`->`Intent Received`, enter `app.lifeup.item.use` in the operation column, and return.
3. Click New Task and enter any name (for example, change wallpaper).
4. Click the + sign in the lower right corner to add a task, select `Task`->`If`
5. Adjust the condition column to `%name eq change wallpaper`.
6. Go back, `Insert Action` select `If`.
7. Click the + sign in the lower right corner again to add a task, select `Display` -> `Set Wallpaper`
8. (Optional) Replace `Type` with `All`
9. In the image column, click the 🔍 icon and select the wallpaper file you want
10. Exit and check if this configuration is enabled.
11. Use the "Wallpaper Change" item in `LifeUp`, you should be able to see the wallpaper change successfully

![](_media/api/broadcast_sample_01.png ':size=30%')

![](_media/api/broadcast_sample_02.png ':size=30%')

![](_media/api/broadcast_sample_03.png ':size=30%')

![](_media/api/broadcast_sample_04.png ':size=30%')

Using `No Action`+`Broadcast return value` can achieve this effect in a more concise way, you can explore it.

<br/>

### Task completed

**Name:** app.lifeup.task.complete

**Return value:**

| Parameters  | Meaning          | Examples        |
| ----------- | ---------------- | --------------- |
| task_id     | task id          | 1               |
| task_gid    | task group id    | 1               |
| name        | task name        | Getting started |
| category_id | task category id | 1               |

### Task given up

**Name:** app.lifeup.task.giveup

**Return value:**

| Parameters  | Meaning          | Examples        |
| ----------- | ---------------- | --------------- |
| task_id     | task id          | 1               |
| task_gid    | task group id    | 1               |
| name        | task name        | Getting started |
| category_id | task category id | 1               |

### Task overdue

**Name:** app.lifeup.task.overdue

**Return value:**

| Parameters | Meaning                 | Examples                        |
| ---------- | ----------------------- | ------------------------------- |
| task_ids   | task id **array**       | [1, 2, 3]                       |
| task_gids  | task group id **array** | [1, 2, 3]                       |
| names      | task name **array**     | [Getting started, Drink Waters] |
| task_ids_json  | task id **Json array**   | [1, 2, 3]                       |
| task_gids_json | task group id **Json array** | [1, 2, 3]                       |
| names_json     | task name **Json array** | ["Getting started", "Drink Waters"]                      |

### Achievement unlocked

**Name:** app.lifeup.achievement.unlock

**Return value:**

| Parameters     | Meaning          | Examples                 |
| -------------- | ---------------- | ------------------------ |
| achievement_id | achievement id   | 1                        |
| name           | achievement name | Using LifeUp for 30 days |

### Items purchased

**Name:** app.lifeup.item.purchase

**Return value:**

| Parameters | Meaning           | Examples          |
| ---------- | ----------------- | ----------------- |
| item_id    | item id           | 1                 |
| name       | item name         | Break 10 branches |
| amount     | purchase quantity | 1                 |

### Item used

**Name:** app.lifeup.item.use

**Description:** Sent when a normal item use or simple synthesis use-flow succeeds.

**Return value:**

| Parameters | Meaning      | Examples          |
| ---------- | ------------ | ----------------- |
| item_id    | item id      | 1                 |
| name       | item name    | Break 10 branches |
| amount     | use quantity | 1                 |
| inventory_record_id | optional persisted inventory record ID (Long, included when > 0; matches `GET /inventory_records` with `resCode = 1` for backfill/deduplication; omitted on older versions or when unavailable) | 42 |

### Synthesis complete

> [!NOTE]
> This broadcast event was released in v1.102.8.

**Name:** app.lifeup.synthesis.complete

**Description:** Sent when a recipe synthesis completes successfully.

**Return value:**

| Parameters   | Meaning                            | Examples                                              |
| ------------ | ---------------------------------- | ----------------------------------------------------- |
| formula_id   | formula id                         | 1                                                     |
| formula_name | formula name                       | Toolbox Recipe                                        |
| times        | execution times                    | 3                                                     |
| input_count  | number of input item entries       | 2                                                     |
| output_count | number of output item entries      | 1                                                     |
| inputs_json  | JSON array of all consumed inputs  | [{"item_id":7,"name":"Wood","amount":6}]              |
| outputs_json | JSON array of all produced outputs | [{"item_id":9,"name":"Toolbox","amount":3}]           |

**Notes:**

- This event is only sent after the synthesis succeeds.
- If materials are insufficient, the formula does not exist, saving fails, or `Broadcast events` is disabled, this event is not sent.
- A single API call sends only one event even if `times > 1`.
- In `inputs_json` and `outputs_json`, each item uses the following structure:

```json
{
  "item_id": 7,
  "name": "Wood",
  "amount": 6
}
```

- `amount` is the **total consumed / total produced** in this execution, not the per-formula amount.

### Feelings added / updated

**Name:** app.lifeup.feelings.add

**Return value:**

| Parameters | Meaning | Examples |
| --- | --- | --- |
| feelings_id | feeling id | 1 |
| action_type | `add` or `update` | add |
| content | feeling text | Feeling good today! |
| create_time | created-at timestamp (ms) | 1642060800000 |
| relate_type | related object type | 0 |
| related_id | related object id | 1 |
| attachments_count | attachment count | 2 |
| attachments | attachment path array | ["/path/1", "/path/2"] |

### Level up

**Name:** app.lifeup.level.up

**Return value:**

| Parameters | Meaning       | Examples |
| ---------- | ------------- | -------- |
| skill_id   | task id       | 1        |
| name       | name          | strength |
| level      | current level | 2        |

### Level down

**Name:** app.lifeup.level.down

**Return value:**

| Parameters | Meaning       | Examples |
| ---------- | ------------- | -------- |
| skill_id   | task id       | 1        |
| name       | name          | strength |
| level      | current level | 2        |

### Shop item countdown

**Name:**

- Start: app.lifeup.item.countdown.start
- Stop: app.lifeup.item.countdown.stop
- Complete: app.lifeup.item.countdown.complete

**Return value:**

| Parameters | Meaning                       | Examples                  |
| ---------- | ----------------------------- | ------------------------- |
| item_id    | item id                       | 1                         |
| name       | item name                     | play games for 30 minutes |
| time_left  | time remaining (milliseconds) | 30000                     |

### Pomodoro Lifecycle

?> This broadcast event was released in v1.101.0, providing richer event data.

**Name:**

- Start: app.lifeup.pomodoro.start
- Pause: app.lifeup.pomodoro.pause (new in v1.101.0)
- Stop: app.lifeup.pomodoro.stop
- Complete: app.lifeup.pomodoro.complete

**Description:** When the Pomodoro timer starts, pauses, stops, or completes, the system sends corresponding broadcast events carrying task information, timing status, and other detailed data.

**Return value:**

| Parameter          | Meaning                       | Example        | Notes                                                      |
| ------------------ | ----------------------------- | -------------- | ---------------------------------------------------------- |
| task_id            | Task ID                       | 1              | Optional, only exists when Pomodoro is associated with a task |
| task_gid           | Task group ID                 | 1              | Optional, only exists when Pomodoro is associated with a task |
| name               | Task name                     | Study English  | Task name associated with Pomodoro or custom name         |
| service_type       | Service type                  | 0              | 0=focus, 1=short break, 2=long break                      |
| service_type_label | Service type label            | Focus          | Localized service type text                                |
| duration           | Total duration (milliseconds) | 1500000        | Total duration of focus or break                           |
| remaining          | Remaining duration (milliseconds) | 900000     | Current remaining duration                                 |
| elapsed            | Elapsed duration (milliseconds) | 600000       | Duration elapsed                                           |
| start              | Start time                    | 1639123456789  | Unix timestamp (milliseconds)                              |
| event_time         | Event trigger time            | 1639123456789  | Unix timestamp (milliseconds)                              |
| reason             | Stop reason                   | user           | Only for stop event, possible values: manual, cancel, complete, auto |

**Stop reason description:**

The `reason` parameter only exists in the `app.lifeup.pomodoro.stop` event, indicating the reason for the Pomodoro stop:

- `manual`: User manually stopped
- `cancel`: User canceled
- `complete`: Completed normally (Note: When completed, `app.lifeup.pomodoro.complete` event is also triggered)
- `auto`: Automatically stopped (e.g., task deleted)

### Positive Timer Lifecycle :id=broadcast_positive_timing

> [!NOTE]
> These events are for the positive timer feature, not the Pomodoro countdown events above. Before using them, make sure `Settings` → `Labs` → `Developer mode` → `Broadcast events` is enabled.

**Name:**

- Start: app.lifeup.timing.start
- Pause: app.lifeup.timing.pause
- Complete: app.lifeup.timing.complete
- Abandon: app.lifeup.timing.abandon

**Description:** When a positive timer starts, pauses, completes, or is abandoned manually, LifeUp sends the corresponding broadcast. `complete` means the session finished normally and was recorded. `abandon` means the current session was stopped or discarded manually.

**Return value:**

| Parameters | Meaning                        | Examples      | Notes                                            |
| ---------- | ------------------------------ | ------------- | ------------------------------------------------ |
| task_id    | Task ID                        | 1             | Optional, only present when the timer is linked to a task |
| name       | Task name                      | Study English | Linked task name or a custom timer name          |
| time       | Accumulated duration (ms)      | 600000        | Total elapsed duration of the current positive timer |
| start      | Start time                     | 1639123456789 | Unix timestamp (milliseconds)                    |
| end        | End time                       | 1639127056789 | Only present in `complete` / `abandon` events    |

---

## Integration

We very much welcome any form of integration from other developers.

> More details will be provided soon...

### Need more APIs?

The API functionality is currently only in one version iteration.

In the future, we will continue to add more APIs to meet more usage scenarios.

If you need more APIs, you can leave Issues on [Github](https://github.com/Ayagikei/LifeUp/issues/new/choose).

<br/>

### How to call

#### Android

##### Using the SDK

Please refer to the `core` module at: https://github.com/Ayagikei/LifeUp-SDK.

##### Without Using the SDK

```kotlin
    /**
    * Define a method to handle the uri
    */
    private fun call(context: Context, uriString: String){
        try {
            val intent = Intent(Intent.ACTION_VIEW).apply {
                data = Uri.parse(uriString)
            }
            context.startActivity(intent)
        }catch (e: Exception) {
            e.printStackTrace()
        }
    }

fun xxx() {
        ...
        // Then call it where appropriate
        call(context, "lifeup://api/toast?text=You+learned+to+call!&type=1&isLong=true")
        ...
    }
````

<br/>

#### Web page

If the webpage is called, whether it can be triggered depends on the browser. Regular browsers such as Quark, Chrome, and Edge are fine. But some other built-in browsers in the system may remind the user "whether to open Rensheng" every time it pops up.

If you are developing your own embedded WebView application, you must ensure that the WebView can handle the lifeup scheme.

To ensure a consistent experience, you can use the product link effect in `LifeUp` and check "Use built-in browser" to open it. But due to security settings, this way only supports HTTPS links (not HTTP)

**HTML**

Jump directly to the hyperlink

````htm
<a href="lifeup://api/toast?text=You learned to call!&type=1&isLong=true" target="_blank" rel="noopener">Click here to call</a>
````

**Javascript**

In fact, it is also called a hyperlink

````javascript
location.href='lifeup://api/reward?type=coin&content=consolation+prize&number=1'
````

<br/>

### Application/Web/Automation Developer

Let us know if you've developed anything related to LifeUp!

<br/>

### Any programming language/platform that supports the HTTP protocol

For details, please refer to https://github.com/Ayagikei/LifeUp-SDK and [LifeUp Cloud - HTTP APIs - Google Play](https://play.google.com/store/apps/details?id=net.lifeupapp.lifeup.http).
