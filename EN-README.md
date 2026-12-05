<h1 align="center" style="font-weight: bold; font-size: 90px;">Ai Yinmei | One-Stop AI Live Streaming Platform</h1>

<p align="right" style="font-weight: bold; font-size: 1.5em">Developer: Winlone</p>
<p align="right" style="font-weight: bold; font-size: 1.5em">Bilibili: A Programmer's Retirement Life</p>
<p align="right" style="font-weight: bold; font-size: 1.5em">Technical QQ Group: 27831318</p>
<p align="right" style="font-weight: bold; font-size: 1.5em">Fan Welfare Group: 264534845</p>
<p align="right" style="font-weight: bold; font-size: 1.5em">Version: 3.0.0</p>
<p align="right" style="font-weight: bold; font-size: 1.5em"><img src="https://www.yinmei.vip/images/logo.png" width="200px"/></p>
<br/><br/><br/>

<p align="center"><img src="https://www.yinmei.vip/images/yinmei-cover.jpg" width="80%"/></p>

## Language
[[中文](https://github.com/worm128/AI-YinMei) | [EN](https://github.com/worm128/AI-YinMei/blob/master/EN-README.md) | [日本語](https://github.com/worm128/AI-YinMei/blob/master/JP-README.md)]

## Video Introduction  
[Desktop Pet, Voiceprint, Voice, QQ Bot](https://www.bilibili.com/video/BV1kh5TzLEv6/) | [Powerful 2.0 Admin Backend + RAG Knowledge Base + KAG Diffusion Thinking + Long-Term Memory + Intent Analysis](https://www.bilibili.com/video/BV1vFqjYBEK7) <br>
[MCP Plugins](https://www.bilibili.com/video/BV1FLuEztEGR) | [Compatible with All LLM APIs](https://www.bilibili.com/video/BV1NkktYTEkZ) | [Diffusion Thinking](https://www.bilibili.com/video/BV15iBuY9EZ7)

## Official Website
https://www.yinmei.vip/  

## Download the Software
[Docker Version](https://hub.docker.com/r/worm128/yinmei-core) | [Windows Version](https://pan.baidu.com/s/13x67Auyaw4KwcPsrTX49aQ?pwd=75u7) | [Linux Version](https://pan.baidu.com/s/13x67Auyaw4KwcPsrTX49aQ?pwd=75u7)

## Project Statement
**Open Source Version: 1.8.1**  
Note: This version is open-sourced on GitHub, but it does not include an admin backend UI.  
**Full Version: 3.0.0**  
Note: This version includes a complete admin backend UI, intent analysis, sentiment analysis, voice voiceprint recognition, diffusion thinking, points system, user system, and many other features. You can freely [watch the software](https://www.bilibili.com/video/BV17mfZBkEMR) in action. If you need the software, please [download it from the cloud drive](https://pan.baidu.com/s/13x67Auyaw4KwcPsrTX49aQ?pwd=75u7). The full version is not open-source.  

## Install from Source
### Frontend:  
The `admin` directory contains the TypeScript frontend scripts.  
```shell
pnpm install
```
Start:
```shell
pnpm dev
```
### Backend:  
In the outer root directory, `func`, `controller`, and `plugin` are Python code.  
Install:  
```shell
pip install -r requirements-all.txt
```
Start:  
```shell
Double-click start.bat  
```

## Project Download
**Ai YinMei integrated package download address:**  
Baidu Netdisk Group: Please add the group number in “Baidu Netdisk -> Messages”  
Baidu Netdisk Group No. 1: 930109408 (Full)  
Baidu Netdisk Group No. 2: 939447713 (Full)  
Baidu Netdisk Group No. 3: 945900295 (Full)  
Baidu Netdisk Group No. 4: 969208563  
Baidu Netdisk Group No. 5: 975062976  
Baidu Netdisk Group No. 6: 975962307  
**Quark:**  
Quark Group 1: 1231405830  
Quark Group 2: 428937868  
**Feature integrated package downloads:**  
Download path: Artificial Intelligence -> yinmei-all  
Analysis module: yinmei-analysis.zip  
Desktop Pet 2.0: yinmei-desktop-plus.zip  
GPT-SoVITS full series: GPT-SoVITS-v2pro-yinmei.zip  
BERT Voice: yinmei-Bert-VITS2-ui.zip  
CosyVoice2: yinmei-cosyvoice  
NSFW moderation: public-NSFW-y-distinguish.zip  
Drawing: stable-diffusion-webui.zip  
Live2D: VTube Studio Live2D character software.zip  
11 MCP plugins: mcp.zip  
AI models: thousands of GPT-SoVITS voice models, Bert-VITS2 voice models, Live2D character models: Live2d-model, OBS configuration.json  
**Ai YinMei Core [Version Iterations]:**  
Download path: Artificial Intelligence -> YinMei Core  
YinMei Development Documentation: Artificial Intelligence -> YinMei Development Documentation  

## Quick Configuration
> Once the following two configurations are done, you can start chatting immediately.

1. [Configure Chat](https://docs.yinmei.vip/#/yinmei-core?id=_2%E3%80%81%E9%80%9A%E7%94%A8ai%E8%81%8A%E5%A4%A9)  
2. [Configure Voice](https://docs.yinmei.vip/#/yinmei-core?id=%E4%B8%89%E3%80%81%E8%AF%AD%E9%9F%B3%E5%90%88%E6%88%90)  
3. [Start Conversing](https://docs.yinmei.vip/#/yinmei-core?id=_24-%E8%81%8A%E5%A4%A9%E5%AF%B9%E8%AF%9D)  

## Product Overview
General-purpose AI: supports aggregated live streaming, QQ bots, and desktop pets  
Lightweight AI, ready to use out of the box  
Multifunctional anime-style AI robot
- Rich basic features, already exceeding many third-party software products on the market. Features include: LLMs, full-streaming TTS, vision, speech recognition, voiceprint, VAD live detection, MCP, custom LLM tools, more than a dozen livestream plugins, aggregated bullet-screen comments from multiple platforms, and its own official website user manual.
- Optimized LLM tool workflow: can mount 100 LLM tools without lag; cloud LLM tool selection within 500 ms, local LLM tool selection within 200 ms.
- VAD live detection: powerful noise reduction and speaker-isolation features; AI will not misidentify sound sources even when speaking toward speakers.
- Full-streaming conversation: after full-streaming optimization, voice conversation response can reach 600 ms.
- Modified CosyVoice2: emotion fine-tuned model; the modified [cosyvoice2](https://hub.docker.com/r/worm128/yinmei-cosyvoice) greatly improves both speed and emotional expressiveness of synthesized speech, ranking top 5 in the Docker repository.
- Aggregated bullet-screen comments: supports Douyin, Bilibili, Kuaishou, Douyu, Huya, WeChat Live, YouTube Live, QQ bots, and other aggregated livestream comment sources.

## Feature Overview
- **Aggregated Bullet-Screen Comments:** Aggregates livestream comments, supporting 9 major sources: Bilibili Open Platform, napcat [QQ Bot], barragefly [Douyin, Huya, Kuaishou, Douyu], WeChat Live, YouTube Live, desktop pet, backend chat dialogues, etc.
- **Intent Analysis:** 10 ms response intent analysis; supports independently trained corpora to increase intent classification. Uses a multi-head attention mechanism that can simultaneously analyze intent classification and sentiment classification.
- **LLM Tools:** Supports MCP tools and custom coded tools. Tools include: camera observation, scheduled patrol, visual capability, image search, greeting operation, Wikipedia, TMDB movie ratings, browser manipulation, calculator, user points query, advanced search, chain-of-thought, product info query, stock tools, time zone conversion, random numbers, cooking guide, character outfit changes, character movement and rotation, video search and playback, voice synthesis on/off toggle, speaking speed adjustment, AI video, AI singing, AI drawing, search tool, and more—27 tools in total.
- **Lottery:** Divided into self-service lottery and streamer lottery. Self-service lottery lets users type the “抽奖” (lottery) comment to draw in real time; streamer lottery lets the streamer click the draw button to draw among all online users in the livestream room. Includes lottery prize lists, lottery records, etc.
- **Long-Term Memory:** Intelligently wakes memories from different time ranges based on time adverbs. Intelligently and selectively wakes memories without affecting the main process speed every time. Quantity and similarity can be configured.
- **Short-Term Memory:** LLM context memories stored in MongoDB database; all chat records are fully persisted.
- **Points:** Every user’s chatting, likes, gifts, and registration increase points. Singing, drawing, video playback, song switching, and lottery consume points. Points configuration plans are available.
- **Diffusion Thinking:** Uses the graph database Neo4j to build relationships between words. QQ group data can be exported for thinking-relationship training; analyzed graphs are displayed in Neo4j.
- **Chat:** Supports all OpenAI-compatible cloud service providers and local services; LLM compatibility coverage is 100%. LLM is streamed for high-performance conversations.
- **Voice:** Supports Alibaba Qwen3-Audio, CosyVoice3.5, local CosyVoice2, local Bert-VITS2, local GPT-SoVITS full series, edge-tts; OpenAI-compatible TTS supports 80% of TTS cloud providers on the market. CosyVoice2 has been modified and fine-tuned by the author for tone and emotion, accelerated with vLLM, stronger and faster than common speech synthesis. Voice is streamed for high-performance TTS. Supports Alibaba Bailian Qwen3-Audio and CosyVoice3.5 and other latest version speech synthesis, supports emotion tags + natural-language-controlled speech synthesis.
- **Vision:** Supports OpenAI-compatible data models and most cloud vision models.
- **Camera:** Supports multi-camera monitoring analysis.
- **Computer Control:** Supports the computer autonomously controlling keyboard and mouse based on screen analysis.
- **Livestream UI Plugins:** Supports 18 auxiliary livestream UI plugins.
- **Knowledge Base:** Currently uses FastGPT knowledge base capabilities for knowledge management and loading.
- **Singing:** Can cover songs in any language. Learning a song takes about 150–200 seconds. The singing model can be independently trained on timbre.
- **Drawing:** Supports downloading any drawing model from civitai.com for drawing.
- **Image Search:** Uses Baidu Search for image lookup.
- **Search:** Uses the search aggregation platform SearXNG, which includes Google, Bing, DuckDuckGo, Wikipedia, Startpage, Brave, and other search engines. Requires VPN/proxy access.
- **Character:** Supports self-developed YinMei desktop pet and VTube Studio [available on Steam or from this product’s cloud drive]. The YinMei desktop pet has a built-in microphone with powerful noise reduction, VAD, and AEC capabilities, plus a voiceprint system, ensuring real-time conversation is not falsely triggered.
- **Expressions:** Expression schemes can control character expressions; supports character expressions + sound effects + video playback, supports loop playback count and random playback, keyword-triggered expressions.
- **Video:** Can play any video in a local folder; subfolders are supported. Supports pulling and playing Bilibili videos.
- **NSFW:** Supports image NSFW detection; can filter illegal characters in comments, AI replies, and drawing prompts.
- **Translation:** Supports Alibaba Bailian platform translation, with 2 million free characters per month.
- **Other:** Supports idle-time tasks, room-entry welcome messages, smart installation of Docker services, server monitoring, and data statistics.

## Command Instructions
**1. Basic Commands:**  
1.1 Add "\" for example "\I'm chatting in the livestream room" — the AI will not reply to this user content.  

**2. Singing Function:**  
2.1 Type “唱歌 + song name”; YinMei will learn to sing based on the song name you entered. Of course, you can also type open-ended topics such as “YinMei, recommend the best anime song for me,” letting YinMei intelligently choose a song to perform.  
2.2 To skip a song, type the “切歌” command; it will skip the current song and sing the next one directly.  
2.3 Type “停止学歌”; YinMei will terminate the current song-learning process and move to the next song.  

**3. Drawing Function:**  
3.1 Type “画画 + image title”; YinMei will draw in real time based on your drawing prompt.  
3.2 Of course, you can also type open-ended topics such as “YinMei, draw me the ugliest little turtle egg,” letting YinMei intelligently output drawing prompts to create the image.  

**4. Video Function:**  
4.1 Type “视频 + video file name”; videos are as follows:  
书记舞 (Secretary Dance)、科目三 (Subject Three)、女团舞 (Girl Group Dance)、社会摇 (Social Shake)  
呱呱舞 (Croak Dance)、马保国 (Ma Baoguo)、二次元 (Anime)、涩涩 (Suggestive)  
蔡徐坤 (Cai Xukun)、江南 style (Gangnam Style)、Chipi、吟美 (YinMei)  
Typing just “视频” (video) triggers a random dance.  
4.2 To stop dancing, type “停止视频” (stop video).  

**5. Expression Function:**  
Type “表情 + name”; “表情 + 随机” is a random expression. Guess the expression yourself, such as “cry, laugh, stick out tongue,” etc.  

**6. Scene Switching Function:**  
6.1 Type “切换 + scene name”: pink room, shrine, coastal flower shop, flower house, morning room.  
6.2 The system intelligently determines the time and switches between morning/evening scenes.  

**7. Outfit Change Function:**  
Type “换装 + outfit name”: casual clothes, wings of love, youthful cat girl, glasses cat girl.  

**8. Image Search Function:**  
Type “搜图 + keyword” (image search + keyword).  

**9. News Search Function:**  
Type “搜索 + keyword” (search + keyword).  

## Technical Architecture
![Technical Architecture.png](https://www.yinmei.vip/images/吟美流程图2.4.1.png)
![Chat Async Flow.png](https://www.yinmei.vip/images/聊天异步流程.png)
![YinMei Tool Calling.png](https://www.yinmei.vip/images/吟美工具调用.png)
![Intent Analysis.png](https://www.yinmei.vip/images/意图分析.png)
![Streaming Voice.png](https://www.yinmei.vip/images/流式语音.png)
![Aggregated Bullet-Screen Comments.png](https://www.yinmei.vip/images/聚合弹幕.png)  

## Quick Start
**Download Package:**  
Download path: In the “YinMei Core” folder  
Application package: AI-YinMei-v3.0.0.zip  

**Startup Method:**  
Double-click “start.bat” or “yinmei-core-api.exe” to launch.  
![0.png](https://www.yinmei.vip/images/yinmei-core/0.png)  

**Startup Successful:** 
![0.png](https://www.yinmei.vip/images/comm/4.png)  

**Access Address:**  
http://127.0.0.1:13001  
![首页](https://i0.hdslb.com/bfs/mall/mall/e6/98/789e6754064598994a96b3d182edf4f7.png@.webp)  
![首页](https://i0.hdslb.com/bfs/mall/mall/19/79/28640e71550e2315893396d9b45a2db9.png@.webp)  
![首页](https://i0.hdslb.com/bfs/mall/mall/08/7d/116ee937d38ea93bebc85ec520f8a3ef.png@.webp)  
![首页](https://i0.hdslb.com/bfs/mall/mall/d8/22/e7c4c6e62677b9a9ee64656ceb1eea06.png@.webp)  
![首页](https://i0.hdslb.com/bfs/mall/mall/10/51/ec1d2e1538f3359273936efe2ec4a263.png@.webp)  
![首页](https://i0.hdslb.com/bfs/mall/mall/06/ab/03c84f7de312840c72136360bac72106.png@.webp)  
![首页](https://i0.hdslb.com/bfs/mall/mall/ce/9e/5c2b4a7c73c490b21e7be59f422b4996.png@.webp)  
