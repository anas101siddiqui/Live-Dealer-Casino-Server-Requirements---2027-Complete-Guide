<!--
Suggested repo name : live-dealer-casino-server-requirements
Repo description    : Live dealer casino server requirements explained: streaming delay, encoding CPU, bandwidth math and 10 Gbps ports.
Suggested topics    : igaming, live-dealer, casino-hosting, dedicated-server, webrtc, video-streaming, 10gbps, server-hosting
Save this file as README.md so GitHub shows it on the repo home page.
-->
 
<div align="center">
 
# 🎰 Live Dealer Casino Server Requirements: Streaming, Encoding and 10 Gbps Ports Explained
 
**What your server needs so every live dealer table stays smooth. Streaming, encoding, bandwidth and ports, explained in simple words.**
 
![Guide](https://img.shields.io/badge/Guide-Live%20Dealer%20Servers-blue?style=for-the-badge)
![Port](https://img.shields.io/badge/Port-10%20Gbps-orange?style=for-the-badge)
![Location](https://img.shields.io/badge/Location-Amsterdam-success?style=for-the-badge)
![Plans](https://img.shields.io/badge/Plans%20From-%24822.99%2Fmo-informational?style=for-the-badge)
 
</div>
 
---
 
> [!TIP]
> **⚡ TL;DR**
>
> - 🎯 **Delay target:** Under 1 second from studio to player
> - 📡 **Protocol:** WebRTC for live tables. Standard HLS is too slow for betting windows
> - 🎞️ **Video quality:** 720p and 1080p are enough. Skip 4K
> - 🧮 **Bandwidth formula:** Gbps needed = viewers x Mbps / 1,000
> - 🔌 **Port size:** 1 Gbps serves about 330 viewers at 3 Mbps. 10 Gbps serves about 3,300. Keep 20 to 30 percent free
> - 💾 **Recordings:** 10 tables recorded at 4 Mbps create about 430 GB per day
> - 🖥️ **QloudHost 10 Gbps plans:** From $822.99/mo in Amsterdam, with unmetered bandwidth and free migration
 
---
 
## 📑 Table of Contents
 
- [🎰 Why Live Dealer Casinos Need a Dedicated Server (and Which Type)](#-why-live-dealer-casinos-need-a-dedicated-server-and-which-type)
- [🛤️ How a Live Dealer Stream Travels From Studio to Player](#-how-a-live-dealer-stream-travels-from-studio-to-player)
- [📡 Streaming Requirements: Latency, Protocols and Video Quality](#-streaming-requirements-latency-protocols-and-video-quality)
- [🧠 Encoding Requirements: CPU Cores, Adaptive Bitrate and Hardware](#-encoding-requirements-cpu-cores-adaptive-bitrate-and-hardware)
- [💾 Storage Requirements: Recordings, Game History and Databases](#-storage-requirements-recordings-game-history-and-databases)
- [🔌 Bandwidth and Port Speed: Why 10 Gbps Matters](#-bandwidth-and-port-speed-why-10-gbps-matters)
- [🌍 Network Quality and Server Location](#-network-quality-and-server-location)
- [🛡️ DDoS Protection and Uptime for Live Tables](#-ddos-protection-and-uptime-for-live-tables)
- [📐 Sample Server Sizing for Live Dealer Platforms](#-sample-server-sizing-for-live-dealer-platforms)
- [🚀 Why QloudHost for Live Dealer Casino Servers](#-why-qloudhost-for-live-dealer-casino-servers)
- [⚠️ 6 Common Mistakes Live Dealer Operators Make](#-6-common-mistakes-live-dealer-operators-make)
- [❓ Live Dealer Server FAQs](#-live-dealer-server-faqs)
- [🏁 Conclusion](#-conclusion)
 
---
 
It is Saturday night. A big football match has just ended, and 2,000 players jump into your live roulette tables at the same time.
 
The dealer spins the wheel. The ball drops into a number. But on your players' screens, the video freezes for four seconds.
 
Some players place bets after the ball has already landed. Others see a black screen and leave. A few send angry messages to your support team. Within minutes, your busiest hour becomes your worst hour.
 
### 🔥 This is what a weak server does to a live dealer casino.
 
Live dealer games look simple from the outside. A real dealer, a real table, and a video stream. But behind that stream sits a heavy technical setup, and one weak link can break the whole experience.
 
In this guide, we explain the server side in plain words. You will learn what streaming needs, how encoding works, how much bandwidth you really use, why a 10 Gbps port matters, and how to pick the right dedicated server for your live casino.
 
 
## 🎰 Why Live Dealer Casinos Need a Dedicated Server (and Which Type)
 
Live dealer games are the most demanding part of any online casino. Video never stops, players expect no delay, and one slow minute can cost real money.
 
That is why this workload belongs on a dedicated server, and why the type of server matters as much as the decision to use one.
 
First, let us look at how live dealer platforms work. There are two common models:
 
| 🧭 Model | 📖 What It Means |
|---|---|
| **🏢 Provider-hosted tables** | You connect to a live game studio through an integration. The studio sends the video. Your server runs the lobby, wallet, bets, player accounts and game history. Your video load is low. |
| **🎬 Your own studio** | You run your own tables with your own dealers. Your servers must receive the studio video, encode it into several qualities and send it to players. Your video load is very high. |
 
Many new operators start with the first model. Operators who want their own branded tables, or who run a studio for others, use the second model. This guide covers both, but the heavy requirements apply mostly to the second.
 
So why a dedicated server? Because a live table needs steady power at every second. On a VPS or shared cloud server, other customers use the same CPU and network. When they get busy, your video drops frames.
 
A dedicated server gives you the whole machine. No neighbours, no surprise slowdowns.
 
For live dealer games, the right type of server has:
 
- ✅ A **high core count CPU** for encoding and handling many players
- ✅ **ECC memory** to avoid memory errors that can corrupt bets and balances
- ✅ **NVMe storage** for fast databases and video recordings
- ✅ A **10 Gbps port with unmetered bandwidth** so video traffic does not hit a ceiling or a surprise bill
- ✅ **DDoS protection** and strong uptime, because live tables cannot stop
 
 
<div align="right"><a href="#-table-of-contents">⬆️ Back to top</a></div>
 
---
 
 
## 🛤️ How a Live Dealer Stream Travels From Studio to Player
 
Before we talk about requirements, it helps to see the full journey of one video frame. Each step adds a little delay, and your server touches several of them.
 
Here is the path in simple steps:
 
1. 🎥 **Capture:** Cameras in the studio film the dealer, the cards and the wheel.
2. 🗜️ **Studio encoding:** A hardware encoder compresses the video so it can travel over the internet.
3. 📥 **Ingest:** The compressed stream arrives at your streaming server.
4. 🔄 **Transcoding:** Your server creates several versions of the stream, for example high, medium and low quality.
5. 📤 **Delivery:** The server sends the right version to each player, based on their device and speed.
6. 📱 **Playback:** The player's phone or laptop shows the video, and bets are sent back to your game server.
 
Steps 3, 4 and 5 are where your server works hardest. If your CPU is too weak, step 4 falls behind. If your port is too small, step 5 gets stuck. Either way, players see lag.
 
 
<div align="right"><a href="#-table-of-contents">⬆️ Back to top</a></div>
 
---
 
 
## 📡 Streaming Requirements: Latency, Protocols and Video Quality
 
Live dealer games need very low delay. A normal video site can wait a few seconds before showing a video. A betting table cannot.
 
Think about it. If a player sees the ball landing five seconds late, the betting window has already closed on your game server. The player is confused, and trust drops.
 
> [!TIP]
> 🎯 Most iGaming streaming experts aim for **under one second** from the studio to the player. That target shapes every choice you make.
 
 
### 📡 Choosing a Streaming Protocol
 
The protocol is the method used to send video. Here is a simple comparison:
 
| 📡 Protocol | ⏱️ Typical Delay | 🎯 Good For |
|---|---|---|
| WebRTC | Under 1 second in good conditions | Live dealer tables, live betting |
| Low-latency HLS | A few seconds | Games where timing is less strict |
| Standard HLS | About 6 to 30 seconds | Normal video, not live betting |
 
WebRTC is popular for live casinos because it keeps delay very low. But it also needs more server power per viewer than normal video delivery, so your hardware must be ready for it.
 
 
### 🎞️ Choosing Video Quality
 
More quality means more bitrate, and more bitrate means more server and bandwidth load. Here are common rough numbers for each quality level:
 
| 🎞️ Quality | 📶 Typical Bitrate per Viewer |
|---|---|
| 1080p (Full HD) | 4 to 6 Mbps |
| 720p (HD) | 2 to 3.5 Mbps |
| 480p | 1 to 1.5 Mbps |
| 360p | 0.6 to 0.8 Mbps |
 
For most live dealer games, 720p and 1080p are enough. Streaming in 4K gives almost no visible gain on a phone screen, but it raises bitrate, delay and cost a lot. Skip it.
 
 
<div align="right"><a href="#-table-of-contents">⬆️ Back to top</a></div>
 
---
 
 
## 🧠 Encoding Requirements: CPU Cores, Adaptive Bitrate and Hardware
 
Encoding means turning raw video into a compressed stream. Transcoding means creating several copies of that stream at different qualities. Both use a lot of CPU power.
 
Why do you need several copies? Because your players are not the same. One player has fast fibre at home. Another is on a weak mobile signal on a train.
 
This method is called **adaptive bitrate streaming**, or ABR. The player automatically switches to the best quality it can handle, so the video does not freeze. Live casinos depend on it.
 
 
### 🧠 How Much CPU Do You Need?
 
The honest answer is that it depends on your software, your video settings and how many tables you run. But here are rough planning numbers:
 
- ✅ One 1080p stream encoded in software can use around 2 to 4 CPU cores.
- ✅ A ladder of four qualities for one table can use 8 or more cores.
- ✅ Ten tables with full ladders can need dozens of cores, before you add game logic and the database.
 
> [!NOTE]
> These are planning numbers, not promises. Always test your own encoder on the server before launch.
 
Many studios also use hardware encoders inside the studio. This reduces the work your server does, but your server still repackages and delivers every stream. So you still need a strong CPU.
 
 
### 🛡️ Why ECC Memory Matters
 
Live casinos move money. A single flipped bit in memory can, in rare cases, damage a bet record or a balance. ECC memory corrects these small errors before they cause harm.
 
For real-money platforms, ECC memory is a safe choice, not a luxury.
 
 
<div align="right"><a href="#-table-of-contents">⬆️ Back to top</a></div>
 
---
 
 
## 💾 Storage Requirements: Recordings, Game History and Databases
 
Live dealer tables create a lot of data. Many operators record every table for dispute checks and audits. Your retention rules depend on your license, so check with your regulator.
 
Recordings add up fast. Here is a simple example:
 
- 💾 A 4 Mbps recording uses about 1.8 GB per hour.
- 💾 That is about 43 GB per day for one table.
- 💾 Ten tables record about 430 GB per day.
- 💾 Keep 30 days, and you need around 13 TB.
 
This is why storage planning matters. A good setup uses **NVMe drives** for the database, game state and active streams, and **larger secondary drives** for recordings. Backups should go to a different location, not the same disk.
 
 
<div align="right"><a href="#-table-of-contents">⬆️ Back to top</a></div>
 
---
 
 
## 🔌 Bandwidth and Port Speed: Why 10 Gbps Matters
 
This is where many live casinos get surprised. Video uses far more bandwidth than normal casino pages.
 
Here is the simple formula to estimate your needs:
 
```text
Gbps needed = number of viewers x bitrate in Mbps / 1,000
```
 
For example, 1,000 viewers watching at 3 Mbps need about 3 Gbps. Look at this table for peak traffic when video is delivered directly from your server:
 
| 👥 Viewers at Peak | 📶 At 2 Mbps | 📶 At 3 Mbps | 📶 At 5 Mbps |
|---|---|---|---|
| 500 | 🟢 1 Gbps | 🟢 1.5 Gbps | 🟡 2.5 Gbps |
| 1,000 | 🟡 2 Gbps | 🟡 3 Gbps | 🟡 5 Gbps |
| 2,000 | 🟡 4 Gbps | 🟠 6 Gbps | 🔴 10 Gbps |
| 3,000 | 🟠 6 Gbps | 🟠 9 Gbps | 🔴 15 Gbps |
 
A 1 Gbps port can serve only about 330 viewers at 3 Mbps, even if everything is perfect. A 10 Gbps port can serve about 3,300.
 
> [!WARNING]
> Never plan to use 100 percent of a port. Keep 20 to 30 percent free for traffic spikes, retries and other services. In real life, that means a 10 Gbps port is a comfortable fit for roughly 2,500 viewers at 3 Mbps.
 
 
### 🌐 What About a CDN?
 
Many operators put a CDN or a streaming platform in front of their servers. This can reduce the load on your port. But for live video, CDN bills grow quickly, because you pay for every gigabyte.
 
An **unmetered 10 Gbps port** gives you a fixed monthly cost. That makes budgeting easier, especially during big events when your traffic doubles in a day.
 
 
<div align="right"><a href="#-table-of-contents">⬆️ Back to top</a></div>
 
---
 
 
## 🌍 Network Quality and Server Location
 
Port speed is only part of the story. The quality of the network matters just as much. Two things hurt live video the most: **jitter** (uneven delays) and **packet loss** (missing data).
 
A good data center has strong connections to many networks. That keeps paths short and stable.
 
Amsterdam is one of the best places for this. It is home to AMS-IX, one of the largest internet exchanges in the world. Here are typical round-trip times from Amsterdam to major player locations:
 
| 🌍 Player Location | ⏱️ Typical Latency from Amsterdam |
|---|---|
| London, United Kingdom | 5 to 10 ms |
| Frankfurt, Germany | 7 to 12 ms |
| Paris, France | 10 to 15 ms |
| Stockholm, Sweden | 20 to 30 ms |
| Madrid, Spain | 25 to 35 ms |
| New York, United States | 75 to 90 ms |
| Dubai, United Arab Emirates | 110 to 130 ms |
| Singapore | 150 to 170 ms |
 
These are typical numbers, and real results depend on the player's internet provider. For far away markets, you can keep game logic and wallets on your dedicated server and use a CDN for static files.
 
 
<div align="right"><a href="#-table-of-contents">⬆️ Back to top</a></div>
 
---
 
 
## 🛡️ DDoS Protection and Uptime for Live Tables
 
Live casinos are attractive targets. Attackers know that a few minutes of downtime during a busy event can cost an operator a lot.
 
Your server setup should include basic protection from the start. It should also have a plan for bigger attacks.
 
Here are the basics to cover:
 
- ✅ **Network-level protection** that filters common attacks before they reach your server
- ✅ **A firewall** that blocks everything except the ports you need
- ✅ **Rate limits** on login and bet requests
- ✅ **Monitoring and alerts** so you see problems before players do
- ✅ **A tested backup and recovery plan**
 
Uptime matters too. Live tables run all day and night. Choose a host with a clear uptime promise and 24/7 engineers, not just a ticket system that answers on Monday.
 
 
<div align="right"><a href="#-table-of-contents">⬆️ Back to top</a></div>
 
---
 
 
## 📐 Sample Server Sizing for Live Dealer Platforms
 
Every platform is different, so treat this table as a starting point and not a rule. It shows how needs grow with tables and viewers.
 
| 🧩 Setup | 🎲 Tables | 👥 Peak Viewers | 🧠 CPU | 💾 RAM | 🗄️ Storage | 🔌 Port |
|---|---|---|---|---|---|---|
| Provider-hosted live content | Any | Any | 8 to 16 fast cores | 64 to 128 GB | NVMe | 1 Gbps |
| Small own studio | 1 to 5 | Up to 300 | About 32 cores | 128 GB | NVMe + large secondary drive | 1 to 10 Gbps |
| Growing studio | 5 to 20 | 300 to 2,500 | 32 to 48 cores | 128 to 256 GB | NVMe + 10 TB or more | 10 Gbps |
| Large multi-studio | 20 or more | 2,500+ | 96 cores or several servers | 256 GB or more | NVMe + backup server | 10 Gbps, more than one server |
 
If you are unsure, start by testing your real encoder with real streams on one server. Measure CPU use, port use and delay. Then size up with confidence.
 
 
<div align="right"><a href="#-table-of-contents">⬆️ Back to top</a></div>
 
---
 
 
## 🚀 Why QloudHost for Live Dealer Casino Servers
 
> [!NOTE]
> **Disclosure:** this article is published by QloudHost.
 
QloudHost offers iGaming dedicated servers in Amsterdam built for exactly this kind of heavy video and transaction workload. You get the whole machine, a clear price list and real engineers behind it.
 
Here are the 10 Gbps plans that fit live dealer platforms best. Prices are monthly, and stock changes, so always check the live plan table.
 
| 🖥️ Server | 🧮 Memory | 🗄️ Storage | 🔌 Port | 💲 Price |
|---|---|---|---|---|
| AMD EPYC 9355P (32 cores) | 128 GB DDR5 ECC | NVMe 960 GB | 10 Gbps | $822.99/mo |
| Intel Xeon 6741P (48 cores) | 128 GB DDR5 ECC | NVMe 960 GB | 10 Gbps | $871.99/mo |
| AMD EPYC 9355P (32 cores) | 768 GB DDR5 ECC | NVMe 960 GB | 10 Gbps | $1,083.99/mo |
| AMD EPYC 9655P (96 cores) | 256 GB DDR5 ECC | NVMe 1.92 TB | 10 Gbps | $1,596.99/mo |
 
Every plan includes things that live casinos really need:
 
- ✅ **Single-tenant hardware:** No sharing, so video stays smooth at peak hours.
- ✅ **Unmetered bandwidth:** Fixed monthly price, even when traffic jumps.
- ✅ **Basic hardware-level DDoS protection:** Included on every server at no extra cost.
- ✅ **Full root and KVM access:** Install your own streaming stack, firewall and game platform. IPMI is available on request.
- ✅ **Dedicated IPv4 address:** A clean IP used only by your platform.
- ✅ **Zero setup fees and free migration:** The team helps you move your platform and database.
- ✅ **USDT and crypto payments:** You can also pay by card, PayPal or bank transfer.
- ✅ **24/7 engineers and 99.95% uptime:** Chat and ticket support at any hour.
 
> [!TIP]
> 🔧 Need more? You can ask for custom builds, including more RAM, larger drives (up to 16 TB primary and 56 TB secondary) and a backup manager up to 10 TB.
 
QloudHost also offers offshore streaming servers with 10 Gbps ports for video-first projects. You can compare all options on the [iGaming dedicated servers page](https://qloudhost.com/igaming-dedicated-servers) and the [streaming servers page](https://qloudhost.com/offshore-dedicated-servers/streaming-hosting).
 
> [!IMPORTANT]
> One honest note: QloudHost provides the server, not the license or the studio. You are responsible for your gaming license, game certification, player checks and your studio equipment. For bigger attacks than basic protection covers, talk to the team about your setup before launch.
 
 
<div align="right"><a href="#-table-of-contents">⬆️ Back to top</a></div>
 
---
 
 
## ⚠️ 6 Common Mistakes Live Dealer Operators Make
 
Most live casino problems come from a few repeated mistakes. Avoid these and you will save money and stress.
 
1. ❌ **Using a VPS for a live table.** Shared CPU and network cause dropped frames. Use a VPS for tests only.
2. ❌ **Planning for average traffic, not peak traffic.** Big matches and weekends can double your viewers in minutes.
3. ❌ **Choosing a metered port.** A big event can create a huge surprise bill.
4. ❌ **Skipping load tests.** Test your encoder and your port with real streams before real players arrive.
5. ❌ **Keeping recordings and backups on the same disk.** If that disk fails, you lose both.
6. ❌ **Ignoring monitoring.** If you only learn about lag from players, you are already late.
 
 
<div align="right"><a href="#-table-of-contents">⬆️ Back to top</a></div>
 
---
 
 
## ❓ Live Dealer Server FAQs
 
Here are quick answers to the questions operators ask most.
 
<details>
<summary><b>❓ 1. How much bandwidth does a live dealer table need?</b></summary>
 
<br>
 
It depends on how many players watch. Each viewer uses about 1 to 5 Mbps. Multiply viewers by bitrate and divide by 1,000 to get Gbps.
 
</details>
 
<details>
<summary><b>❓ 2. Do I need a 10 Gbps port for live dealer games?</b></summary>
 
<br>
 
If your own server delivers video to more than about 300 viewers at 3 Mbps, you will soon need it. If a game studio provider streams the video for you, 1 Gbps can be enough.
 
</details>
 
<details>
<summary><b>❓ 3. Can I run live dealer games on a VPS?</b></summary>
 
<br>
 
It is not a good idea for real-money tables. Shared resources can slow down at peak times, and live video punishes any slowdown. Use a VPS for testing only.
 
</details>
 
<details>
<summary><b>❓ 4. What latency should a live dealer stream have?</b></summary>
 
<br>
 
Aim for under one second from studio to player. WebRTC can reach this in good conditions. Standard HLS is usually too slow for betting windows.
 
</details>
 
<details>
<summary><b>❓ 5. Does QloudHost provide the live studio or a gaming license?</b></summary>
 
<br>
 
No. QloudHost provides the dedicated server and network. You handle your license, studio, game certification and player checks.
 
</details>
 
<details>
<summary><b>❓ 6. Which QloudHost plan should I start with?</b></summary>
 
<br>
 
For a small own studio, the AMD EPYC 9355P with a 10 Gbps port is a strong start. For large setups, the 96-core AMD EPYC 9655P gives more room. The team can help size it.
 
</details>
 
<details>
<summary><b>❓ 7. Is DDoS protection included?</b></summary>
 
<br>
 
Yes. Every dedicated server includes basic hardware-level DDoS protection. If your platform may face large or targeted attacks, ask the team about your setup before launch.
 
</details>
 
 
<div align="right"><a href="#-table-of-contents">⬆️ Back to top</a></div>
 
---
 
 
## 🏁 Conclusion
 
A live dealer casino is only as good as the server behind the video. Players do not think about encoders and ports. They only notice when the video is smooth, or when it is not.
 
To recap: aim for sub-second delay, give your encoder enough CPU cores, use ECC memory and NVMe storage, plan storage for recordings, and size your port with the simple Gbps formula. For anything beyond a small setup, a 10 Gbps unmetered port is the safe choice.
 
QloudHost makes this easier with Amsterdam dedicated servers, 10 Gbps plans from $822.99 per month, zero setup fees, free migration and 24/7 support. It is a strong base for a live dealer platform that has to stay online every minute.
 
> [!IMPORTANT]
> 🏁 **Bottom line:** A live dealer casino is only as good as the server behind the video. Pick hardware that keeps every table smooth.
 
> 🚀 **Ready to build your live casino on solid hardware?** Visit [**qloudhost.com/igaming-dedicated-servers**](https://qloudhost.com/igaming-dedicated-servers), pick your server and go live with confidence.
 
<div align="center">
 
⭐ **Found this guide useful? Star the repo and share it with someone building a live casino.**
 
🌐 Published by [QloudHost](https://qloudhost.com/) | Dedicated servers in Amsterdam
 
</div>
 
 
