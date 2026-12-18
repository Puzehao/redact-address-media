# 地址打码、改字

在 Mac 的 Codex 里处理截图和录屏。给一句需求，Codex 会先判断是打码还是改字，补齐必要信息后再编辑。有地图时默认局部模糊地图标签。素材在本机处理。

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

- 「给这张截图的地址打码。」
- 「把截图里的地址改成『示例地点二楼』，尽量贴近原卡片。」
- 「把录屏里的细地址做柔和模糊，保留我标出的前缀。」

需要确认范围时，Codex 会给带红框和编号的预览。你可以直接说「1 号框往左一点」。如果希望保留某个地图标签，可以在需求里指出。交付前由另一位 agent 对照素材和要求独立复核。

新版视频处理会尽量只在目标区域计算模糊。需要试改字或检查移动时，Codex 可以先出一帧或几秒短片，试样通过后再导出全片。已安装旧版的同事可下载新版 ZIP，替换原技能文件夹。

当前验收范围为普通图片和视频。Live Photo 的相册回导在后续验证。工作流与验收细则见技能目录内的 `references/workflow.md`。
