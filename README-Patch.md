# 词幕（Lyricon）Patch 分支 · 非官方 fork

> 本分支是 [tomakino/lyricon](https://github.com/tomakino/lyricon) 的**非官方修改分支**，与原作者无关，不收费、不商用。
> 上游默认分支保持原样（含原 `README.md` 与 `LICENSE`）；本分支所有改动以 `patches/lyricon-patch.patch` 提供，由手动触发的 Actions 应用后构建。

## 分支与同步策略

- **不自动同步上游**：避免上游改动删减或覆盖本分支功能；需要同步时手动评估并重新生成 patch。
- **原项目分支**：沿用上游代码与 `README.md`，不作改动。
- **本 `patch` 分支**：仅增加 `patches/`、`README-Patch.md`、`.github/workflows/build-patch.yml`；构建时由 workflow 执行 `git apply patches/lyricon-patch.patch`。
- **Actions 仅 `workflow_dispatch`**：push 不会触发任何构建，需手动点击运行。

## 本分支新增 / 修改的功能

- **SuperLyric 歌词源接入**：新增 `SuperLyricBridge` / `SuperLyricSnapshot`，通过系统 Binder `super_lyric.v4` 订阅已安装的 SuperLyric 服务，复用词幕的加工流水线（繁简转换、翻译、动画等）；设置中可切换「使用 SuperLyric 歌词源」。
- **胶囊模式**：新增 `CapsuleOverlay`、`CapsuleSpectrum`（真实频谱）、`CapsuleActivity`、`CapsuleController`、`CapsuleBackground`、`ChangelogActivity`，支持胶囊显隐、暂停延时淡出、无歌词不挂载、频谱与歌词间隔、配色与宽度动画。
- **状态栏与歌词稳定性**：状态栏视图解析状态回放、`onStop` 清快照、开机未播放不显示缓存歌词、切换显示方式清旧视图、黑封面占位判定重写、封面与颜色增强。
- **多语言文案**：新增/补充中英繁日多语言设置项与更新日志。

**基线**：上游 commit `01ba91ab4662`（`优化歌词动画效果`）。patch 共 40 个文件，约 +5017 / -119 行。

## 项目引用与开源协议

| 项目 | 许可 | 用途 |
|---|---|---|
| [tomakino/lyricon](https://github.com/tomakino/lyricon) | Apache-2.0 | 上游主体，保留原 `LICENSE` 与版权声明 `Copyright 2026 Proify, Tomakino` |
| [HChenX/SuperLyricApi](https://github.com/HChenX/SuperLyricApi) | LGPL-2.1 | `com.github.HChenX:SuperLyricApi:4.0`（JitPack 依赖，未拷贝源码）；按 LGPL §6 声明并允许替换/重链接 |
| 参考 [Block-Network/StatusBarLyric](https://github.com/Block-Network/StatusBarLyric) | GPLv3 + EULA | 仅参考状态栏 Hook 的技术思路，无实质性代码复制，本分支不包含其代码 |

本分支源码以 **Apache-2.0** 提供（LGPL-2.1 依赖部分按其原许可），保留上游版权与许可文本，并按 Apache-2.0 §4 标注修改；不使用上游商标/Logo 作官方背书。

## 构建环境与手动构建

- **JDK 17**（Temurin），Android Gradle Plugin / Gradle Wrapper 沿用上游版本，无需 NDK。
- 在仓库 **Settings → Secrets and variables → Actions** 创建 4 个 Repository secrets：

| Secret | 内容 |
|---|---|
| `KEY_STORE` | JKS  keystore 文件的 **Base64 文本**（`base64 -w0 key.jks`） |
| `KEY_STORE_PASSWORD` | keystore 密码 |
| `ALIAS` | 签名 key alias |
| `KEY_PASSWORD` | 签名 key 密码 |

- 进入 **Actions → Build Patch (Manual) → Run workflow**，选择 `patch` 分支；`patch_file` 留空使用 `patches/lyricon-patch.patch`，也可填入新上传的 patch 路径。
- 构建成功后在本次运行的 **Artifacts** 下载 `lyricon-patch-release`；产物由上述 secrets 签名。
- 敏感文件 `key.jks` 在构建结束后自动清理。

## 免责声明

仅供个人学习与研究使用；与上游作者、音乐平台及任何第三方无关联。使用本模块产生的后果由使用者自行承担，不得商用或牟利。
