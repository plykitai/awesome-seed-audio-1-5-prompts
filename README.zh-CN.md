# ByteDance Seed Audio 1.5 精选提示词与实战工作流

[English](README.md) | [简体中文](README.zh-CN.md)

Seed Audio 1.5 已登记文生音频与分轨，实调和扣费待验，视频配音与翻译未接入。

- **在 Plykit 在线体验 ByteDance Seed Audio 1.5**：https://plykit.ai/zh/seed-audio-1-5?utm_source=github&utm_medium=readme&utm_campaign=wave2_model_repo
- **Plykit 当前开放模式**：`text-to-audio, stem-separation`
- **积分与计费说明**：配置参考：文生音频每500字符40积分，音轨分离每开始一分钟28积分。具体参数组合与报价请以工作区实时显示为准；技术或安全审核失败自动 100% 退回积分。

> 提示：在 iOS 应用内浏览器（WebView）中打开时，请切换至 Safari / Chrome 或使用邮箱验证码登录。

## 已验证提示词索引（共 4 条）

| ID | 提示词标题 | 模式 | 文件 |
|---|---|---|---|
| `station-dialogue` | 雨中双人对白 | `quick-start` | [查看提示词](prompts/station-dialogue.md) |
| `cafe-order` | 安排环境声顺序 | `quick-start` | [查看提示词](prompts/cafe-order.md) |
| `museum-guide` | 设计旁白对照 | `quick-start` | [查看提示词](prompts/museum-guide.md) |
| `vocal-snare` | 指定分离目标 | `quick-start` | [查看提示词](prompts/vocal-snare.md) |

## Agent Skill

面向 AI 助手的精简规格与边界说明见 [`skills/seed-audio-1-5/SKILL.md`](skills/seed-audio-1-5/SKILL.md)。

## 能力边界与独立声明

两种音频模式均已登记，未在当前页开放可执行。本页未接入视频上传、配音、翻译、字幕导出或口型修改，实测试听样本待补充。

Plykit 为独立多模型在线调用平台，与 ByteDance 无隶属或官方背书关系。如有反馈或署名沟通，请联系 `hello@plykit.ai`。
