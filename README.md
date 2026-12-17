# 地址打码、改字

在 Mac 的 Codex 里处理截图和录屏。可以遮挡卡片地址，尽量按原卡片样式替换文字，或对指定的地图标签做局部模糊。素材在本机处理。

## 安装

1. 点击 **[下载技能 ZIP](https://github.com/Puzehao/redact-address-media/raw/refs/heads/main/redact-address-media.zip)**，解压后找到包含 `SKILL.md` 的 `redact-address-media` 文件夹。
2. 把这个文件夹放进 `~/.agents/skills/`。最终应能找到 `~/.agents/skills/redact-address-media/SKILL.md`。如果 Codex 的技能列表里暂时没有出现，重启 Codex。 [Codex 技能目录](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)
3. 准备 Python 3、Pillow 10.1 或更新版本，以及带 `boxblur` 的 FFmpeg。使用 Homebrew 时，可运行 `brew install ffmpeg`。 [FFmpeg 的 Homebrew 安装页](https://formulae.brew.sh/formula/ffmpeg)

如果使用独立的 Python 环境，在放素材的任务目录执行下面两行。发给 Codex 的任务里注明「使用 `.venv/bin/python`」。

```sh
python3 -m venv .venv
.venv/bin/python -m pip install 'Pillow>=10.1'
```

## 使用示例

在 Codex 输入 `$redact-address-media`，附上素材和要求。

- 「截图里只给卡片地址打码。」
- 「把截图里的地址改成『示例地点二楼』，尽量贴近原卡片。」
- 「录屏里的卡片细地址和指定地图标签都做局部柔和模糊，保留我标出的前缀和图标。」

需要确认范围时，Codex 会给带红框和编号的预览。你可以直接说「1 号框往左一点」。交付前由另一位 agent 对照素材和要求独立复核。

当前验收范围为普通图片和视频。Live Photo 的相册回导在后续验证。 工作流与验收细则见技能目录内的 `references/workflow.md`。
