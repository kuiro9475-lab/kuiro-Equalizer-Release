# 第三方声明 / Third-party notices

[随包许可全文 / Bundled notices](notices/)

| 组件 / Component | 来源 / Source |
| --- | --- |
| projectM 4.1.8 | [上游固定版本 / Pinned source](https://github.com/projectM-visualizer/projectm/tree/4967dc003e5206d7df3ff447287f7609c47d2343) · [LGPL 2.1 or later](notices/projectm-LICENSE.txt.txt) |
| projectm-eval, SOIL2, GLM, HLSL parser | [组件许可 / Component licenses](notices/) |
| AutoEq 型号及来源索引 / Reference index | [AutoEq](https://github.com/jaakkopasanen/AutoEq) · [MIT](notices/autoeq-MIT.txt) |
| Android C++ runtime | [LLVM notices](notices/android-llvm-NOTICE.txt) |

发布时，配套的第三方源码包与对应 APK 放在同一 Release。它包含 projectM 及所用子模块的对应源码和重建说明。自有应用通过独立动态库连接 projectM。可在自己持有的 APK 副本中替换兼容库并自行签名。自签名副本不能覆盖原签名安装，请先在隔离环境测试。

Stable releases and pre-releases include a third-party source archive alongside the APK. It contains the matching projectM and submodule sources and rebuild instructions. The app dynamically links the separate library. Replace it with an ABI-compatible build in your copy and sign the repackaged APK with your own key. A new signing key is incompatible with an existing installation. Test separately first.
