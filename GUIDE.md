# 使用指南 / Quick start

[首页 / Home](README.md) · [全部版本 / Versions](CHANGELOG.md) · [隐私 / Privacy](PRIVACY.md)

## 中文

1. 在 [Releases](https://github.com/kuiro9475-lab/kuiro-Equalizer-Release/releases) 选择预发布 APK。v8.0.0 首次升级须手动下载安装，保留原应用。首次启动请阅读项目说明。使用安卓 8.0 及以上设备，原生音乐可视化需要 arm64 和 OpenGL ES 3.2。升级前可在「设置 → 备份恢复」导出设置。签名冲突时请保留原应用和数据，先检查来源。
2. 连接耳机，在汽水音乐播放熟悉的歌曲。进入「均衡 → EQ 调整」，先选系统均衡器或动态 10 段，开启 EQ。部分设备、播放路径或其他音效可能阻止处理。全局模式也可能影响其他应用。
3. 在「预设」点击曲线立即应用，长按查看详情。试听时用「原声·平直」对比，尽量保持响度接近。若提升频段后出现失真，调低前级或减小增益。手动修改前可保存个人预设。
4. 在「设备」手动选择耳机配置，连接规则默认关闭。AutoEq 索引提供型号和来源，补偿曲线需要自行取得授权文件并导入。参数曲线只提供预览与图形近似。
5. 在「均衡 → 频谱波形」授权播放分析。彩色图表示频谱，绿色曲线表示波形。离开页面会暂停采样。系统不提供信号时，请检查播放状态、权限和其他可视化工具。
6. 在「设置 → 关于与更新」手动检查、关闭每日检查或打开历史。安装新版本要经过系统确认。仅对可信安装包允许安装，完成后可关闭该来源权限。

## English

1. Download a pre-release APK from [Releases](https://github.com/kuiro9475-lab/kuiro-Equalizer-Release/releases) and install over v8 manually for the first upgrade. Read the first-launch notice. Android 8.0+ is required. Native visuals require arm64 and OpenGL ES 3.2. Export settings under 设置 → 备份恢复 before upgrading. If Android reports a signature mismatch, keep your installation and verify the source.
2. Connect headphones, start playback and open 均衡 → EQ 调整. Start with the system EQ or dynamic ten-band mode. Toggle EQ to compare. Global processing can affect other apps and depends on the output route and competing effects.
3. Tap a preset in 预设 to apply it. Long-press for details. Compare with 原声·平直 at similar loudness. Lower the preamp or boosts if audio distorts.
4. Choose profiles in 设备. Connection rules are optional. The AutoEq index contains references only. Import your own licensed curves. Parametric previews and graphical approximations have limited precision.
5. Open 均衡 → 频谱波形 for optional playback analysis. Color shows frequency, green shows waveform. Sampling pauses off-page. Check permissions and playback if no signal appears.
6. Open 设置 → 关于与更新 for daily or manual update checks and history. Android asks you to approve installation. You can revoke installation access afterward.

## 常见问题 / FAQ

**提示开启却听不出差异？** 关闭冲突音效，切回系统或动态十段，用低频明显的片段开关对比。控制权和实际声音变化需分别确认。

**Why can EQ be active but inaudible?** A player or route can bypass system effects. Disable competing EQs and compare a bass-heavy passage with EQ on and off.

**为什么没有历史下载？** 历史标签用于追溯开发记录，公开下载仅提供已发布的正式包与预发布包。旧测试包、失败构建和只有记录的版本不提供下载。

**Where are older downloads?** Retrospective tags document development. Only published stable and pre-release APKs are downloadable. Test, failed and notes-only versions are excluded.
