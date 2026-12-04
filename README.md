# 观察者视频制作

面向中文解说视频的 Codex Skill，覆盖台词提取、台本改写、独立素材制作、审片和定稿交付。

## 安装到 Codex

克隆本仓库到项目的 `.agents/skills/` 目录。

```bash
git clone https://github.com/gf0067/observer-video-production.git .agents/skills/observer-video-production
```

如需在本机跨项目使用，将仓库目录放到用户目录下的 `.agents/skills/observer-video-production`。保留 `SKILL.md` 和 `references/` 的相对位置。安装后新开 Codex 会话调用。

## 调用示例

- 使用 `$observer-video-production` 从这段视频提取带时间码的台词，再整理成可直接录制的中文台本。
- 使用 `$observer-video-production` 审查本集成片，核对字幕、章节、封面和简介。
- 使用 `$observer-video-production` 整理已定稿的一集，并归档需保留的制作资料。

## 工作流程

1. 优先读取视频已有字幕，必要时转写音轨。逐字记录保留时间码，疑难处标记待核。
2. 按要求做忠实翻译或原创改写。录制稿独立成篇，来源与对照记录另存。
3. 使用独立获取或自行制作的素材，参考视频用于提取台词、核对信息和研究叙事。
4. 以实读旁白对齐画面、字幕、动效和章节，检查成片规格与发布文件。

定稿交付包括 `集数-影片名.mp4`（1080p）、`本集简介.txt` 和最终封面图片。工程、独立字幕及授权记录按需另行归档。

具体执行取决于当前环境可用的字幕读取、语音转写和视频工具。涉及成片规格检查时可使用 `ffprobe`。

## 文件

- [SKILL.md](SKILL.md) · 调用入口与执行流程
- [制作规范](references/production-rules.md) · 台本、素材、画面和交付规则
