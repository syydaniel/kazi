# 卡字（kazi）

<!-- series:head 由 syydaniel/skills 生成，请到那边改 -->
<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/syydaniel/syydaniel/main/assets/banner/kazi-dark.svg"><img src="https://raw.githubusercontent.com/syydaniel/syydaniel/main/assets/banner/kazi-light.svg" width="100%" alt="卡字：旁白念到哪个字，动画就动到哪"></picture>
<!-- /series:head -->

旁白念到哪个字，动画就在那个字上动。

[English](README.en.md)

[![同一句旁白，不装和装上卡字的画面对比](.github/preview.jpg)](https://www.bilibili.com/video/BV1PT4q67EbX/)

上面两张是不装的，下面两张是装上的，旁白是同一句。

写动画代码的 AI 听不到声音，「变大」是第几秒念的，它只能猜。所以经常旁白都讲到下一句了，画面还停在上一句。我拿自己的片子算过，按平均语速去估，最多的一句差了三秒多。

卡字是先配音，算出每个字的时间，画的时候照着来。名字是从卡点视频来的。

写稿、配音、配乐、检查、标题封面它也管，只用其中一两步也可以。

## 装和不装差多少

找了一段 39 秒的旁白，讲太阳系八颗行星，里面有九个要对上的词，一个是「八颗行星」，剩下的是每颗的名字。Opus 和 Sonnet 各做两遍，数对上了几个：

| | 不装 | 装上 |
|---|---|---|
| Opus | 1 / 9 | 9 / 9 |
| Sonnet | 0 / 9 | 9 / 9 |

没装的时候行星也都画对了，就是太早，名字还没念，画面已经过去了。

换成英文旁白又测过一次，Opus 装上还是 9 / 9（不装 5 / 9），Sonnet 就不行了，装上只有 1 / 9，不装反而有 2 / 9。它读了说明，但是把对时间和检查那两步跳过去了。我的文档也有责任，给的动作偏长，又是先快后慢，词还没念到就快动完了。文档 12 月改过，这几个数是改之前测的，还没重测。

每组都只跑了一遍，样本很小。原片和测法在 [bench/](bench/README.md)。

## 安装

```bash
curl -fsSL https://raw.githubusercontent.com/syydaniel/skills/main/install.sh | bash -s -- kazi
cd ~/.claude/skills/kazi
pip install -r tools/requirements.txt
python tools/doctor.py        # 看缺什么，缺了怎么装
```

装好就可以说：

- 「用卡字做一条两分钟的讲解视频，讲光为什么会折射。我的声音样本在 ~/voice/ref.wav，逐字稿是 ref.txt。」
- 「我已经录好旁白了（narration.wav），用卡字给它配画面。」
- 「只帮我做对时间和检查这两步，画面我自己做。」

第一次用，建议先拿二三十秒的小题目练手。每一版都留着，别覆盖，4K 素材特别占地方，做完让它把中间文件清一清。

它做完稿子、配音、样片和成片会停下来问你，嫌烦就说「直接做完」。

## 六步

| 步骤 | 做什么 | 细节 |
|---|---|---|
| 1 写稿 | 照着说话的样子写，每句留一个关键词 | [docs/01_写稿.md](docs/01_写稿.md) |
| 2 配音 | 每句念四遍，让另一个 AI 听，留最好的 | [docs/02_配音.md](docs/02_配音.md) |
| 3 对时间 | 每个字从第几秒到第几秒 | [docs/03_对时间.md](docs/03_对时间.md) |
| 4 画面 | 动作落在关键词第一个字的前 3 帧 | [docs/04_画面.md](docs/04_画面.md) |
| 5 声音 | 旁白一开口，配乐就往后退 | [docs/05_声音.md](docs/05_声音.md) |
| 6 检查和发布 | 查黑帧、闪帧、有没有对上，顺便备好标题和封面 | [docs/06_检查和发布.md](docs/06_检查和发布.md) |

最后那步检查别省。我那条讲卡字的片子，AI 说做完了，一查有三十条字幕比声音先消失。

## 用到的模型和工具

第一次用的时候要下载模型，之后就都在你自己的电脑上跑，不用调用在线接口。

| 用途 | 默认 |
|---|---|
| 配音（克隆声音） | Qwen3-TTS 1.7B Base（MLX 版） |
| 回听打分 | Whisper large-v3-turbo（MLX 版） |
| 逐字对齐 | Qwen3-ForcedAligner 0.6B |
| 配乐 | ACE-Step 1.5，要自己装，用法见 [docs/05b_配乐.md](docs/05b_配乐.md) 开头 |
| 画面 | Remotion 4（`starter/` 是模板），也可以换成别的 |
| 检查和混音 | ffmpeg + `tools/kazi_check.py`、`tools/mix.py` |
| 4K 和 HDR | Remotion 放大渲染，再用 x265、dovi_tool、MP4Box 做杜比视界 8.4 |

Remotion 对个人和小团队是免费的，如果是公司用，要看一下它的许可条款。

## 还没解决的

配音慢，一句念四遍嘛，苹果芯片上每句大约 15 秒，一条 15 分钟的片子要半小时到四十分钟。要是同时还有别的模型在抢显卡，会再慢好几倍。

Windows 还没试过配音和对齐，画面、检查和混音应该没问题。别的 AI 助手也没实测，我自己只用 Claude Code。

画风这块它不太管，没想好的话可以去翻[代码画风图鉴](https://github.com/syydaniel/awesome-code-animation)。

你要是用它做了片子，发给我看看，做得好的我放到示例里。

<!-- series:foot 由 syydaniel/skills 生成，请到那边改 -->
讲它的视频在 B 站：[AI 做的动画总别扭，差的是时间感](https://www.bilibili.com/video/BV1PT4q67EbX/)。

我做视频用的其他 skill 都放在[这里](https://github.com/syydaniel/skills)。
<!-- /series:foot -->

## 许可证

代码（`tools/`、`starter/`、`bench/*.py`）用 [MIT](LICENSE)，文档（`SKILL.md`、`docs/`、各 README）用 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.zh-hans)。`bench/` 里的旁白和测试视频也是 CC BY 4.0。
