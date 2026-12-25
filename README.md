<div align="center">

![kuiro Equalizer](docs/banner.svg)

# kuiro调音台

**kuiro Equalizer** · Android 系统音效调节 / System audio equalizer

![Android](https://img.shields.io/badge/Android-8.0%2B-258555) ![Version](https://img.shields.io/badge/version-v9.0.0-355dcc) ![Downloads](https://img.shields.io/github/downloads/kuiro9475-lab/kuiro-Equalizer-Release/total?label=downloads)

</div>

**开发中 / In development** · 我是 kuiro9475YZ-lab。这款调音台是我利用空闲时间做给自己和朋友用的。只有部分功能达到我的使用要求，很多还在实验中。欢迎指出问题，请不要辱骂或攻击开发者。感谢理解。

I made this for myself and friends. Many features are experimental. Please report problems respectfully. [开发者寄语 / Developer note](PROJECT_STATUS.md)

**v9.0.0 · 预发布 / Pre-release**  
加入首次阅读提示、功能状态和双语详细历史。默认检查预发布版，安装仍由你确认。  
Adds a first-run notice, feature status and bilingual version details. Update checks include pre-releases by default. Installation requires your confirmation.

[**下载预发布版 / Pre-release v9.0.0**](https://github.com/kuiro9475-lab/kuiro-Equalizer-Release/releases/tag/v9.0.0) · [全部下载 / Releases](https://github.com/kuiro9475-lab/kuiro-Equalizer-Release/releases)

v8.0.0 仅检查正式版，请先备份，手动覆盖安装。 / Back up settings and upgrade manually from v8, which checks stable releases only.

用熟悉的播放器听歌，在独立调音台调整音色。先从「游戏原声·均衡」「钢琴独奏」或「华语流行」开始，再切到「原声·平直」对比。应用内的调音界面为中文。

Keep your player. Shape the sound in a separate Android equalizer. Start with a game score, piano or pop preset, then compare it with flat EQ. The app interface is in Chinese.

## 界面 / Interface

| 低音与高音 · Tone | 压缩力度 · Compression | 峰值限制 · Limiter |
|:---:|:---:|:---:|
| <img src="docs/screens/tone.png" width="240" alt="低音和高音旋钮"> | <img src="docs/screens/light-compress.png" width="240" alt="压缩参数"> | <img src="docs/screens/light-limit.png" width="240" alt="限制器"> |

以上为品牌更名前的真机画面。 / Device screenshots from the earlier interface.

## 功能 / Features

| 模块 | 用途 | English |
| --- | --- | --- |
| 均衡 | 系统 EQ、动态十段、自定义 5–32 段实验布局 | System EQ, dynamic ten-band and experimental custom layouts |
| 音色 | 前级、低高音、平衡、压缩和限制 | Preamp, tone, balance, compression and limiting |
| 预设 | 25 种内置曲线、收藏、自定义、导入导出 | 25 factory presets, favorites and custom files |
| 设备 | 独立配置、连接规则、AutoEq 资料、图形补偿 | Profiles, connection rules, AutoEq references and graphical correction |
| 显示 | 实时频谱、波形、主题和原生 projectM | Live spectrum, waveform, themes and native projectM |
| 版本 | 每日与手动检查、下载校验、完整历史 | Daily and manual checks, verified downloads and version history |

[功能完成度 / Feature status](FEATURE_STATUS.md) · [使用教程 / Guide](GUIDE.md)

## 预设 / Presets

**游戏与影视 · Games & film**  
游戏原声·均衡、战斗·燃曲、暗黑·氛围、史诗·电影、动漫·配乐

**纯音乐与乐器 · Instrumental**  
钢琴独奏、弦乐·交响、环境·氛围、治愈·轻音乐

**电子音乐与 Phonk · Electronic & Phonk**  
Phonk·冲击、Phonk·慢速、电子舞曲、Synthwave·霓虹、高速电子／DnB、氛围电子

**流行与人声 · Pop & vocals**  
华语流行、男声·低沉、女声·清亮、烟嗓·质感、抒情·民谣、古风·国风、日系·二次元

**其他实用 · More**  
现场演唱、摇滚·说唱、原声·平直

## 兼容性 / Compatibility

过往版本在 OPPO PKZ110、汽水音乐与蓝牙耳机组合上确认有可听变化。其他播放路径可能绕过系统处理。频谱未经校准，5–32 段尚未完成逐频声学测量。参数 EQ 为数学预览和图形近似，DVC 不可用。日常播放器定向依赖额外系统权限，测试设备未获长期授权。

Previous builds produced audible changes with QiShui Music and Bluetooth on OPPO PKZ110. Other routes may bypass system processing. The visualizer is uncalibrated. Per-band acoustic measurements remain incomplete. Parametric controls offer previews and approximations. DVC is unavailable. Session targeting needs privileges unavailable in routine use on the tested device.

## 版本索引 / Versions

[v9.0.0](CHANGELOG.md#v9-0-0) · [v8.0.0](CHANGELOG.md#v8-0-0) · [v7.0.2](CHANGELOG.md#v7-0-2) · [v7.0.1](CHANGELOG.md#v7-0-1) · [v7.0.0](CHANGELOG.md#v7-0-0) · [v6.0.0](CHANGELOG.md#v6-0-0) · [v5.0.0](CHANGELOG.md#v5-0-0) · [v4.0.1](CHANGELOG.md#v4-0-1) · [v4.0.0](CHANGELOG.md#v4-0-0) · [v3.1.6](CHANGELOG.md#v3-1-6) · [v3.1.5](CHANGELOG.md#v3-1-5) · [v3.1.4](CHANGELOG.md#v3-1-4) · [v3.1.3](CHANGELOG.md#v3-1-3) · [v3.1.2](CHANGELOG.md#v3-1-2) · [v3.1.1](CHANGELOG.md#v3-1-1) · [v3.1.0](CHANGELOG.md#v3-1-0) · [v3.0.2](CHANGELOG.md#v3-0-2) · [v3.0.1](CHANGELOG.md#v3-0-1) · [v3.0.0](CHANGELOG.md#v3-0-0) · [v2.0.1](CHANGELOG.md#v2-0-1) · [v2.0.0](CHANGELOG.md#v2-0-0) · [v1.0.0](CHANGELOG.md#v1-0-0)

[常见问题 / FAQ](FAQ.md) · [反馈规范 / Feedback](FEEDBACK.md) · [提交问题 / Issues](https://github.com/kuiro9475-lab/kuiro-Equalizer-Release/issues)

[免责声明 / Disclaimer](DISCLAIMER.md) · [隐私与权限 / Privacy](PRIVACY.md) · [使用许可 / Terms](LICENSE.md) · [第三方组件 / Notices](THIRD_PARTY.md)

**kuiro9475YZ-lab** · [GitHub](https://github.com/kuiro9475-lab)
