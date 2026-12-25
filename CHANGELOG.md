# 更新日志 / Changelog

早期版本为回溯编号，试听结论限当时设备。 / Early tags are retrospective. Listening reports apply to the original setup.

<a id="v9-0-0"></a>

## v9.0.0 · 开发状态与预发布更新

预发布 / Pre-release

加入首次阅读提示、功能状态和双语详细历史。默认检查预发布版，安装仍由你确认。

Adds a first-run notice, feature status and bilingual version details. Update checks include pre-releases by default. Installation requires your confirmation.

### 项目状态与更新 / Status and updates

把个人开发说明和风险提示放在首次打开及关于页。功能按证据分级，版本中心展开中英文详情，检查范围加入预发布版。

First launch and About explain personal use and risks. Evidence-based labels, bilingual detail and pre-release discovery clarify what to try.

**验证与限制 / Checks and limits**

保留旧标签和签名校验。未在手机上复测首次提示、设置迁移和系统安装流程，旧版试听不作本版验收。

Historical tags and signer checks remain. First launch, settings migration and installation await device tests. Earlier listening results apply only to their builds.

<a id="v8-0-0"></a>

## v8.0.0 · kuiro调音台

稳定版 / Stable

蓝紫渐变 K 图标与新品牌、版本中心、中英文更新日志、每日检查、下载校验和系统安装入口。

Blue-violet K icon, new identity, version center, bilingual history, daily checks, verified downloads and system installer handoff.

### 品牌与发布 / Distribution

统一蓝紫 K 图标和署名，分开管理私有源码与公开下载。版本中心提供按日检查、摘要和签名校验及系统安装入口。

A blue-violet K and consistent attribution accompanied separate source and download repositories. The app added daily checks, digest and signer checks, and installer handoff.

**验证与限制 / Checks and limits**

已安装到 PKZ110，公开下载摘要相符。旧客户端只查询正式版，首次升级到预发布版须手动下载。

Installed on PKZ110. The public APK matched the local digest. This client checks stable releases only, so the first pre-release upgrade is manual.

<a id="v7-0-2"></a>

## v7.0.2 · 频谱响应

历史构建 / Archived

增强强弱差异，刷新上限提高到每秒 20 次，明确波形和频谱切换方向。

Improved range, raised the refresh cap to 20 Hz and clarified mode switching.

### 频谱体验 / Spectrum

密集曲目下柱形集中在窄区间。扩大显示差异，上限调至每秒 20 次，用「切频谱」「切波形」标清按钮目标。

Dense tracks showed little movement. More display contrast, a 20 Hz refresh cap and destination labels made changes easier to see.

**验证与限制 / Checks and limits**

试听者确认起伏更明显。只改显示，未重新执行全部生命周期检查，也未校准声压。

The listener saw more movement. This display change had no full lifecycle rerun or sound pressure calibration.

<a id="v7-0-1"></a>

## v7.0.1 · 可视化生命周期

历史构建 / Archived

修复原生可视化开启采样时不断重建的问题。

Fixed repeated native visualizer recreation when capture starts.

### 生命周期 / Lifecycle

启动采样会触发可视化实例反复重建。调整采样与原生渲染对象的生命周期，避免重复初始化。

Capture startup triggered repeated native visualizer creation. The lifecycle fix prevented this reinitialization loop.

**验证与限制 / Checks and limits**

63 项非锁屏和 19 项快速检查通过，锁屏返回中断。保留原包，源码按四份备份文件还原。

63 non-lock and 19 quick checks passed. Lock return was interrupted. The original APK survives and four files were restored to reconstruct source.

<a id="v7-0-0"></a>

## v7.0.0 · 组合音效

仅记录 / Notes only

新增自定义 5–32 段、独立开关、设备规则、配色、耳机资料索引、projectM 可视化和可选恢复。播放器定向受限。

Custom 5–32 bands, independent switches, device rules, colors, headphone index, projectM and recovery. Targeting is restricted.

### 组合处理 / Combined effects

为让多种音效共用处理链，使用相同前后级段数，加入模块独立开关、自定义边界和余量建议。耳机索引仅提供资料。

Matched pre/post grids supported independent modules, custom boundaries and headroom guidance. The headphone index provides references only.

**验证与限制 / Checks and limits**

私有静音会话 28 种布局读写通过，日常定向权限未取得。仅有整合记录，缺完整原包和源码。

All 28 layouts passed silent private-session readback. Persistent targeting permission was unavailable. Only integration records survive.

<a id="v6-0-0"></a>

## v6.0.0 · 直接应用与状态保持

历史构建 / Archived

点预设立即应用，保留页面与音效状态，增加最近五份回退副本。

One-tap presets, persistent state and five recovery copies.

### 交互与恢复 / Interaction

取消应用内部重复确认，选中预设立即生效并回到 EQ。保存页面、开关和参数，离开可视化时暂停采样。

Selecting a preset applied it immediately and returned to EQ. Pages, switches and values persisted while capture paused off screen.

**验证与限制 / Checks and limits**

验证普通后台、系统设置及短时锁屏往返。覆盖和删除前保留最近五份副本。强停后不保证继续处理。

App switching, system settings and short locks were checked. Five copies cover recent overwrites or deletions. Force-stop may interrupt audio processing.

<a id="v5-0-0"></a>

## v5.0.0 · 功能分页

历史构建 / Archived

改为四大类和 19 个功能页，分离横向浏览与推杆调节。

Four groups and 19 pages with separate navigation and fader gestures.

### 导航重排 / Navigation

长页容易把推杆拖动识别为滚动。底部保留四类，顶部按功能命名，调音分屏，预设和设备列表仍能滚动。

Long pages intercepted fader gestures. Four bottom groups led to named tabs with separate control screens and scrollable lists.

**验证与限制 / Checks and limits**

19 页深浅主题各通过 101 项检查，核对六份原设置。此结果仅适用于该版布局。

Across 19 pages, 101 checks passed per theme and six settings files were compared. Results apply to this layout.

<a id="v4-0-1"></a>

## v4.0.1 · 压缩器兼容性

历史构建 / Archived

修正关闭压缩时的中性参数和状态回读。

Fixed neutral compression and state readback.

### 兼容性 / Compatibility

关闭压缩时需要让后端接受中性值。修正关闭参数及回读判断，降低开关显示与系统状态不一致的风险。

Disabling compression required acceptable neutral values. Revised values and readback checks reduced mismatches between the switch and backend.

**验证与限制 / Checks and limits**

只核对控制路径。未测实际压缩曲线，不能把关闭状态作为所有机型的声学保证。

Checks covered control behavior. Compression curves and acoustic bypass across devices remain unverified.

<a id="v4-0-0"></a>

## v4.0.0 · 进阶调音

历史构建 / Archived

整合单段静音、音色、平衡、压缩、限制、图形补偿、参数预览、波形、播放器识别与设置备份。

Band mute, tone, balance, dynamics, graphical correction, filter preview, waveform, player detection and backups.

### 功能整合 / Integration

为减少分散的试听入口，整合频段管理、动态处理和设备补偿。参数文件先展示理论曲线，图形补偿执行近似调节。

Band controls, dynamics and device correction moved together. Parameter files preview a theoretical curve and graphical correction approximates it.

**验证与限制 / Checks and limits**

首次真机检查发现压缩器兼容问题。保留整合源码和签名包，真实参数滤波尚未接入。

Initial device checks exposed a compressor issue. Integrated source and a signed build survive. True parametric filtering was unavailable.

<a id="v3-1-6"></a>

## v3.1.6 · 预设校订

测试 / Test

根据公开资料调整其余曲线和说明，保留游戏原声和钢琴定稿。

Revised reference presets while preserving the approved piano and score curves.

### 资料校订 / Reference tuning

按公开资料完善其他曲风的起始曲线及说明，保留已认可的游戏原声和钢琴参数，减少重复试听。

Reference material informed the other genre curves and descriptions. The approved game and piano settings stayed intact.

**验证与限制 / Checks and limits**

其余预设没有逐个听评。曲线供起步比较，使用前可先切到平直。

Other presets were not auditioned individually. Compare each starting curve with flat EQ.

<a id="v3-1-5"></a>

## v3.1.5 · 钢琴独奏四稿

测试 / Test

保留三稿低音，三个高频目标各提高 0.5 dB。另附低高音试听测试。

Kept the bass and added 0.5 dB to three treble targets. Included a tone test.

### 钢琴定稿 / Final piano curve

保留三稿低音，仅将三个高频目标各抬高 0.5 dB，避免重现前两稿整体发闷的问题。

The accepted bass stayed fixed. Three treble targets gained 0.5 dB each to avoid dulling the whole piano.

**验证与限制 / Checks and limits**

高低音均获认可。另在独立音色测试中听出低音与高音变化，未做失真测量。

Both ends were accepted. A separate tone test produced audible changes. Distortion was unmeasured.

<a id="v3-1-4"></a>

## v3.1.4 · 钢琴独奏三稿

仅记录 / Notes only

接近平直，仅保留两处轻微中低频衰减。

Returned close to flat with two small low-mid cuts.

### 钢琴试听 / Piano trial

收窄调整范围，十段目标改为 0/0/−1/−1/0/0/0/0/0/0 dB，减少整体响度下降。

To retain the sense of loudness, only two low-mid cuts remained at 0/0/−1/−1/0/0/0/0/0/0 dB.

**验证与限制 / Checks and limits**

低音获得认可，仍希望略提高音。仅有试听记录，没有独立原包或源码。

Bass was accepted and a slight treble lift requested. Listening notes only, with no separate APK or source.

<a id="v3-1-3"></a>

## v3.1.3 · 钢琴独奏二稿

仅记录 / Notes only

平滑低频衰减，复听仍偏闷。

Smoother bass attenuation, still reported as muffled.

### 钢琴试听 / Piano trial

初稿高音清楚但低音发糊，二稿尝试平滑衰减。十段目标依次为 −2/−2/−2/−2/−1/0/0/−1/−1/−2 dB。

Clear treble came with muddy bass. The second curve tried smoother cuts at −2/−2/−2/−2/−1/0/0/−1/−1/−2 dB.

**验证与限制 / Checks and limits**

平直更明亮，二稿整体偏小、偏闷。仅有试听记录，没有独立原包或源码。

Flat sounded clearer. This draft felt quieter and duller. Listening notes only, with no separate APK or source.

<a id="v3-1-2"></a>

## v3.1.2 · 游戏原声二稿

测试 / Test

减轻中低频遮挡，改善高频细节，处理频谱被占用的情况。

Reduced masking in game scores and handled occupied visualizers.

### 预设与修复 / Tuning and fix

初稿低音合适，但乐器发闷。二稿减轻中低频遮挡、突出细节，并处理系统采样器被占用时的错误。

The first score preset had enough bass but obscured instruments. The revision reduced masking and handled capture contention.

**验证与限制 / Checks and limits**

与平直对比后，试听者认为更清晰且不刺耳。结果只代表当时曲目、设备与个人偏好。

The listener found it clearer without harshness against flat EQ. This was a personal comparison on one setup.

<a id="v3-1-1"></a>

## v3.1.1 · 频率位置校正

测试 / Test

修复同一个低频采样点重复显示在多根柱子的问题。

Corrected duplicate low-frequency FFT bin mapping.

### 错误修复 / Fix

相邻低频柱可能引用同一 FFT 采样点，让多个位置看起来同步跳动。调整柱与可用频点之间的分配。

Neighboring bass bars could reuse one FFT bin and appear to move together. The display remapped the available bins.

**验证与限制 / Checks and limits**

用两段已知频率的测试声核对位置。48 kHz、1024 点时分辨率约 47 Hz，无法精细分辨更近的低频。

Two known tones checked placement. At 48 kHz with 1,024 samples, resolution is about 47 Hz, limiting bass detail.

<a id="v3-1-0"></a>

## v3.1.0 · 彩色频谱

测试 / Test

放大频谱并按频率着色，接入同批次的动态前级衰减。

Larger color-coded spectrum and experimental preamp attenuation.

### 视觉与前级 / Display and gain

针对看不清的问题只放大频谱区域，用颜色区分频率。动态模式加入前级衰减，便于为提升的频段留出空间。

Only the spectrum area grew. Color separated frequency regions and preamp attenuation allowed extra headroom.

**验证与限制 / Checks and limits**

大小和配色获认可。同批动态十段从 0 降至 −12 dB 再恢复可听到响度变化，频率位置另行校正。

Size and colors were accepted. Moving the ten-band preamp to −12 dB and back was audible in this test series. Frequency mapping still needed work.

<a id="v3-0-2"></a>

## v3.0.2 · 弱信号显示

测试 / Test

调整频谱显示灵敏度、平直标签和部分人声预设。

Improved low-level visibility, flat labels and vocal presets.

### 显示优化 / Visibility

播放声音较弱时柱形变化难辨，调整显示灵敏度，并整理平直对照名称和部分人声曲线。

Small bars were hard to read at low levels. Display sensitivity, the flat reference label and some vocal curves changed.

**验证与限制 / Checks and limits**

后续反馈仍指出区域太小、白色难辨。显示灵敏度与播放增益相互独立。

The small monochrome area still drew complaints. Display sensitivity is independent of playback gain.

<a id="v3-0-1"></a>

## v3.0.1 · 会话适配

测试 / Test

独立测试构建增加指定会话的频段验证。

Added session-specific band probes in the test build.

### 验证工具 / Diagnostics

为区分音效接入问题与频段写入问题，让测试工具对指定音频会话读写，而非只观察全局开关。

Session-specific probes separated band write failures from routing problems that a global switch could hide.

**验证与限制 / Checks and limits**

验证范围为指定会话。不能说明系统允许日常单独处理汽水音乐。

The probe covered a selected session. Routine player isolation remained unproven.

<a id="v3-0-0"></a>

## v3.0.0 · 调音界面升级

测试 / Test

加入竖向推杆、设备配置、深浅主题、25 种预设、实时频谱、实验性多段和 AutoEq 文本导入。

Vertical faders, profiles, themes, 25 presets, live spectrum, experimental layouts and AutoEq import.

### 界面与功能 / Interface

把竖向推杆、频谱、预设和设备配置整合到深浅两套界面，方便按曲风与耳机分别保存调节结果。

Themed faders, spectrum, presets and profiles brought genre and headphone controls together.

**验证与限制 / Checks and limits**

独立测试版。此时 AutoEq 文件可导入保存，尚未应用到声音。扩展段数仅查过读写。

Separate test build. AutoEq files could be stored. Correction was pending and extra bands had only readback checks.

<a id="v2-0-1"></a>

## v2.0.1 · 中文错误提示

历史构建 / Archived

改进系统故障提示和前台通知。

Clearer Chinese errors and foreground notifications.

### 提示修正 / Messages

控制权可能被其他音效接管，中文提示帮助区分开启请求、实际启用和系统错误。前台通知同步调整。

Chinese messages and the foreground notification helped distinguish a request from active processing when another effect took control.

**验证与限制 / Checks and limits**

有源码及安装包。提示反映系统状态，听感仍取决于当前播放器和输出。

Source and APK survive. System status alone cannot establish an audible effect.

<a id="v2-0-0"></a>

## v2.0.0 · 动态十段

仅安装包 / Binary only

新增双声道十段、切换失败回退、设置隔离和控制权提示。

Dual-channel ten-band mode, isolated settings, fallback and control status.

### 新增功能 / Feature

五段难以分开调整相邻区域，加入双声道动态处理。保留系统模式，分开保存两套增益，切换失败时尝试恢复原处理。

Ten stereo ranges provided finer control. The system mode kept its own gains and a failed switch triggered a recovery attempt.

**验证与限制 / Checks and limits**

低频衰减曾在汽水音乐蓝牙路径听出变化。留有原包，缺完整对应源码，不能据此推断逐段响应。

Bass attenuation was audible on the Bluetooth route. The binary survives without matching full source. Individual band responses remain unmeasured.

<a id="v1-0-0"></a>

## v1.0.0 · 五段均衡器

历史构建 / Archived

系统五段 EQ、低音、人声和高音预设，支持后台运行和本地保存。

Five-band system EQ, bass, voice and treble presets, background operation and saved settings.

### 初始功能 / First build

为了让汽水音乐继续负责播放，调音台把系统五段推杆、平直恢复和总开关放在独立应用中，前台服务维持处理。

A separate control panel kept playback in QiShui Music. Five system faders, reset and bypass were backed by a foreground service.

**验证与限制 / Checks and limits**

蓝牙试听时降低 60 Hz 和 230 Hz 能听到差异。切回播放器后效果保留，重新打开后读回数值。其他输出未测。

Cutting 60 and 230 Hz was audible over Bluetooth. The effect survived switching apps and settings returned after relaunch. Other outputs were untested.
