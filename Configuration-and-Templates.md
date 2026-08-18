# 配置文件与命名规则 (Configuration & Templates)

本文档介绍 BBDown 配置文件的编写规范以及输出文件名模板变量的使用方法。

---

## 1. 配置文件 `BBDown.config`

为了避免每次在命令行输入长串参数，BBDown 支持读取本地配置文件。

### 加载规则
- **默认路径**：程序会优先读取可执行文件同目录下的 `BBDown.config`。
- **自定义路径**：可在执行时通过 `--config-file <path>` 指定其他路径的配置文件。
- **优先级**：命令行显式传入的参数会覆盖配置文件中的同名选项。
- **注意**：子命令（如 `serve`、`live`、`article`、`sub`）不会加载 `BBDown.config` 中的主下载参数。

### 配置文件语法
1. 每一行一个配置项。
2. 以 `#` 开头的行视为注释，会被程序忽略。
3. 带有参数的选项（如 `--file-pattern`），其参数值**必须换行写在下一行**。
4. 无参数的布尔开关（如 `--download-danmaku`）直接单独写一行。

### 配置文件完整示例

```config
# ========================================================
# BBDown 个人常用配置文件
# ========================================================

# 1. 默认画质与编码优先级
--dfn-priority
8K 超高清, 1080P 高码率, HDR 真彩, 杜比视界, 1080P 高清

--encoding-priority
hevc,av1,avc,flac,eac3,m4a

# 2. 单 P 与多 P 文件命名格式
--file-pattern
[<publishDate>] <videoTitle> [<dfn>]

--multi-file-pattern
<videoTitle>/[P<pageNumberWithZero>] <pageTitle> [<dfn>]

# 3. 多分 P 之间的请求等待间隔 (秒)
--delay-per-page
2

# 4. 自动下载弹幕
--download-danmaku

# 5. 指定网络重试策略
--retry-count
5

--retry-delay
2000

# 6. 多线程分片大小 (MB)
--thread-segment-size
20
```

---

## 2. 输出文件名变量模板

通过 `-F`（`--file-pattern`）和 `-M`（`--multi-file-pattern`），你可以使用预设的变量占位符自定义保存的文件名及目录层级结构。

### 内置占位符列表

| 占位符代码 | 含义说明 | 示例结果 |
| :--- | :--- | :--- |
| `<videoTitle>` | 视频总标题 / 番剧总标题 | `全网最强教程` |
| `<pageTitle>` | 当前分 P 标题（单 P 视频与总标题一致） | `第1集 基础入门` |
| `<pageNumber>` | 当前分 P 序号（自然数数字） | `1`、`12` |
| `<pageNumberWithZero>` | 当前分 P 序号（自动根据总数补零对齐） | `01`、`002` |
| `<bvid>` | 视频 BV 号 | `BV1qt4y1X7TW` |
| `<aid>` | 视频 AV 号 (数字) | `170001` |
| `<cid>` | 当前分 P 对应的 CID (数字) | `22334455` |
| `<dfn>` | 视频实际下载画质描述 | `1080P 高码率`、`4K 超清` |
| `<res>` | 视频实际分辨率 | `1920x1080`、`3840x2160` |
| `<fps>` | 视频实际帧率 | `60`、`30` |
| `<videoCodecs>` | 实际选中的视频编码 | `hevc`、`avc`、`av01` |
| `<videoBandwidth>` | 视频码率 | `6000kbps` |
| `<audioCodecs>` | 实际选中的音频编码 | `flac`、`mp4a.40.2` |
| `<audioBandwidth>` | 音频码率 | `320kbps` |
| `<ownerName>` | 视频 UP 主昵称（番剧/电影模式下为空） | `老师好我叫何同学` |
| `<ownerMid>` | 视频 UP 主 UID | `163637592` |
| `<publishDate>` | 视频发布时间（格式 `yyyy-MM-dd_HH-mm-ss`） | `2024-05-01_12-00-00` |
| `<apiType>` | 本次解析使用的 API 类型 | `WEB`、`TV`、`APP`、`INTL` |

---

## 3. 经典命名与目录结构推荐

### 示例 A：按 UP 主归档多 P 视频
```bash
BBDown -M "<ownerName>/<videoTitle>/[P<pageNumberWithZero>] <pageTitle>" <URL>
```
**产出路径效果**：
```
何同学/
  数码新品开箱合集/
    [P01] 手机测评.mp4
    [P02] 平板测评.mp4
```

### 示例 B：归档番剧（包含画质与编码后缀）
```bash
BBDown -M "<videoTitle>/[E<pageNumberWithZero>] <pageTitle> [<dfn>][<videoCodecs>]" -p ALL <URL>
```
**产出路径效果**：
```
间谍过家家/
  [E01] 任务目标 [<1080P 高码率>][hevc].mp4
  [E02] 寻找妻子 [<1080P 高码率>][hevc].mp4
```
