<p align="center">
  <img src="images/logo.png" width="96" alt="Wujie iPhone group control icon">
</p>

<h1 align="center">Wujie: iPhone Group Control and Multi-Device Management</h1>

<p align="center">See and control many iPhones from one web page. No jailbreak, no Mac.</p>

<p align="center">
  <a href="https://iosqk.mixduo.cn/?utm_source=github&utm_medium=readme_en&utm_campaign=wujie"><b>Website</b></a> ·
  <a href="https://iosqk.mixduo.cn/signup?utm_source=github&utm_medium=readme_en&utm_campaign=wujie"><b>Sign up free</b></a> ·
  <a href="https://tgolmsk.github.io/wujie-iphone-group-control/en/">Product page</a> ·
  <a href="README.md">中文</a>
</p>

Wujie (无界) is an iPhone group control system for teams. Each iPhone gets a thumb-sized Wujie controller and the Wujie app. After scanning a QR code, the phone shows up in the web console, where you see its live screen and tap, swipe and type on it directly. You can also select a batch of phones and control them in sync, or hand the work to scripts, scheduled jobs and an AI agent.

It is built for phones a team manages together: test devices, customer-service phones, a team's own operations accounts and showroom demo devices. The console and app are currently in Chinese.

![Wujie web console device wall: live thumbnails, status, battery and groups of 8 iPhones](images/console-device-wall.webp)

Screenshots use demo data.

## Features

| Feature | What it does |
| --- | --- |
| Live screen and single-device control | The screen streams to the browser at 30 fps by default. Tap, swipe, long-press, type (including Chinese), plus shortcuts for Home, App Switcher, Lock, volume, screenshot and Search. A screen is only sent while someone has that phone open. |
| Device wall | Thumbnails, online status, battery and controller status for every phone on one page, filterable by group. |
| Sync control | Pick one phone as the leader; every tap, swipe and keystroke is replayed on the followers. Coordinates scale with the screen, so different models line up. Optional random delay per follower. |
| Batch actions | Select phones on the device wall to run a script, go Home or change groups in one go. |
| Scripts | Record actions or build them step by step: tap text, tap image, wait for a screen, conditions, loops, variables, sub-scripts. One script runs on a whole batch. |
| Jobs and schedules | Run a script on a batch with per-device results and step logs, export results, and schedule runs by interval or fixed times. |
| Screen recognition | Screenshots, image matching and OCR, so scripts can wait for a screen or branch on on-screen text. |
| AI agent | Describe a goal in one sentence and a vision model operates the phone step by step, with a screenshot and explanation for every step. Turn a successful run into a script. |
| Open API and MCP | HTTP API and webhooks for your own systems, and a built-in MCP server so Claude Code and similar tools can operate the phones. |
| Teams and roles | Admin, operator and read-only roles, an audit log, and a separate database per team. |
| Controller OTA | Update controller firmware from the console without unplugging anything. |
| Self-hosting | Run it on your own server and keep the data there. |

## Screenshots

![Single iPhone control page: live screen, quick actions, text input and script recording](images/console-device-control.webp)

![Batch action bar after selecting 4 iPhones on the device wall](images/console-batch-actions.webp)

![AI agent task details: goal, duration, token usage and every step's screenshot and explanation](images/console-ai-task.webp)

![Script editor: tap text, wait until a condition holds, shortcuts](images/console-script-editor.webp)

![MCP setup for Claude Code and Claude Desktop](images/console-mcp.webp)

![Wujie iPhone app: home, AI task history and avatar settings](images/app-screens.webp)

## How it connects

1. **Controller**: thumb-sized, one per iPhone. Pick it once on the app's pairing page; it reconnects automatically after that.
2. **App**: install Wujie on the iPhone and scan the QR code on the console's "Add device" page, or enter an 8-digit code.
3. **Console**: open a phone in the browser and start working. Select a batch and actions on one phone go to all of them.

Adding a phone takes about two minutes. No jailbreak, no system changes, no Mac, and the phone does not need a cable to the computer. The first time, tap "Allow" once on the phone so the console can see the screen.

## Limits

- Tested on iOS 27 only; earlier versions are not verified.
- The screen stops when the phone locks; after unlocking, tap "Allow" again on the phone.
- One controller per iPhone.
- Wujie only sees what is on screen; it cannot read other apps' internal data.

## Pricing

The free plan covers 3 phones and 3 scripts after you sign up on the website. More devices and features come with paid plans listed in the console.

## Acceptable use

Use Wujie only on phones you own or are authorized to manage: app testing, your own accounts' daily operations, customer service and showroom devices. Wujie does not offer CAPTCHA bypass, device identity spoofing or ways to evade platform risk controls, and accounts used that way will be suspended.

## Links

- Website, sign-up and contact: <https://iosqk.mixduo.cn/?utm_source=github&utm_medium=readme_en&utm_campaign=wujie>
- Privacy policy: <https://iosqk.mixduo.cn/privacy>
- The source code is not public. This repository only contains product information and screenshots.

© 2026 Wujie. All rights reserved.
