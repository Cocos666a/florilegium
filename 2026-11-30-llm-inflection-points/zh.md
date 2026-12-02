---
slug: "llm-inflection-points"
zh_title: "LLM 三个拐点：12 个月内编码智能体能力跃迁"
source_url: "https://simonwillison.net/2026/Nov/24/llm-inflection-points/"
source_title: "Three LLM inflection points in twelve months"
author: "Simon Willison"
fetched_at: "2026-11-30T21:45:05+08:00"
translated_at: "2026-12-02T11:01:15+08:00"
model: "deepseek-v4.1-flash"
zh_chars: 3608
---

# LLM 三个拐点：12 个月内编码智能体能力跃迁

## 三个拐点：从「能写代码」到「能自己推进」

几周前，我在 AI Engineer Code Summit 做了一场主题演讲，整场演讲围绕一个判断展开：在过去 12 个月里，大语言模型（LLM）和编码智能体（coding agent）的能力出现了 3 个显著的拐点（inflection point）。

演讲视频在这里。这篇文章里，我把「拐点」这条主线单独抽出来，再往下深挖一层。

先给一张时间线，后面几节分别展开：

| 时间 | 模型与事件 | 拐点表现 |
| --- | --- | --- |
| 2025 年 11 月 | Claude Opus 4.5；GPT-5.1 Instant、GPT-5.1 Thinking、GPT-5.1-Codex、GPT-5.1-Codex-Max | 编码智能体的默认结果基本就是对的，可以交给它做日常工作 |
| 6/7 月 | Claude Fable 5（「脱敏版」Mythos）、Opus 5.5、GPT-6 Astra、Gemini 4 Neon | 「Fable 级模型」：给一个目标、给对的工具，它自己往下推进 |
| 9/10 月 | Opus 5.5（9 月 22 日发布）、GPT-5.6 Sol、GPT-6 Astra、Gemini 4 系列 | 3D 建模与游戏开发，第一次有模型看起来「懂好玩」 |

## 2025 年 11 月：默认输出终于基本正确

今天是 2026 年 11 月 24 日，正好是 Claude Opus 4.5 发布一周年。事后回看，这是一个影响深远的模型。

在 Opus 4.5 的发布公告里，Anthropic 说：

> 测试者注意到，Claude Opus 4.5 能自己处理模糊地带、自己权衡取舍，不需要人一路扶着走。他们告诉我们，把一个复杂的、跨多个系统的 bug 丢给 Opus 4.5，它能自己找出修法。他们还说，几周前对 Sonnet 4.5 来说几乎不可能完成的任务，现在已经够得着了。

这段话站住了。

那时候 Claude Code 才 9 个月大——它是在 2025 年 2 月 24 日随 Claude 3.7 Sonnet 一起推出的。

在我用 Claude Code 的体验里，Opus 4.5 是第一个「默认结果一般就是对的」模型。在那之前我没把 Claude Code 当日常主力工具用，因为它不够可靠——我得频繁纠正它，纠正到它不像一个明确的加速器。

新的 Opus 改变了这一点。我日常遇到的大部分编码问题，Opus 都会把它们做对。它明显比我自己慢慢啃这些问题要快。

同样是 11 月，OpenAI 发布了 GPT-5.1 Instant、GPT-5.1 Thinking、GPT-5.1-Codex 和 GPT-5.1-Codex-Max。它们对自家 Codex 编码智能体产生了类似的效果：在我很多编码任务上，它变得可靠、可用了。

时间点也很凑巧，因为紧接着就是 12 月的假期。很多人——包括我自己——在 12 月里折腾这些新工具，看看它们到底能干什么。到 1 月，我们已经准备好拿它们干真正的工作了。

## 6/7 月的 Fable 级模型

我们第一次听到 Claude Fable 的风声是在 4 月，当时 Anthropic 公布了 Claude Mythos，并说它「太危险」而不能发布，原因是它在网络安全方面的能力提升了。Mythos 不只能找出安全漏洞，它还能想出怎么利用这些漏洞。

到 6 月，我们亲眼看到了这个模型有多强：Claude Fable 5 发布——它是被「拔了牙」的 Mythos，能解决大多数问题，但会主动阻止你拿它做安全相关的工作。

风光了 3 天之后……美国政府把它从我们手里拿走了。Fable 5 被纳入出口管制（export controls），实际上等于禁掉了这个模型。直到 7 月 1 日我们才重新拿回它。

对我来说，Fable 是一个拐点，因为它让我们认识了现在我称之为 **Fable 级模型（Fable class models）** 的那一类模型。我对这类模型的定义是：（原文此处并未列出具体定义条目。）

6 月我写过，Claude Fable 有一种不知疲倦的主动性：我让它帮我修 Safari 里的一个显示故障，它自己搭起了一套 `pyobjc-framework-Quartz` 截图机制，还起了一个允许跨域（CORS）的 localhost 日志服务器来帮着定位这个 bug。

Fable 级模型能力的另一个更近的例子，是我几周前做的「神秘哔声定位器」。我把 Opus 5.5 和随后的 Fable 5.2 接到一个堆满箱子的房间里的 5 个 WebAudio 麦克风上，它能把一个烦人的神秘哔声定位到大约 40cm 的误差范围内。

给它一个目标，给它对的工具，然后看它自己干活。

目前我会把 Claude Fable 5、5.1、5.2 和 Claude Opus 5.5 归为 Fable 级（我把 Opus 5.5 看成「便宜版 Fable」）。GPT-6 Astra 在我这里也达到了这个水平，新的 Gemini 4 Neon 我觉得可能也算。

这些现在构成了我对前沿模型（frontier model）的基线预期。

【译者注】原文提到的出口管制、模型被下架 3 天等情况属于美国监管环境；国内开发者在模型可用性、API 接入与付费方式上与原文语境不同，实际能否调用需以各厂商的区域政策为准。

## 9/10 月：3D 建模与「好玩」

过去短短 4 个月里，前沿 LLM 身上发生了一件有意思的事：它们在 3D 建模上变得真的很强。给它们配上 Blender，或者让它们写 Three.js 代码，它们几乎能给你做出任何你想要的、可信的模型。

我最早是在 Claude Fable 5 上注意到这一点，但真正上量是在 Opus 5.5、GPT-5.6 Sol、GPT-6 Astra，以及最近的 Gemini 4 系列上。比如这是 Gemini 4 Neon 对下面这条提示词的尝试：

```
Make a three js animation where yonkers stands up as a big mech
(cool stand up motion) and stomps around manhattan and queens and Brooklyn,
use openstreetmap mapping data
```

如果你想用视觉 LLM 做机器人，3D 空间感知是关键的。我不知道 3D 建模能力是各家实验室专注机器人带来的副产品，还是反过来。

回到 8 月，我试过让 Fable 5 给我做一个浣熊盗窃题材的游戏。它有 3D 画面，看着像游戏，但玩起来很差。GPT-5.6 Sol Ultra 做得好得多，但游戏本身在玩过最初 90 秒之后依然相当乏味。

我当时有点松了口气：设计一个「好玩」的游戏，看起来仍然是人类独有的活儿。我甚至在 9 月的一场演讲里用了这个例子，来安慰大家说我们人类还有位置。

然后我试着对 Claude Opus 5.5 说：「这个游戏还不够好玩，让它好玩得多（a LOT more fun）。」它做到了。我的 Battledrones——一个《命令与征服》风格的即时战略游戏——一夜之间从无聊变得相当好玩，因为 Opus 花了 12 个小时试玩新特性、重新平衡玩法。

Opus 5.5 是我用过的第一个看起来「懂好玩」的模型。此后我做了好几个小游戏项目，像「认真想想怎么让它既好玩又好看」这样的提示词，产出的结果能让我投入相当长的时间。

它在 3D 建模上也不错。这是我 Battledrones 里的「Goliath」机甲，在模型查看器调试工具里的样子。

Opus 5.5 于 2026 年 9 月 22 日发布。那之后我去了两场不同的会议，都有人给我看他们正在做的游戏项目，那些东西真的像是正经的、值得玩的游戏。

独立游戏圈已经因为 AI 辅助编程陷入了一场彻底的文化战争。很多人把 GTA VI 称为「最后一个前生成式 AI 时代的大作」。

在我看来，这又是一个拐点。

## Fable 5.2 算不算第四个拐点？

我还在琢磨，Fable 5.2 到底代表一个新的拐点，还是只是又一次渐进式改进。

我现在用这个模型完成的事情多到离谱。

它的品味似乎和我的几乎完全一致。我这些年一直在想（或者在拖着没做）的各种棘手问题，最近被我一口气清掉了一大批。Datasette 1.0a42、1.0a43、1.0a44 的发布说明，加上 LLM 0.37、0.37.1、0.37.2、0.37.3 和 0.38——全部发生在最近 3 周之内——背后是一大批修复、特性和改进。

如果这确实算一个拐点，关键特征似乎是：只要你能想象出一段软件、并且把它清楚地描述出来，Fable 就能把它做出来。这话说出来有点疯，但它符合我过去几周的体验。

过去一年，软件开发已经变得面目全非。我想我再也不会回到大部分代码靠手敲的状态了。

原文：Three LLM inflection points in twelve months — Simon Willison，https://simonwillison.net/2026/Nov/24/llm-inflection-points/。本文为中文整理翻译，版权归原作者，转载请注明出处。

更多 AI 订阅与工具链的中文整理，我放在 github.com/Cocos666a/chatgpt-plus-daichong 的文档目录里。
