# Awesome AI Media 中文版 [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> AI 视频制作与自媒体运营工具精选合集 — 涵盖一键生成、文生视频、多平台分发、字幕翻译等开源项目，每周更新。

[English](https://github.com/JuneYaooo/awesome-ai-media) | [中文](README.md)

![Stars](https://img.shields.io/github/stars/JuneYaooo/awesome-ai-media-cn?style=social)
![Last Commit](https://img.shields.io/github/last-commit/JuneYaooo/awesome-ai-media-cn)
![License](https://img.shields.io/badge/license-CC0--1.0-blue)
[![Contributions Welcome](https://img.shields.io/badge/contributions-welcome-brightgreen)](CONTRIBUTING.md)

## 目录

- [一键视频生成](#一键视频生成)
- [AI 文生视频模型](#ai-文生视频模型)
- [自媒体运营工具](#自媒体运营工具)
- [社媒爬虫与竞品分析](#社媒爬虫与竞品分析)
- [字幕与本地化](#字幕与本地化)
- [AI 短剧生成](#ai-短剧生成)
- [AI 视频分析与笔记](#ai-视频分析与笔记)
- [AI 数字人](#ai-数字人)
- [编程式视频制作](#编程式视频制作)
- [视频编辑库](#视频编辑库)
- [常见问题](#常见问题)

---

## 一键视频生成

| 项目 | Stars | 说明 |
|------|-------|------|
| [MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo) | ![](https://img.shields.io/github/stars/harry0703/MoneyPrinterTurbo?style=flat-square) | 一键 AI 短视频生成器 — 自动脚本、配音、字幕、剪辑，支持多种大模型 |
| [MoneyPrinter](https://github.com/FujiwaraChoki/MoneyPrinter) | ![](https://img.shields.io/github/stars/FujiwaraChoki/MoneyPrinter?style=flat-square) | 自动化 YouTube Shorts / TikTok 视频创建 |
| [ShortGPT](https://github.com/RayVentura/ShortGPT) | ![](https://img.shields.io/github/stars/RayVentura/ShortGPT?style=flat-square) | 短视频全流程自动化 AI 框架 |
| [RedditVideoMakerBot](https://github.com/elebumm/RedditVideoMakerBot) | ![](https://img.shields.io/github/stars/elebumm/RedditVideoMakerBot?style=flat-square) | Reddit 帖子自动转 TikTok/Shorts 风格解说视频 |
| [NarratoAI](https://github.com/linyqh/NarratoAI) | ![](https://img.shields.io/github/stars/linyqh/NarratoAI?style=flat-square) | AI 一键解说并剪辑视频 — 自动脚本、配音、成片 |
| [MoneyPrinterPlus](https://github.com/ddean2009/MoneyPrinterPlus) | ![](https://img.shields.io/github/stars/ddean2009/MoneyPrinterPlus?style=flat-square) | AI 一键批量生成各类短视频，支持多平台和多种大模型 |
| [Pixelle-Video](https://github.com/AIDC-AI/Pixelle-Video) | ![](https://img.shields.io/github/stars/AIDC-AI/Pixelle-Video?style=flat-square) | AI 全自动短视频引擎 — 端到端生成流水线 |
| [short-video-factory](https://github.com/YILS-LIN/short-video-factory) | ![](https://img.shields.io/github/stars/YILS-LIN/short-video-factory?style=flat-square) | 一键生成产品营销短视频 |
| [Video-Materials-AutoGEN-Workstation](https://github.com/Norsico/Video-Materials-AutoGEN-Workstation) | ![](https://img.shields.io/github/stars/Norsico/Video-Materials-AutoGEN-Workstation?style=flat-square) | 短视频生成工作站 — 自动素材搜集与合成 |
| [OpenMontage](https://github.com/calesthio/OpenMontage) | ![](https://img.shields.io/github/stars/calesthio/OpenMontage?style=flat-square) | 开源 Agent 视频生产系统 —— 从调研、脚本、素材生成到时间线剪辑和成片渲染，全流程自动化 |
| [Seedance 2.0 Web](https://github.com/wwwzhouhui/seedance2.0) | ![](https://img.shields.io/github/stars/wwwzhouhui/seedance2.0?style=flat-square) | 基于即梦 / CapCut Dreamina 的 AI 视频生成 Web 应用 —— 支持多图参考、双模型/多画幅/4-15 秒时长、Cookie 导入和 Docker 一键部署 |
| [AIGC-Claw](https://github.com/HITsz-TMG/AIGC-Claw) | ![](https://img.shields.io/github/stars/HITsz-TMG/AIGC-Claw?style=flat-square) | AI 导演式视频生成系统 —— 从一句想法自动拆解到剧本、角色/场景设计、分镜、参考图、视频生成和后期剪辑，支持 Web / 微信 / 飞书协作 |
| [CaroCut](https://github.com/bilibili/carocut) | ![](https://img.shields.io/github/stars/bilibili/carocut?style=flat-square) | B 站开源的多 Agent 视频制作系统，基于 OpenCode AI SDK 和 Remotion，将 PDF、图片、文本自动转成专业视频 |
| [CutDeck](https://github.com/Agions/CutDeck) | ![](https://img.shields.io/github/stars/Agions/CutDeck?style=flat-square) | 开源 AI 视频剪辑工具，自动从长视频拆出短爆款片段，支持多画幅导出、本地 Whisper 字幕和 Rust 渲染管线 |
| [MoneyPrinterAICreate](https://github.com/q1uki/MoneyPrinterAICreate) | ![](https://img.shields.io/github/stars/q1uki/MoneyPrinterAICreate?style=flat-square) | 基于 MoneyPrinterTurbo 的短视频生成增强版 —— 接入通义万相 Wan2.1 文/图生视频素材，支持分镜与提示词可编辑，自动拼接字幕、配音和配乐成片。 |
| [KaiyanAI / KaiyanTool](https://github.com/xiashao/KaiyanTool) | ![](https://img.shields.io/github/stars/xiashao/KaiyanTool?style=flat-square) | 面向影视创作者的一站式 AI 创作平台 —— 从剧本、分镜到图像/视频生成全流程打通，支持多模型、桌面端 Tauri 应用和较完整的工程化文档。 |
| [Voxplore](https://github.com/Agions/Voxplore) | ![](https://img.shields.io/github/stars/Agions/Voxplore?style=flat-square) | AI 第一人称视频解说工具 —— 批量上传素材后自动分组、抽取片段、生成配音和字幕，适合短剧、影视混剪和 vlog 叙事化改写。 |
| [AI Video Workstation / auto_video_maker](https://github.com/rancho-houyaohui/auto_video_maker) | ![](https://img.shields.io/github/stars/rancho-houyaohui/auto_video_maker?style=flat-square) | 本地大模型驱动的视频生产工作站 —— 自动拆分分镜、匹配素材、生成 TTS/音效/字幕，并提供 Web UI 做逐镜头精修与渲染。 |
| [VideoClaw](https://github.com/HITsz-TMG/VideoClaw) | ![](https://img.shields.io/github/stars/HITsz-TMG/VideoClaw?style=flat-square) | AI 全自动化视频生成员工 — 输入一句话创意，自动生成完整影片，覆盖剧本、分镜、素材、配音、剪辑全流程。支持 Web/微信/飞书协作。 |
| [daihuo-jianshou](https://github.com/witty-suckerpunch492/daihuo-jianshou) | ![](https://img.shields.io/github/stars/witty-suckerpunch492/daihuo-jianshou?style=flat-square) | AI 电商带货短视频自动生成 — 上传商品图，AI 生成脚本、素材并合成视频，适配抖音、快手、小红书。 |
| [ai-highlight-clip](https://github.com/toki-plus/ai-highlight-clip) | ![](https://img.shields.io/github/stars/toki-plus/ai-highlight-clip?style=flat-square) | AI 长视频高光剪辑工具 — 自动将课程/访谈/直播回放转为数十个爆款短视频，内置 Whisper 识别与大模型评分。 |
| [ai-mixed-cut](https://github.com/toki-plus/ai-mixed-cut) | ![](https://img.shields.io/github/stars/toki-plus/ai-mixed-cut?style=flat-square) | AI 内容再创作引擎 — "解构-重构"爆款视频模式，全自动生成高度原创短视频。 |
| [xiaoye-ai](https://github.com/capybara-zy/xiaoye-ai) | ![](https://img.shields.io/github/stars/capybara-zy/xiaoye-ai?style=flat-square) | 多模态 AI 内容创作平台，支持 Google Gemini、火山引擎 Seedream/Seedance 等模型进行图像和视频生成。 |
| [ai-video-workflow](https://github.com/toki-plus/ai-video-workflow) | ![](https://img.shields.io/github/stars/toki-plus/ai-video-workflow?style=flat-square) | 全自动 AI 原生视频生成工作流，集成文生图(LibLib)/图生视频(即梦)/文生音乐(即梦)和 AI 提示词生成(豆包)，一键创作 AIGC 短视频。 |
| [open-director](https://github.com/seme-org/open-director) | ![](https://img.shields.io/github/stars/seme-org/open-director?style=flat-square) | 开源 AI 视频工作室 — 从一句话到成片。支持创意模式（AI 导演全流程自动生成）和批量模式（批量生产短视频）。Open-source AI video studio. |
| [clipforge](https://github.com/xixihhhh/clipforge) | ![](https://img.shields.io/github/stars/xixihhhh/clipforge?style=flat-square) | ClipForge（原『带货剪手』/ daihuo-jianshou）：开源 AI 带货短视频神器——上传一张商品图，AI 自动提炼卖点 + 写种草脚本 + 锁定商品原图不变形 + 配画面/配音/字幕，一键产出抖音小店 / 快手 / 小红书 / TikTok Shop 卖货短视频。0 成本批量出片、开源无水印、本地自部署。也支持一句话主题成片。Open-source AI e-commerc... |
| [Shopro-AI](https://github.com/wyxpro/Shopro-AI) | ![](https://img.shields.io/github/stars/wyxpro/Shopro-AI?style=flat-square) | 一款专门解决抖音/TikTok/快手/小红书电商商家在短视频营销中“痛点”的 平台。通过「商品信息输入/URL 卖点提取 ➔ AI 智能脚本生成 ➔ 数字人选择与克隆 ➔ 多语言智能翻译 ➔ 分镜编辑 ➔ 素材混剪 ➔ 视频异步合成 ➔ 多平台一键发布」的完整Agent端到端闭环，帮助商家以极低成本快速产出高转化潜力的带货视频。 |
| [meiti-ai](https://github.com/zhuixin8/meiti-ai) | ![](https://img.shields.io/github/stars/zhuixin8/meiti-ai?style=flat-square) | ALQQ · AI 自媒体内容运营平台｜一次创作，图文/动态/视频 一键分发 20+ 平台（抖音/小红书/B站/快手/视频号/头条/百家号/公众号/知乎/微博等）。AI写文·去AI味·热点选题·定时自动发布·多账号矩阵。完全免费，桌面端+网页端。 |
| [vidknot](https://github.com/suonian/vidknot) | ![](https://img.shields.io/github/stars/suonian/vidknot?style=flat-square) | VidkNot（影音笔记舱）— 一键从 11+ 自媒体平台（YouTube、B站、抖音、小红书、快手、TikTok、Twitter/X、Instagram、视频号、微博、Vimeo）提取视频笔记：下载音频、双 ASR 交叉校验、LLM 生成结构化笔记，同步到 Obsidian/飞书/Notion/语雀。Video Knowledge, Knotted. |
| [multiplatform-downloader](https://github.com/Janusilver/multiplatform-downloader) | ![](https://img.shields.io/github/stars/Janusilver/multiplatform-downloader?style=flat-square) | 多平台无水印下载器：抖音 / 小红书 / 快手 / B站 / YouTube / X (Twitter) / Instagram 一键下载（Python + tkinter GUI；Windows 完整实测，Linux 命令行可用） |
| [xinli](https://github.com/zhuiguangAI/xinli) | ![](https://img.shields.io/github/stars/zhuiguangAI/xinli?style=flat-square) | AI爆款视频生成系统，抖音直播 无人直播 AI直播 AI直播语音回复，全网支持主流平台：Tiktok/抖音/快手/视频号 /小红书/拼多多/美团/淘宝等。特色功能：一键obs实时去重、音画同步、数字人服务等 |
| [article2media](https://github.com/threerocks/article2media) | ![](https://img.shields.io/github/stars/threerocks/article2media?style=flat-square) | 把一篇文章或一条视频（抖音、B 站、YouTube，先转逐字稿）一键做成小红书图文、杂志长图、公众号排版和 AI 配音口播短视频的开源 Claude Code / Codex Skill。21 套主题，自动验收，零 npm 依赖。 |

## AI 文生视频模型

| 项目 | Stars | 说明 |
|------|-------|------|
| [Open-Sora](https://github.com/hpcaitech/Open-Sora) | ![](https://img.shields.io/github/stars/hpcaitech/Open-Sora?style=flat-square) | 开源 Sora 复现 — 高质量文本生成视频 |
| [Wan2.1](https://github.com/Wan-Video/Wan2.1) | ![](https://img.shields.io/github/stars/Wan-Video/Wan2.1?style=flat-square) | 阿里开源视频生成套件 — 文/图生视频，1.3B-14B 参数，中英双语 |
| [FramePack](https://github.com/lllyasviel/FramePack) | ![](https://img.shields.io/github/stars/lllyasviel/FramePack?style=flat-square) | ControlNet 作者新作 — 固定显存生成任意长度视频，消费级显卡可跑 |
| [CogVideo](https://github.com/THUDM/CogVideo) | ![](https://img.shields.io/github/stars/THUDM/CogVideo?style=flat-square) | 清华文生视频扩散模型 — 2B/5B 参数版本 |
| [HunyuanVideo](https://github.com/Tencent/HunyuanVideo) | ![](https://img.shields.io/github/stars/Tencent/HunyuanVideo?style=flat-square) | 腾讯开源大规模视频生成模型 |
| [HunyuanVideo-1.5](https://github.com/Tencent-Hunyuan/HunyuanVideo-1.5) | ![](https://img.shields.io/github/stars/Tencent-Hunyuan/HunyuanVideo-1.5?style=flat-square) | 腾讯轻量级视频生成模型 —— 8.3B 参数、消费级显卡可跑，开源权重、训练/推理代码、ComfyUI 支持和中英提示词手册 |
| [AnimateDiff](https://github.com/guoyww/AnimateDiff) | ![](https://img.shields.io/github/stars/guoyww/AnimateDiff?style=flat-square) | 将个性化文生图模型转为视频动画 |
| [doubao-seedance-ttv-itv](https://github.com/wwwzhouhui/doubao-seedance-ttv-itv) | ![](https://img.shields.io/github/stars/wwwzhouhui/doubao-seedance-ttv-itv?style=flat-square) | 豆包 Seedance 1.5 Pro 视频生成工具，支持文生视频和图生视频，提供 Gradio Web UI 和 RESTful API。 |
| [daihuo-jianshou](https://github.com/xixihhhh/daihuo-jianshou) | ![](https://img.shields.io/github/stars/xixihhhh/daihuo-jianshou?style=flat-square) | AI 电商带货视频生成工具 — 上传商品图自动生成抖音/快手/小红书带货短视频，AI 脚本+生图+合成一条龙，支持 Seedance 2.0 / GPT Image 2 / Kling 3.0 / Veo 3 等模型。 |
| [video-clipforge](https://github.com/Johnson-Jia/video-clipforge) | ![](https://img.shields.io/github/stars/Johnson-Jia/video-clipforge?style=flat-square) | AI 驱动的短视频制作系统。给它一个想法，它帮你写稿、配音、做画面、出成片。9 阶段 DAG 管线 + 自进化评分，支持每日自动执行。基于 Claude Code + HyperFrames。 |
| [ShortDeck](https://github.com/chenwr727/ShortDeck) | ![](https://img.shields.io/github/stars/chenwr727/ShortDeck?style=flat-square) | 链接进，成片出：把文章变成可直接发布的 1080×1920 竖屏口播视频。AI 写稿、Edge 免费配音、自动匹配素材，剧本与素材/版式两处人工确认。Windows 免安装，内置 ffmpeg，无需 GPU。 | Turn any article URL into a publish-ready vertical video with AI script, free TTS, auto fo... |

## 自媒体运营工具

| 项目 | Stars | 可用性 | 说明 |
|------|-------|--------|------|
| [Postiz](https://github.com/gitroomhq/postiz-app) | ![](https://img.shields.io/github/stars/gitroomhq/postiz-app?style=flat-square) | ⚠️ 部分可用 | 开源社媒管理平台 — Buffer/Hootsuite 替代品，支持定时发布和 AI 内容生成 |
| [social-auto-upload](https://github.com/dreammis/social-auto-upload) | ![](https://img.shields.io/github/stars/dreammis/social-auto-upload?style=flat-square) | ✅ 直接可用 | 视频一键多平台分发 — 抖音/TikTok/B站/快手/小红书/视频号 |
| [matrix](https://github.com/kebenxiaoming/matrix) | ![](https://img.shields.io/github/stars/kebenxiaoming/matrix?style=flat-square) | ✅ 直接可用 | 基于 Playwright 的短视频矩阵分发脚本系统，可自动发布到抖音、视频号、小红书、快手等平台，并支持登录态与发布队列管理。 |
| [video-mover](https://github.com/toki-plus/video-mover) | ![](https://img.shields.io/github/stars/toki-plus/video-mover?style=flat-square) | ✅ 直接可用 | 全自动短视频搬运工具 — 支持多平台视频下载与发布 |
| [BrightBean Studio](https://github.com/brightbeanxyz/brightbean-studio) | ![](https://img.shields.io/github/stars/brightbeanxyz/brightbean-studio?style=flat-square) | ⚠️ 部分可用 | 自托管社媒管理平台 —— 面向创作者/代理机构，支持排期、审批、发布、分析和多工作区协作 |
| [YTB2BILI](https://github.com/difyz9/ytb2bili) | ![](https://img.shields.io/github/stars/difyz9/ytb2bili?style=flat-square) | ✅ 直接可用 | YouTube/TikTok 到 B 站的全自动搬运流水线 —— 下载、Whisper 字幕、AI 翻译、元数据生成、定时发布一条龙 |
| [PostBot](https://github.com/gitcoffee-os/postbot) | ![](https://img.shields.io/github/stars/gitcoffee-os/postbot?style=flat-square) | ✅ 直接可用 | 多平台内容同步分发工具 —— 文章、笔记、图片、视频、音频一键发布到主流中文和国际平台 |
| [Wechatsync](https://github.com/wechatsync/Wechatsync) | ![](https://img.shields.io/github/stars/wechatsync/Wechatsync?style=flat-square) | ✅ 直接可用 | 文章多平台同步助手 —— 支持公众号、知乎、掘金、CSDN、WordPress 等渠道的一次编辑、多端分发 |
| [biliup](https://github.com/biliup/biliup) | ![](https://img.shields.io/github/stars/biliup/biliup?style=flat-square) | ✅ 直接可用 | 直播录制与投稿自动化工具 —— 支持 B 站投稿、直播录制、视频下载和跨平台内容搬运 |
| [SyncCaster](https://github.com/RyanYipeng/SyncCaster) | ![](https://img.shields.io/github/stars/RyanYipeng/SyncCaster?style=flat-square) | ✅ 直接可用 | Chrome 多平台内容分发扩展 —— 采集或撰写文章后统一转 Markdown，并自动同步到知乎、掘金、CSDN、公众号等 |
| [AIWriteX](https://github.com/iniwap/AIWriteX) | ![](https://img.shields.io/github/stars/iniwap/AIWriteX?style=flat-square) | ✅ 直接可用 | 公众号多智能体内容生产平台 —— 热点聚合、选题、采集、去 AI 味改写、排版、配图与自动发布一体化，并支持小红书/百家号/抖音等多平台改写分发 |
| [SynapseAutomation](https://github.com/Laihiujin/SYNAPSEAUTOMATION) | ![](https://img.shields.io/github/stars/Laihiujin/SYNAPSEAUTOMATION?style=flat-square) | ✅ 直接可用 | AI 矩阵投放/分发中台 —— 多账号多素材多平台排期、发布、监控和数据回收闭环，覆盖抖音/小红书/快手/视频号/B 站 |
| [RedBox](https://github.com/Jamailar/RedBox) | ![](https://img.shields.io/github/stars/Jamailar/RedBox?style=flat-square) | ✅ 直接可用 | 面向小红书创作者的 AI 工作台 —— 支持内容采集入库、随机漫步选题、稿件管理、AI 生图/生视频、封面生成和 RedClaw 自动化执行 |
| [wechat-on-airflow](https://github.com/claude89757/wechat-on-airflow) | ![](https://img.shields.io/github/stars/claude89757/wechat-on-airflow?style=flat-square) | ✅ 直接可用 | 基于 Apache Airflow 的微信智能应用编排框架，支持个人微信 / 公众号 / 企业微信消息接入、AI 自动回复、知识库客服、图文与短视频生成等工作流。 |
| [Y2A-Auto](https://github.com/fqscfqj/Y2A-Auto) | ![](https://img.shields.io/github/stars/fqscfqj/Y2A-Auto?style=flat-square) | ✅ 直接可用 | YouTube 到 AcFun 和 Bilibili 自动化搬运工具，支持 AI 翻译、字幕生成、内容审核、智能监控。 |
| [MultiPost-Extension](https://github.com/leaperone/MultiPost-Extension) | ![](https://img.shields.io/github/stars/leaperone/MultiPost-Extension?style=flat-square) | ✅ 直接可用 | 浏览器扩展，一键发布内容到多个社媒平台，支持知乎、CSDN、掘金、公众号、小红书、抖音等多渠道同步分发。 |
| [liying_ai](https://github.com/liying-main/liying_ai) | ![](https://img.shields.io/github/stars/liying-main/liying_ai?style=flat-square) | ⚠️ 部分可用 | 厉影 AI 短视频智能体，深度融合云端算力调度、NLP、TTS、数字人驱动、视频剪辑与多平台分发能力，一键生成短视频。 |

## 社媒爬虫与竞品分析

| 项目 | Stars | 可用性 | 说明 |
|------|-------|--------|------|
| [MediaCrawler](https://github.com/NanmiCoder/MediaCrawler) | ![](https://img.shields.io/github/stars/NanmiCoder/MediaCrawler?style=flat-square) | ✅ 直接可用 | 小红书/抖音/快手/B站/微博爬虫 — 竞品分析利器 |
| [douyin](https://github.com/erma0/douyin) | ![](https://img.shields.io/github/stars/erma0/douyin?style=flat-square) | ✅ 直接可用 | 抖音开源爬虫与下载工具 —— 账号主页、话题、合集、作品、关注/粉丝等公开数据采集，提供 GUI / Web / CLI / REST API |
| [xhs](https://github.com/ReaJason/xhs) | ![](https://img.shields.io/github/stars/ReaJason/xhs?style=flat-square) | ✅ 直接可用 | 小红书 Web API 封装与爬取工具链 —— 适合做内容抓取、账号分析和数据采集 |
| [bilibili-comment-crawler](https://github.com/1dyer/bilibili-comment-crawler) | ![](https://img.shields.io/github/stars/1dyer/bilibili-comment-crawler?style=flat-square) | ✅ 直接可用 | B 站评论抓取工具 —— 支持一级评论、二级回复和 CSV 导出，适合舆情与选题分析 |
| [TikHub API Python SDK](https://github.com/TikHub/TikHub-API-Python-SDK) | ![](https://img.shields.io/github/stars/TikHub/TikHub-API-Python-SDK?style=flat-square) | ⚠️ 部分可用 | TikHub 官方 Python SDK，统一封装抖音、小红书、B站、微博、YouTube 等 16+ 平台数据接口，适合做选题分析、竞品监测、达人研究和 AI 训练数据采集。 |
| [videodl](https://github.com/CharlesPikachu/videodl) | ![](https://img.shields.io/github/stars/CharlesPikachu/videodl?style=flat-square) | Videodl: A lightweight video downloader written in pure python. (轻量级视频下载器，优先高清无水印，支持抖音，快手，小红书，B站，TikTok，YouTube，FIFA+，优酷，腾讯，爱奇艺，1905电影网，乐视，芒果，咪咕，PPTV，搜狐，Facebook，Twitter，新浪微博，今日头条，网易公开课，全民K歌，CCTV央视... |
| [parse-video](https://github.com/wujunwei928/parse-video) | ![](https://img.shields.io/github/stars/wujunwei928/parse-video?style=flat-square) | Golang短视频去水印：抖音,皮皮虾,火山,微视,最右,快手,全民小视频,皮皮搞笑,西瓜视频,虎牙,梨视频,acfun,好看视频... |
| [Beav](https://github.com/Jamailar/Beav) | ![](https://img.shields.io/github/stars/Jamailar/Beav?style=flat-square) | 小红书全域解决方案，开箱即用，一键安装，小红书AI工作台，自媒体素材库，AI写作+图片自动编排，小红书版OpenClaw、自媒体资产底座+AI工作台，支持小红书图文+小红书评论区下载、小红书AI创作、自媒体版WorkBuddy、小红书爬虫数据采集｜你桌面盒子里的AI小河狸🦫 |
| [Douyin_TikTok_Download_API](https://github.com/Evil0ctal/Douyin_TikTok_Download_API) | ![](https://img.shields.io/github/stars/Evil0ctal/Douyin_TikTok_Download_API?style=flat-square) | 🚀 Self-hosted TikTok & Douyin scraper and no-watermark video downloader — async REST API, MCP server, CLI and web console for posts, profiles, comments and playlists. Self-healing identity pool, Po... |
| [creatorhub](https://github.com/3441293738/creatorhub) | ![](https://img.shields.io/github/stars/3441293738/creatorhub?style=flat-square) | 多平台内容监控·采集·搬运 一个 Web 面板管起抖音 / 小红书 / 快手 / 视频号 / TikTok / 哔哩哔哩 / Instagram / 海外小红书(rednote) |
| [OpenMediaCrawl](https://github.com/Tommyapi/OpenMediaCrawl) | ![](https://img.shields.io/github/stars/Tommyapi/OpenMediaCrawl?style=flat-square) | MIT 开源可商用的自媒体批量采集：小红书/抖音/快手/B站/微博/TikTok/X 搜索、详情、博主、评论、二级评论、媒体下载、断点续爬、词云、Web UI。Node-only, built on catbus. |

## 字幕与本地化

| 项目 | Stars | 可用性 | 说明 |
|------|-------|--------|------|
| [VideoLingo](https://github.com/Huanshere/VideoLingo) | ![](https://img.shields.io/github/stars/Huanshere/VideoLingo?style=flat-square) | ✅ 直接可用 | 视频翻译一条龙 — Netflix 级字幕切分、AI 翻译、配音对齐 |
| [KrillinAI](https://github.com/krillinai/KrillinAI) | ![](https://img.shields.io/github/stars/krillinai/KrillinAI?style=flat-square) | ✅ 直接可用 | AI 视频翻译配音工具 — 多语言支持 |
| [PotPlayer_ChatGPT_Translate](https://github.com/Felix3322/PotPlayer_ChatGPT_Translate) | ![](https://img.shields.io/github/stars/Felix3322/PotPlayer_ChatGPT_Translate?style=flat-square) | ✅ 直接可用 | PotPlayer 实时字幕翻译插件 —— 接入 OpenAI 兼容接口，支持观看视频时即时翻译字幕 |
| [video-subtitle-remover](https://github.com/YaoFANGUK/video-subtitle-remover) | ![](https://img.shields.io/github/stars/YaoFANGUK/video-subtitle-remover?style=flat-square) | ✅ 直接可用 | AI 视频硬字幕去除 / 文本水印去除 |
| [faster-whisper](https://github.com/SYSTRAN/faster-whisper) | ![](https://img.shields.io/github/stars/SYSTRAN/faster-whisper?style=flat-square) | ✅ 直接可用 | Whisper 4x 加速版 — 自动生成字幕/文字稿 |
| [whisper.cpp](https://github.com/ggerganov/whisper.cpp) | ![](https://img.shields.io/github/stars/ggerganov/whisper.cpp?style=flat-square) | ✅ 直接可用 | C/C++ 高性能 Whisper — 支持 CPU 和 Apple Silicon 本地运行 |
| [VideoCaptioner](https://github.com/WEIFENG2333/VideoCaptioner) | ![](https://img.shields.io/github/stars/WEIFENG2333/VideoCaptioner?style=flat-square) | ✅ 直接可用 | 基于 LLM 的字幕工作台 —— 语音识别、断句优化、字幕校正、翻译、烧录，提供 GUI/CLI 和测试 |
| [Silhouette](https://github.com/xulihang/Silhouette) | ![](https://img.shields.io/github/stars/xulihang/Silhouette?style=flat-square) | ✅ 直接可用 | 面向音视频的计算机辅助翻译工具，集成 Whisper 识别、ChatGPT / DeepSeek 上下文翻译、波形级字幕校正、强制对齐和 SRT/TXT 导出，支持 Win/macOS/Linux。 |
| [Open-Lyrics](https://github.com/zh-plus/Open-Lyrics) | ![](https://img.shields.io/github/stars/zh-plus/Open-Lyrics?style=flat-square) | ✅ 直接可用 | Whisper + LLM 字幕流水线 —— 转录、翻译、润色为 `.lrc`，支持双语字幕、术语表、音频预处理和 PyPI 安装 |
| [MioSub](https://github.com/corvo007/MioSub) | ![](https://img.shields.io/github/stars/corvo007/MioSub?style=flat-square) | ✅ 直接可用 | 全自动字幕工作台：下载、转录、翻译、对齐、压制一条龙，支持音视频双场景、CTC 对齐、桌面应用和在线文档，适合字幕组与出海内容团队。 |
| [xiaoniu](https://github.com/agan-j/xiaoniu) | ![](https://img.shields.io/github/stars/agan-j/xiaoniu?style=flat-square) | ✅ 直接可用 | 小牛视频翻译 — 支持本地视频翻译、字幕翻译和 YouTube 视频翻译下载，集成 ASR 与多语言翻译，助力创作者高效完成视频本地化。 |
| [xiaohu-video-translate](https://github.com/xiaohuailabs/xiaohu-video-translate) | ![](https://img.shields.io/github/stars/xiaohuailabs/xiaohu-video-translate?style=flat-square) | ✅ 直接可用 | 小虎视频翻译 — 一句话将外语视频自动配上中文字幕。下载/转写/翻译/润色/烧录一条龙，全程本地运行，转写零 API 费用。 |
| [YouDub-webui](https://github.com/liuzhao1225/YouDub-webui) | ![](https://img.shields.io/github/stars/liuzhao1225/YouDub-webui?style=flat-square) | 开源 AI 视频本地化工具：自动完成 YouTube/Bilibili 视频下载、字幕识别与翻译、语音克隆配音、音轨混合和字幕压制。 |
| [hotclip](https://github.com/xixihhhh/hotclip) | ![](https://img.shields.io/github/stars/xixihhhh/hotclip?style=flat-square) | 免费开源的 AI 剪辑 / 直播切片工具:长视频、直播回放、播客一键切成爆款竖屏短视频——AI 找高光金句、自动加字幕、横屏转竖屏,本地运行无水印不上传 | Free open-source Opus Clip alternative, 100% local: AI clips long videos & livestream VODs into viral 9:16 shorts. No ... |
| [VideoHub](https://github.com/cacity/VideoHub) | ![](https://img.shields.io/github/stars/cacity/VideoHub?style=flat-square) | VideoHub 是一款本地化多平台视频处理与智能剪辑工具，支持 YouTube、抖音/TikTok、Instagram、Bilibili 和 Twitter/X，提供视频下载、Whisper 转写、字幕翻译与润色、多模型 AI 配音、影视解说、故事剪辑、音乐卡点及剧集批量处理，并可通过 Codex、Claude Code 等智能助手以自然语言完成完整工作流。 |
| [autoclip](https://github.com/zhouxiaoka/autoclip) | ![](https://img.shields.io/github/stars/zhouxiaoka/autoclip?style=flat-square) | AutoClip｜一个链接，一键出片。开源 AI 视频剪辑桌面工具，将播客、访谈、课程等长视频自动剪成短视频，生成字幕、封面和发布文案，适配抖音、小红书、TikTok、Reels 与 YouTube Shorts。Open-source AI video clipping & content repurposing. |
| [Clips Kitty](https://github.com/ColinGPT9/clips-studio) | ![](https://img.shields.io/github/stars/ColinGPT9/clips-studio?style=flat-square) | ✅ 直接可用 | 免费开源的本地 AI 切片工具（Windows）：把 Twitch、Kick、YouTube 直播回放或本地长视频切成带字幕的 9:16 竖屏短视频，AI 找高光、跟住说话人、写标题；用本地 Ollama 和 Whisper 在自己电脑上运行，不上传、无订阅。 |
| [2ByteASR](https://github.com/NOTBAD314/2ByteASR) | ![](https://img.shields.io/github/stars/NOTBAD314/2ByteASR?style=flat-square) | 兔白字幕：面向中文游戏实况的本地字幕识别与视频编辑工具，支持校对、说话人分轨与特效字幕。当前提供源码，暂无公开安装包。 |
| [StreamLingo](https://github.com/michael-chow-arch/StreamLingo) | ![](https://img.shields.io/github/stars/michael-chow-arch/StreamLingo?style=flat-square) | YouTube 直播实时 AI 翻译字幕，支持本地 Ollama，英中双向。首次配置，日常双击启动。AI captions for YouTube livestreams with local Ollama. English ↔ Chinese. Windows/NVIDIA preview; setup once, double-click to start. |
| [vibe-knowledge-video](https://github.com/xiazhuo123456789/vibe-knowledge-video) | ![](https://img.shields.io/github/stars/xiazhuo123456789/vibe-knowledge-video?style=flat-square) | Vibe知识大赏风格 AI 知识视频 Skill — 纯代码生成电影感知识短视频（无配音·双语字幕·合成BGM·历史文献再现），风格规范逆向自 8 条抖音爆款原片（1091 帧逐秒分析） |
| [ASMRTranslator-bin](https://github.com/wanasummer/ASMRTranslator-bin) | ![](https://img.shields.io/github/stars/wanasummer/ASMRTranslator-bin?style=flat-square) | 🎧 日文 ASMR / 同人音声 AI 翻译、中文字幕生成与中文配音工具（支持无字幕语音识别打轴、潜意识同传/同声配音、双轨时间轴音频编排与批量导出） | Japanese ASMR & Voice Drama AI Subtitle Translator and Chinese Dubbing Studio for Windows. |
| [jav-sub](https://github.com/jaykwok/jav-sub) | ![](https://img.shields.io/github/stars/jaykwok/jav-sub?style=flat-square) | 为日语视频一键生成日文、中文或双语 SRT 字幕。默认内置本地翻译（Hy-MT3-7B Q4 + CUDA llama.cpp）开箱即用，支持 Qwen3-ASR 识别、字词级时间轴对齐、OpenAI 兼容 API 与在线一键升级，适用于 Windows + NVIDIA 显卡。 |
| [SoloPup Subtitle Studio](https://github.com/OakcoderX/solopup-subtitle-studio) | ![](https://img.shields.io/github/stars/OakcoderX/solopup-subtitle-studio?style=flat-square) | ⚠️ 部分可用 | MIT 本地字幕审校，支持 SDH、中英逐屏对照、SRT/ITT 分轨导出；已有双 SRT 审校无需 AI 账号，云端处理可选且可能收费。macOS 已本地验证。 |
| [ASR Transcriber](https://github.com/Yang-YTY123/asr-transcriber) | ![](https://img.shields.io/github/stars/Yang-YTY123/asr-transcriber?style=flat-square) | ✅ 直接可用 | Windows 桌面离线转写：拖入音视频输出文本与 SRT，内置 Qwen3-ASR / faster-whisper 双引擎，中英双语界面。 |
| [DMRStudio](https://github.com/jiabenguiyin/DMRStudio) | ![](https://img.shields.io/github/stars/jiabenguiyin/DMRStudio?style=flat-square) | DMR Studio 1.1｜Windows 自动录播工具。多直播间监控、定时录制、按时长分段、弹幕渲染和 B 站分 P 投稿，附带本地字幕与剪辑工具。 |

## AI 短剧生成

| 项目 | Stars | 可用性 | 说明 |
|------|-------|--------|------|
| [huobao-drama](https://github.com/chatfire-AI/huobao-drama) | ![](https://img.shields.io/github/stars/chatfire-AI/huobao-drama?style=flat-square) | ✅ 直接可用 | 火宝短剧 — 一句话生成完整短剧 |
| [Toonflow-app](https://github.com/HBAI-Ltd/Toonflow-app) | ![](https://img.shields.io/github/stars/HBAI-Ltd/Toonflow-app?style=flat-square) | ✅ 直接可用 | AI 短剧漫剧生成工具 |
| [ArcReel](https://github.com/ArcReel/ArcReel) | ![](https://img.shields.io/github/stars/ArcReel/ArcReel?style=flat-square) | ⚠️ 部分可用 | 开源 AI 视频工作台 —— 从小说/创意到脚本、分镜、素材和短视频，全程由 Agent 编排 |
| [LocalMiniDrama](https://github.com/xuanyustudio/LocalMiniDrama) | ![](https://img.shields.io/github/stars/xuanyustudio/LocalMiniDrama?style=flat-square) | ✅ 直接可用 | 本地 AI 短剧/漫剧生成工具 —— 下载即用、数据不出本机、支持接入自有模型 API |
| [PlotCraft](https://github.com/Agions/PlotCraft) | ![](https://img.shields.io/github/stars/Agions/PlotCraft?style=flat-square) | ✅ 直接可用 | AI 驱动的视频脚本与短剧生产平台，支持小说 / 剧本 / 提示词导入、AI 分镜、角色一致性、唇形同步、批量渲染与一键导出，并提供 Web + Tauri 桌面端。 |
| [AI_novel](https://github.com/tyxben/AI_novel) | ![](https://img.shields.io/github/stars/tyxben/AI_novel?style=flat-square) | ✅ 直接可用 | 小说推文自动化平台 —— 将长篇小说一键转成适合抖音/小红书的有声短视频，支持 CLI / Web UI / MCP |
| [FastMovieAI](https://github.com/xhadmincn/FastMovieAI) | ![](https://img.shields.io/github/stars/xhadmincn/FastMovieAI?style=flat-square) | ✅ 直接可用 | 开源短剧/短视频创作平台 —— 前后端分离，覆盖脚本、素材、生成、支付和内容管理等完整链路 |
| [AI-NovelFlow](https://github.com/qzw881130/AI-NovelFlow) | ![](https://img.shields.io/github/stars/qzw881130/AI-NovelFlow?style=flat-square) | ✅ 直接可用 | 小说转视频平台，覆盖角色/场景/道具解析、分镜生成、配音与视频合成，并支持多语言界面与自定义 ComfyUI 工作流 |
| [huobao-drama-ai](https://github.com/dav-niu474/huobao-drama-ai) | ![](https://img.shields.io/github/stars/dav-niu474/huobao-drama-ai?style=flat-square) | ⚠️ 部分可用 | AI 短剧创作平台 — 从剧本到成片，一站式 AI 短剧制作工作台。支持 70+ 大模型、图片生成、视频生成(Seedance 2.0)、AI 配音。 |
| [AIYOU](https://github.com/yubowen123/AIYOU_open-ai-video-drama-generator) | ![](https://img.shields.io/github/stars/yubowen123/AIYOU_open-ai-video-drama-generator?style=flat-square) | ⚠️ 部分可用 | AIYOU — AI 短剧平台，36 天 VibeCoding 构建。自动化工作流：剧本创作 → 角色设计 → 分镜生成 → 视频合成 → 配音字幕，一站式 AI 短剧制作。 |
| [hongguo-downloader](https://github.com/parallelpan/hongguo-downloader) | ![](https://img.shields.io/github/stars/parallelpan/hongguo-downloader?style=flat-square) | 红果短剧下载工具：红果短剧 / 红果免费短剧 全集下载、批量下载与整剧打包 ZIP，粘贴分享链接即云端处理、按集取件，免安装网页版。Hongguo downloader — short drama downloader for cdrama & duanju: paste a link, fetch every episode online, pay per episode, no inst... |
| [scene-fab](https://github.com/Agions/scene-fab) | ![](https://img.shields.io/github/stars/Agions/scene-fab?style=flat-square) | ⚠️ 部分可用 | scene-fab — AI 影视解说创作工具，智能拆条、AI 解说生成、一键配音合成。自动识别精彩片段，生成解说文案并合成完整影视解说视频。 |

## AI 视频分析与笔记

| 项目 | Stars | 可用性 | 说明 |
|------|-------|--------|------|
| [BibiGPT-v1](https://github.com/JimmyLv/BibiGPT-v1) | ![](https://img.shields.io/github/stars/JimmyLv/BibiGPT-v1?style=flat-square) | ⚠️ 部分可用 | AI 视频一键总结 — 支持 B站、YouTube、播客等 |
| [BiliNote](https://github.com/JefferyHcool/BiliNote) | ![](https://img.shields.io/github/stars/JefferyHcool/BiliNote?style=flat-square) | ✅ 直接可用 | AI 视频笔记生成 — B站等平台视频自动提取笔记 |
| [AI-Media2Doc](https://github.com/hanshuaikang/AI-Media2Doc) | ![](https://img.shields.io/github/stars/hanshuaikang/AI-Media2Doc?style=flat-square) | ✅ 直接可用 | 一键把音视频转成小红书/公众号/知识笔记/思维导图/总结/字幕，并支持智能截图插图 |
| [Douyin-full-stack-summarizer](https://github.com/skepty2333/Douyin-full-stack-summarizer) | ![](https://img.shields.io/github/stars/skepty2333/Douyin-full-stack-summarizer?style=flat-square) | ✅ 直接可用 | 将抖音视频转化为结构化的深度学习笔记，并沉淀为可被 MCP 调用的 SQL 知识库，实现视频内容的结构化知识管理。 |
| [Knovum](https://github.com/madebyzan/knovum) | ![](https://img.shields.io/github/stars/madebyzan/knovum?style=flat-square) | ✅ 直接可用 | 桌面端的视频与录音整理工作空间，转写带时间戳并区分说话人，追问的回答能跳回原片那一刻，整理完直接产出带字幕的内容 |

## AI 数字人

| 项目 | Stars | 可用性 | 说明 |
|------|-------|--------|------|
| [aigcpanel](https://github.com/modstart-lib/aigcpanel) | ![](https://img.shields.io/github/stars/modstart-lib/aigcpanel?style=flat-square) | ✅ 直接可用 | AIGC 数字人系统 — AI 虚拟主播 / 数字分身 |

## 编程式视频制作

| 项目 | Stars | 说明 |
|------|-------|------|
| [Remotion](https://github.com/remotion-dev/remotion) | ![](https://img.shields.io/github/stars/remotion-dev/remotion?style=flat-square) | 用 React 写视频 — 支持服务端渲染和 AWS Lambda 批量生成 |
| [HyperFrames](https://github.com/heygen-com/hyperframes) | ![](https://img.shields.io/github/stars/heygen-com/hyperframes?style=flat-square) | 用 HTML、CSS 和 JS 动画写视频 — 在无头 Chrome 中逐帧渲染、FFmpeg 编码成 MP4，附带 CLI 和给 Claude Code、Codex 等编程 Agent 用的 Skills（Apache 2.0） |
| [repo-to-video](https://github.com/lingozhi/repo-to-video) | ![](https://img.shields.io/github/stars/lingozhi/repo-to-video?style=flat-square) | 零依赖 Python CLI 与 Agent Skill（MIT）— 从仓库 `README.md` 离线免费（`--dry-run`）生成 3×5 秒快切发布视频分镜 JSON，可选按秒调用云端出片并自动用 FFmpeg 合成 `<5 MB` 配音 `launch.mp4`，支持 Claude Code、Codex、Gemini CLI、Cursor |

## 视频编辑库

| 项目 | Stars | 说明 |
|------|-------|------|
| [MoviePy](https://github.com/Zulko/moviepy) | ![](https://img.shields.io/github/stars/Zulko/moviepy?style=flat-square) | Python 视频编辑库 — 剪切、合成、特效、文字叠加 |
| [ffmpeg-python](https://github.com/kkroening/ffmpeg-python) | ![](https://img.shields.io/github/stars/kkroening/ffmpeg-python?style=flat-square) | FFmpeg 的 Python 封装 — 视频/音频处理流水线 |
| [rea-video](https://github.com/JuneYaooo/rea-video) | ![](https://img.shields.io/github/stars/JuneYaooo/rea-video?style=flat-square) | 逆向一切视频：实拍口播、桌拍、AI 视频、3D、代码动效、混剪，逐镜拆出画面、花字、剪辑和声音是怎么做的，并给出复刻方案。Reverse-engineer any video, shot by shot. |
| [story-fab](https://github.com/Agions/story-fab) | ![](https://img.shields.io/github/stars/Agions/story-fab?style=flat-square) | 开源 AI 视频剪辑工具。长视频自动拆条为爆款短片段，支持 9:16/1:1/16:9 多格式导出，本地 Whisper 字幕，Rust 渲染管线，无需上传。 |

---

## 常见问题

### 最好的开源一键视频生成工具是什么？

**MoneyPrinterTurbo**（20k+ stars）是目前最流行、维护最活跃的方案。它覆盖完整流水线：LLM 生成脚本 → TTS 配音 → 字幕生成 → 素材搜索 → 视频合成。

### 最好的开源文生视频模型是什么？

研究级质量首推 **Wan2.1**（阿里，20k+ stars）和 **Open-Sora**（22k+ stars）。消费级显卡用户推荐 **FramePack**，支持固定显存生成任意长度视频。

### 如何实现视频多平台一键分发？

**social-auto-upload** 支持抖音、TikTok、B站、快手、小红书、视频号等主流平台的自动上传，自动填充标题、描述和标签。

---

## 贡献

欢迎贡献！请先阅读[贡献指南](CONTRIBUTING.md)。

## 许可证

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)
