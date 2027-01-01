# 轻拼 Pad

[![正式版 v1.2.8](https://img.shields.io/badge/release-v1.2.8-16794b)](https://github.com/loveElysia123456/QingPin-Pad/releases/tag/v1.2.8) · **当前正式版 v1.2.8**

轻拼 Pad 是一款为 Android 平板设计的中文输入法。横屏时可以把键盘分到两边，双手握着平板也能用拇指打字。支持全键拼音、九键、双拼、笔画、手写和本地普通话听写。

**联合开发者**　GitHub [@ChenXi2903](https://github.com/ChenXi2903) · B 站 晨曦_ChenXi

**[下载安装包](https://github.com/loveElysia123456/QingPin-Pad/releases/download/v1.2.8/QingPin-Pad-1.2.8-arm64.apk)** · [下载源码](https://github.com/loveElysia123456/QingPin-Pad/releases/download/v1.2.8/QingPin-Pad-1.2.8-source.zip) · [v1.2.8 正式版说明](https://github.com/loveElysia123456/QingPin-Pad/releases/tag/v1.2.8)

## 安装与使用

**回车发送（v1.2.8）**　在「日常输入」开启「回车键发送消息」后，可在四格工具箱选「自动识别」「请求发送」「模拟回车」或「只换行」。短按纸飞机请求发送，长按换行。微信等聊天框的识别范围已扩大，微信仅做模拟验证。普通多行框可能误判，具体效果取决于应用设置。

**键盘布局与翻译听写（v1.2.7 起）**　分裂 26 键右侧第三排依次为逗号、句号、N、M、退格。「平板布局」可隐藏九键与 26 键快切，间距可选紧凑、标准、宽松、加宽。翻译栏向上扩展，点麦克风选择系统语音或本地听写，长按空格直接使用本地听写。

**切换布局与悬浮键盘**　点左上角键盘图标切换布局，也可在九键与 26 键之间快切。悬浮键盘收起后可拖动小按钮，点按原位恢复，也支持快速停靠。

**工具箱**　从顶栏打开剪贴板、快捷短语和文字编辑工具。剪贴板历史默认开启，保存在本机，可在设置中关闭或清空。

**OPUS-MT 问候语修复**　单独输入 `hello` 可译为「你好」。常用问候语按整句匹配，兼容大小写、全半角和句末标点，长句仍由模型翻译。修正全角拉丁字母的方向识别，异常字符译文不会写入输入框。无需重新下载模型。

**离线快捷翻译**　打开工具箱中的「快捷翻译」后仍能打字。默认对照模式在同一行左右显示原文和译文，点「上屏」才写入。实时模式保留一行原文，在输入框里持续更新译文，点「完成」固定。键盘会记住模式偏好，中英方向可自动判断或手动选择。

已安装的模型可继续使用。首页和键盘面板可选 OPUS-MT（推荐）、PLaMo 3 Translate 或 Qwen3。模型按需分段下载，也可从指定测试 APK 导入，无需安装测试版。翻译在本机完成，不上传原文。

**收起联想**　点联想栏或展开列表右侧的圆圈 × 即可恢复工具栏。延迟返回的联想不会盖住功能键。继续输入或切换输入框，联想自动恢复。

**九键分词**　上下滑动左栏选音。输入 `94`，点「分词」再输入 `26`，可选「西安」。输入 `43556` 可选 `hello`。

**本机词库**　「日常输入」中的中文联想默认开启，本机用户词库默认关闭。开启词库后常选词会靠前，选错后 1.5 秒内直接退格，经核对后会降低该次选择的优先级。

v0.1.17 降低了全屏手写的默认高度，可在「平板布局」开启莫奈取色。首次打开首页会申请麦克风权限，拒绝仍可打字。

**从 v0.1.15 升级时，内置听写模型不会自动保留。** 长按空格进入模型页，可从 Gitee 或 GitHub 下载，也可导入 [v0.1.15 安装包](https://github.com/loveElysia123456/QingPin-Pad/releases/download/v0.1.15/QingPin-Pad-0.1.15-arm64.apk)。切换下载源时可以复用已校验的完整分段。已有有效模型无需重新下载。

需要 Android 9 及以上、64 位 ARM（arm64-v8a）设备。安装后打开轻拼 Pad，按首页提示启用并切换输入法。

26 键输入 `nihao` 时，拼音行显示 `ni'hao`。空格输入「你好」，回车或点字母候选原样输入 `nihao`。英文模式支持离线补全和下一词联想，可在「日常输入」中关闭。

九键输入 `64426`，可以先选 `ni` 再选 `hao`，也可以先点「你」，再从剩下的 `426` 选「好」。手动选音后，按一次退格撤销选音并保留数字，再按一次才删除数字。点按或拖动拼音行可以修改中间的拼音。

手写时，第一排候选用来改选刚写的字，第二排用来接词。比如写下「火」，点上排的「伙」可以换字，点下排的「锅」可以接着写出「火锅」。

两排候选可以分别左右滑动。竖屏全屏手写缩小了底排按键，方便看清输入框。

## 模拟界面预览（v0.1.12）

![横屏手写，改选和联想分两排显示](images/landscape.png)

![竖屏手写，左侧为标点栏](images/portrait.png)

## 构建与许可

感谢 ChenXi2903 提供翻译引擎依赖。源码包包含 Java 源码和两份预编译翻译 JNI 库，未附这两份库的 C/C++ 工程。Built with PLaMo。PLaMo 3 Translate 适用 PLaMo Community License。

请下载同版本的 APK 和 `QingPin-Pad-1.2.8-source.zip`，按源码包中的 `docs/SOURCE.md` 准备构建资源，设置 `BUILD_TOOLS` 和 `ANDROID_JAR` 环境变量后构建。GitHub 自动生成的 Source code 仅包含本页和预览图。

程序及词库处理脚本采用 [GNU GPL v3.0](LICENSE)，第三方资源保留各自许可和署名，详见源码包中的 `assets/NOTICE.txt`。

## 历史版本

新版 SHA-256 校验值见 v1.2.7 和 v1.2.8 的发行说明。

以下为 ARM64 历史版本，按版本号从新到旧排列。当前正式版为 [v1.2.8](https://github.com/loveElysia123456/QingPin-Pad/releases/tag/v1.2.8)。

| 版本 | 主要变化 | 安装包 | 配套源码 |
| --- | --- | --- | --- |
| [v1.2.8](https://github.com/loveElysia123456/QingPin-Pad/releases/tag/v1.2.8) | 聊天框识别与四种回车方式 | [APK](https://github.com/loveElysia123456/QingPin-Pad/releases/download/v1.2.8/QingPin-Pad-1.2.8-arm64.apk) | [ZIP](https://github.com/loveElysia123456/QingPin-Pad/releases/download/v1.2.8/QingPin-Pad-1.2.8-source.zip) |
| [v1.2.7](https://github.com/loveElysia123456/QingPin-Pad/releases/tag/v1.2.7) | 分裂键位、四档间距与翻译听写 | [APK](https://github.com/loveElysia123456/QingPin-Pad/releases/download/v1.2.7/QingPin-Pad-1.2.7-arm64.apk) | [ZIP](https://github.com/loveElysia123456/QingPin-Pad/releases/download/v1.2.7/QingPin-Pad-1.2.7-source.zip) |
| [v1.2.6](https://github.com/loveElysia123456/QingPin-Pad/releases/tag/v1.2.6) | 修复 OPUS-MT 问候语乱码与方向识别 | [APK](https://github.com/loveElysia123456/QingPin-Pad/releases/download/v1.2.6/QingPin-Pad-1.2.6-arm64.apk) | [ZIP](https://github.com/loveElysia123456/QingPin-Pad/releases/download/v1.2.6/QingPin-Pad-1.2.6-source.zip) |
| [v1.2.5](https://github.com/loveElysia123456/QingPin-Pad/releases/tag/v1.2.5) | 对照与实时翻译模式 | [APK](https://github.com/loveElysia123456/QingPin-Pad/releases/download/v1.2.5/QingPin-Pad-1.2.5-arm64.apk) | [ZIP](https://github.com/loveElysia123456/QingPin-Pad/releases/download/v1.2.5/QingPin-Pad-1.2.5-source.zip) |
| [v1.2.4](https://github.com/loveElysia123456/QingPin-Pad/releases/tag/v1.2.4) | 工具箱新增离线中英翻译 | [APK](https://github.com/loveElysia123456/QingPin-Pad/releases/download/v1.2.4/QingPin-Pad-1.2.4-arm64.apk) | [ZIP](https://github.com/loveElysia123456/QingPin-Pad/releases/download/v1.2.4/QingPin-Pad-1.2.4-source.zip) |
| [v1.2.3](https://github.com/loveElysia123456/QingPin-Pad/releases/tag/v1.2.3) | 悬浮键盘收起、原位恢复与快速停靠 | [APK](https://github.com/loveElysia123456/QingPin-Pad/releases/download/v1.2.3/QingPin-Pad-1.2.3-arm64.apk) | [ZIP](https://github.com/loveElysia123456/QingPin-Pad/releases/download/v1.2.3/QingPin-Pad-1.2.3-source.zip) |
| [v1.2.2](https://github.com/loveElysia123456/QingPin-Pad/releases/tag/v1.2.2) | 工具箱、剪贴板、快捷短语、文字编辑和悬浮键盘 | [APK](https://github.com/loveElysia123456/QingPin-Pad/releases/download/v1.2.2/QingPin-Pad-1.2.2-arm64.apk) | [ZIP](https://github.com/loveElysia123456/QingPin-Pad/releases/download/v1.2.2/QingPin-Pad-1.2.2-source.zip) |
| [v1.2.1](https://github.com/loveElysia123456/QingPin-Pad/releases/tag/v1.2.1) | 一键收起本轮联想 | [APK](https://github.com/loveElysia123456/QingPin-Pad/releases/download/v1.2.1/QingPin-Pad-1.2.1-arm64.apk) | [ZIP](https://github.com/loveElysia123456/QingPin-Pad/releases/download/v1.2.1/QingPin-Pad-1.2.1-source.zip) |
| [v1.2.0](https://github.com/loveElysia123456/QingPin-Pad/releases/tag/v1.2.0) | 九键分词、英文输入、数字与符号页、本机词库 | [APK](https://github.com/loveElysia123456/QingPin-Pad/releases/download/v1.2.0/QingPin-Pad-1.2.0-arm64.apk) | [ZIP](https://github.com/loveElysia123456/QingPin-Pad/releases/download/v1.2.0/QingPin-Pad-1.2.0-source.zip) |
| [v0.1.19](https://github.com/loveElysia123456/QingPin-Pad/releases/tag/v0.1.19) | 修复 QQ 9.3.95 聊天框回车发送 | [APK](https://github.com/loveElysia123456/QingPin-Pad/releases/download/v0.1.19/QingPin-Pad-0.1.19-arm64.apk) | [ZIP](https://github.com/loveElysia123456/QingPin-Pad/releases/download/v0.1.19/QingPin-Pad-0.1.19-source.zip) |
| [v0.1.18](https://github.com/loveElysia123456/QingPin-Pad/releases/tag/v0.1.18) | 回车键可选发送消息，长按换行 | [APK](https://github.com/loveElysia123456/QingPin-Pad/releases/download/v0.1.18/QingPin-Pad-0.1.18-arm64.apk) | [ZIP](https://github.com/loveElysia123456/QingPin-Pad/releases/download/v0.1.18/QingPin-Pad-0.1.18-source.zip) |
| [v0.1.17](https://github.com/loveElysia123456/QingPin-Pad/releases/tag/v0.1.17) | 全屏手写降高、双源续传与莫奈取色 | [APK](https://github.com/loveElysia123456/QingPin-Pad/releases/download/v0.1.17/QingPin-Pad-0.1.17-arm64.apk) | [ZIP](https://github.com/loveElysia123456/QingPin-Pad/releases/download/v0.1.17/QingPin-Pad-0.1.17-source.zip) |
| [v0.1.16](https://github.com/loveElysia123456/QingPin-Pad/releases/tag/v0.1.16) | 键盘尺寸调节和语音模型按需下载（Gitee 兼容修订版） | [APK](https://github.com/loveElysia123456/QingPin-Pad/releases/download/v0.1.16/QingPin-Pad-0.1.16-arm64.apk) | [ZIP](https://github.com/loveElysia123456/QingPin-Pad/releases/download/v0.1.16/QingPin-Pad-0.1.16-source.zip) |
| [v0.1.15](https://github.com/loveElysia123456/QingPin-Pad/releases/tag/v0.1.15) | 26 键拼音分隔与英文联想 | [APK](https://github.com/loveElysia123456/QingPin-Pad/releases/download/v0.1.15/QingPin-Pad-0.1.15-arm64.apk) | [ZIP](https://github.com/loveElysia123456/QingPin-Pad/releases/download/v0.1.15/QingPin-Pad-0.1.15-source.zip) |
| [v0.1.14](https://github.com/loveElysia123456/QingPin-Pad/releases/tag/v0.1.14) | 九键音节分隔与退格撤销选音 | [APK](https://github.com/loveElysia123456/QingPin-Pad/releases/download/v0.1.14/QingPin-Pad-0.1.14-arm64.apk) | [ZIP](https://github.com/loveElysia123456/QingPin-Pad/releases/download/v0.1.14/QingPin-Pad-0.1.14-source.zip) |
| [v0.1.13](https://github.com/loveElysia123456/QingPin-Pad/releases/tag/v0.1.13) | 九键逐段选音、拼音编辑与手写布局优化 | [APK](https://github.com/loveElysia123456/QingPin-Pad/releases/download/v0.1.13/QingPin-Pad-0.1.13-arm64.apk) | [ZIP](https://github.com/loveElysia123456/QingPin-Pad/releases/download/v0.1.13/QingPin-Pad-0.1.13-source.zip) |
| [v0.1.12](https://github.com/loveElysia123456/QingPin-Pad/releases/tag/v0.1.12) | 手写改选与联想分两排显示 | [APK](https://github.com/loveElysia123456/QingPin-Pad/releases/download/v0.1.12/QingPin-Pad-0.1.12-arm64.apk) | [ZIP](https://github.com/loveElysia123456/QingPin-Pad/releases/download/v0.1.12/QingPin-Pad-0.1.12-source.zip) |
| [v0.1.11](https://github.com/loveElysia123456/QingPin-Pad/releases/tag/v0.1.11) | 手写候选保留 | [APK](https://github.com/loveElysia123456/QingPin-Pad/releases/download/v0.1.11/QingPin-Pad-0.1.11-arm64.apk) | [ZIP](https://github.com/loveElysia123456/QingPin-Pad/releases/download/v0.1.11/QingPin-Pad-0.1.11-source.zip) |
| [v0.1.10](https://github.com/loveElysia123456/QingPin-Pad/releases/tag/v0.1.10) | 手写候选稳定性 | [APK](https://github.com/loveElysia123456/QingPin-Pad/releases/download/v0.1.10/QingPin-Pad-0.1.10-arm64.apk) | [ZIP](https://github.com/loveElysia123456/QingPin-Pad/releases/download/v0.1.10/QingPin-Pad-0.1.10-source.zip) |
| [v0.1.9](https://github.com/loveElysia123456/QingPin-Pad/releases/tag/v0.1.9) | 统一手写改选 | [APK](https://github.com/loveElysia123456/QingPin-Pad/releases/download/v0.1.9/QingPin-Pad-0.1.9-arm64.apk) | [ZIP](https://github.com/loveElysia123456/QingPin-Pad/releases/download/v0.1.9/QingPin-Pad-0.1.9-source.zip) |
| [v0.1.8](https://github.com/loveElysia123456/QingPin-Pad/releases/tag/v0.1.8) | 手写候选改选 | [APK](https://github.com/loveElysia123456/QingPin-Pad/releases/download/v0.1.8/QingPin-Pad-0.1.8-arm64.apk) | [ZIP](https://github.com/loveElysia123456/QingPin-Pad/releases/download/v0.1.8/QingPin-Pad-0.1.8-source.zip) |
| [v0.1.7](https://github.com/loveElysia123456/QingPin-Pad/releases/tag/v0.1.7) | 实时听写与手写清屏 | [APK](https://github.com/loveElysia123456/QingPin-Pad/releases/download/v0.1.7/QingPin-Pad-0.1.7-arm64.apk) | [ZIP](https://github.com/loveElysia123456/QingPin-Pad/releases/download/v0.1.7/QingPin-Pad-0.1.7-source.zip) |
| [v0.1.6](https://github.com/loveElysia123456/QingPin-Pad/releases/tag/v0.1.6) | 语音、手写和拼音回车 | [APK](https://github.com/loveElysia123456/QingPin-Pad/releases/download/v0.1.6/QingPin-Pad-0.1.6-arm64.apk) | [ZIP](https://github.com/loveElysia123456/QingPin-Pad/releases/download/v0.1.6/QingPin-Pad-0.1.6-source.zip) |
| [v0.1.5](https://github.com/loveElysia123456/QingPin-Pad/releases/tag/v0.1.5) | 笔画九宫格 | [APK](https://github.com/loveElysia123456/QingPin-Pad/releases/download/v0.1.5/QingPin-Pad-0.1.5-arm64.apk) | [ZIP](https://github.com/loveElysia123456/QingPin-Pad/releases/download/v0.1.5/QingPin-Pad-0.1.5-source.zip) |
| [v0.1.4](https://github.com/loveElysia123456/QingPin-Pad/releases/tag/v0.1.4) | 手写与笔画 | [APK](https://github.com/loveElysia123456/QingPin-Pad/releases/download/v0.1.4/QingPin-Pad-0.1.4-arm64.apk) | [ZIP](https://github.com/loveElysia123456/QingPin-Pad/releases/download/v0.1.4/QingPin-Pad-0.1.4-source.zip) |
| [v0.1.3](https://github.com/loveElysia123456/QingPin-Pad/releases/tag/v0.1.3) | 上滑选字与输入方式 | [APK](https://github.com/loveElysia123456/QingPin-Pad/releases/download/v0.1.3/QingPin-Pad-0.1.3-arm64.apk) | [ZIP](https://github.com/loveElysia123456/QingPin-Pad/releases/download/v0.1.3/QingPin-Pad-0.1.3-source.zip) |
| [v0.1.2](https://github.com/loveElysia123456/QingPin-Pad/releases/tag/v0.1.2) | 退格键下移 | [APK](https://github.com/loveElysia123456/QingPin-Pad/releases/download/v0.1.2/QingPin-Pad-0.1.2-arm64.apk) | [ZIP](https://github.com/loveElysia123456/QingPin-Pad/releases/download/v0.1.2/QingPin-Pad-0.1.2-source.zip) |
| [v0.1.1](https://github.com/loveElysia123456/QingPin-Pad/releases/tag/v0.1.1) | 横屏键位 | [APK](https://github.com/loveElysia123456/QingPin-Pad/releases/download/v0.1.1/QingPin-Pad-0.1.1-arm64.apk) | [ZIP](https://github.com/loveElysia123456/QingPin-Pad/releases/download/v0.1.1/QingPin-Pad-0.1.1-source.zip) |
| [v0.1.0](https://github.com/loveElysia123456/QingPin-Pad/releases/tag/v0.1.0) | 分体键盘 | [APK](https://github.com/loveElysia123456/QingPin-Pad/releases/download/v0.1.0/QingPin-Pad-0.1.0-arm64.apk) | [ZIP](https://github.com/loveElysia123456/QingPin-Pad/releases/download/v0.1.0/QingPin-Pad-0.1.0-source.zip) |
