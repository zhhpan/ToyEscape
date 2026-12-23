# <img src="launcher/src/main/res/mipmap-mdpi/app_icon.png" width="42" alt=""> 玩具越狱夜

**主人睡着了。今晚，整座房子都归玩具了。**

这是一款为 PICO Space Pro 设计的 VR 探索游戏。圣诞夜，你变成了一个只有 10 厘米高的小玩具。沙发成了山，火车绕着圣诞树爬升，厨房的瓷盆底下还藏着一片极光海。

![玩具越狱夜：从玩具火车旁抬头看巨大的橘猫](docs/images/cover.jpg)

## 第一站，给橘猫烤块姜饼

1. 抬起左腕，点 **传送**，在立体地图上选厨房的姜饼工坊。
2. 双手握住擀面杖，来回擀平面团。用模具压出小人，把饼坯放上烤盘，拉开炉门，推入烤盘再关门。
3. 等 6 秒。听到「叮」就伸手抓，刚出炉的姜饼人会跑！按左手 **X** 打开背包，把它放进空槽。
4. 回客厅找大橘猫，把姜饼递到它嘴边。空手摸摸下巴，听它打呼噜。

## 三间房，12 个互动站点

没有固定的游玩顺序。想先逛一圈，可以去站台拍响黄铜铃，等蒸汽火车停稳后上车，拧开驾驶台的「自动观光」。

| 厨房 · 冰湾核桃艇 | 客厅 · 飞天扫帚 |
| :--- | :--- |
| ![核桃艇驶入鱼群与拐杖糖拱门之间](docs/images/lagoon.jpg) | ![骑扫帚从客厅上空穿过金环](docs/images/broom.jpg) |
| 双桨后划前进，反划倒船。拉下右舷的黄铜杆潜入水底，推回去就能上浮。 | 从立架抓起扫帚，或从背包召唤。握杆指向金环，扣任一手扳机起飞，按 **A** 加速。 |
| **桌面竞速** | **圣诞武器剧场** |
| ![玩具赛车的立体八字赛道和跳台](docs/images/race.jpg) | ![胡桃夹子士兵手持武器迎战发条巨龙](docs/images/theatre.jpg) |
| 拿起遥控器，右扳机加速，右摇杆转向。弯中漂移蓄能，出弯回正加速冲上跳台。 | 用任一摇杆移动爪子，扣扳机抓武器，连按加快回升。把武器交给小士兵，打赢巨龙后别忘了去出货口领奖。 |

还有些玩法需要把两个地方连起来。比如在七音小镇录满两轨，取下唱片，带到月光茶会的留声机上播放。

## 手柄速查

| 想做什么 | 怎么操作 |
| :--- | :--- |
| 走动与转身 | 前推左摇杆，沿弧线瞄准后松开瞬移；左右拨右摇杆，每次转身 30°。 |
| 查看当前玩法 | 抬起左腕点「帮助」，或按左手菜单键。面板会随所在站点或载具切换说明。 |
| 换房间 | 抬起左腕点「传送」，在三维微缩屋里选站点。 |
| 随身携带道具 | 按左手 **X** 打开背包。手持道具触碰空槽存入，点已有道具取出。 |
| 安全离开载具 | 长按右手 **B** 约 0.6 秒，安全下车、返回码头或降落。 |

## Android 工程

本仓库用于 [PICO Vibe Lab](https://developer-cn.picoxr.com/document/distribute/upload-to-vibelab/) 发布，参加 [「圣诞空间奇境」征集赛](https://bbs.picoxr.com/post/7715843220747698191)。这里提供的是 **Unity 导出的 Android Gradle 工程**，不是可用 Unity Hub 打开的场景和 C# 源工程。

- **版本**：`0.1.1`（`versionCode 1`） · **应用 ID**：`io.github.zhhpan.toyescape`
- **运行环境**：Unity `6000.3.30f1`、PICO XR SDK `6.3.2`、Android `arm64-v8a`、IL2CPP。
- **工程结构**：[launcher](launcher/) 是启动模块；[unityLibrary](unityLibrary/) 包含游戏资源、运行库和 XR 配置。[预编译清单](.vibelab-prebuilt.json) 记录了 IL2CPP 和元数据的校验值。

### 本地构建

安装对应版本 Unity 的 Android Build Support、OpenJDK 17、Android SDK 36、Build Tools 36.0.0 和 NDK `27.2.12479018`。如果安装目录不同，请在本地调整 [gradle.properties](gradle.properties) 中 SDK、NDK、JDK 的路径，以及 [launcher](launcher/build.gradle) 和 [unityLibrary](unityLibrary/build.gradle) 中的 `ndkPath`。

在仓库根目录用 PowerShell 调用 Unity 自带的 Gradle 9.3.1，无需另装 Gradle 或生成 `gradlew`：

```powershell
$paths = ConvertFrom-StringData (Get-Content gradle.properties -Raw)
$env:JAVA_HOME = $paths['unity.jdkPath']
$env:ANDROID_HOME = $paths['unity.androidSdkPath']
$env:ANDROID_SDK_ROOT = $env:ANDROID_HOME
$jar = Join-Path (Split-Path $env:JAVA_HOME) 'Tools/gradle/lib/gradle-launcher-9.3.1.jar'
& "$env:JAVA_HOME/bin/java.exe" -cp $jar org.gradle.launcher.GradleMain :launcher:assembleRelease --console=plain --no-daemon
```

APK 输出到 `launcher/build/outputs/apk/release/`。工程复用预编译的 `libil2cpp.so`，日志中的 `:unityLibrary:buildIl2Cpp SKIPPED` 是预期行为。本地 Release 使用导出模板的调试签名，仅供验证；Vibe Lab 由平台签名。详见 [PICO 工程要求](https://developer-cn.picoxr.com/document/distribute/pico-vibelab-requirements/)。
