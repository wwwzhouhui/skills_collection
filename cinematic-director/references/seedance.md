# 火山引擎 Seedance / Seedream 模型与拍摄规范

本模块将导演的镜头设计落地为火山引擎剧创 / 火山方舟（Ark）可执行的参数、模式与提示词。模型 ID 带日期后缀，上线生产前可在控制台复核最新型号；调用脚本见 [ark-media.mjs](../scripts/ark-media.mjs)。

## 一、模型选型矩阵

### 1. 视频模型（Seedance 系列）

Seedance 是**纯视频模型**，不直接生图；需要先出首帧或参考图时，配合同平台的 Seedream 系列。

| 需求定位 | 推荐 Model ID | 分辨率 | 时长 | 参考上限 | 关键特性 |
|---|---|---|---|---|---|
| **默认首选（主力/长镜/全模态）** | `doubao-seedance-2-5-260628` | 480p / 720p / 1080p / 4K | 4–30s 或 -1 | 图 30 / 视频 10 / 音频 10 | 支持 `draft` 480p 试片、可带音频入参、`return_last_frame`、编辑/延长 |
| **快速试片 / 控成本** | `doubao-seedance-2-5-flash-261115` | 480p / 720p | 4–30s 或 -1 | 图 10 / 视频 5 / 音频 5 | 2.5 同代能力，成本更低（不支持 `draft` 复用） |
| **2.0 稳定生产 / 4–15s 短镜** | `doubao-seedance-2-0-260128` | 480p / 720p / 1080p / 4K | 4–15s 或 -1 | 图 9 / 视频 3 / 音频 3 | 仅音频参考不可单用，须配图或视频 |
| **2.0 批量低成本档** | `doubao-seedance-2-0-fast-260128` / `doubao-seedance-2-0-mini-260615` | 480p / 720p | 4–15s | 图 9 / 视频 3 / 音频 3 | 适合大批量分镜粗剪验证 |

> 即将下线型号（`doubao-seedance-1-0-pro-250528`、`doubao-seedance-1-0-pro-fast-251015`）不用于新项目。

### 2. 图片模型（Seedream 系列）

| 需求定位 | 推荐 Model ID | 尺寸档位 | 参考图上限 | 关键特性 |
|---|---|---|---|---|
| **默认首选（角色/分层/精修）** | `doubao-seedream-5-5-261028` | 1K / 1.5K / 2K | 10 | 支持分层拆分（≤99层）、原生 RGBA、交互编辑 |
| **高并发 / 低成本分镜草图** | `doubao-seedream-5-0-flash-260915` | 1K / 1.5K / 2K | 10 | 性价比档，单次一图 |
| **高画质静态关键帧** | `doubao-seedream-5-0-pro-260628` | 1K / 1.5K / 2K | 10 | 支持分层（≤16层），单次一图 |

> 即将下线型号（`4-0`、`4-5`、`5-0-lite`）不用于新项目；新主力档按“单次调用出一图”设计。

## 二、模式互斥与硬约束

**首帧、首尾帧、全模态参考三种模式互斥，不能混用。**

| 创作模式 | 输入条件 | 硬约束与注意事项 |
|---|---|---|
| **文生视频** | 仅文本提示词 | 显式指定 `--ratio`（如 `16:9` / `9:16`）与 `--dur`，避免默认值漂移 |
| **单首帧生视频** | 1 张 `first_frame` | 画面比例跟随首帧，`ratio` 须为 `adaptive` |
| **首尾帧生视频** | `first_frame` + `last_frame` | `ratio` 须为 `adaptive`；提示词必须写清两帧之间的关键动作因果 |
| **全模态参考** | `reference_image` / `reference_video` / `reference_audio` | 2.0 系列不能只给音频；2.5 视频/音频单条 2–30s、累计 ≤30s |
| **视频编辑 `edit`** | 必须 ≥1 个 `reference_video`（仅 2.5 支持 `task_type=edit`） | `ratio=adaptive`、`duration=-1`、源片 4–30s；提示词须含“编辑/替换/增加/删除” |
| **视频延长 `extend`** | 必须 1 个 `reference_video`（仅 2.5 支持 `task_type=extend`） | `ratio=adaptive`、`duration` 填**新增**时长；提示词须含“延长/续写” |

## 三、Seedance 提示词核心规则

1. **长度控制**：中文建议 ≤500 字，英文 ≤1000 词；超出不会报错，但模型会丢失中后段细节。
2. **素材 `@` 引用语法**：写成 `@图像1`、`@视频1`、`@音频1`，且必须在句中**写明用途**，禁止只写“参考@图像1”：
   - 人物：`参考@图像1 的人物形象，保持五官与发型不变`
   - 服装/道具：`穿着@图像2 的深灰风衣` / `手持@图像3 的铜钥匙`
   - 场景/运镜/节奏：`场景参考@图像4` / `参考@视频1 的推镜轨迹` / `背景音乐参考@音频1`
3. **对白与声音**：台词用双引号 `"..."` 包住，标明说话人与情绪；需要纯画面无声时，显式关闭 `generate_audio`（`--no-audio`）。
4. **10 秒以上长镜分段**：时长 ≥10s 时，按时间段拆写（如 `0-3秒：... 3-7秒：... 7-12秒：...`），每段只写该时段内**新增**的动作与镜头变化，不重复描述首帧静态内容。

## 四、高发避坑清单（成本与可控性）

| 风险项 | 默认行为 | 导演规范做法 |
|---|---|---|
| **图片水印** | Seedream `watermark` 默认 `true` | 正式分镜首帧与资产图必传 `--no-watermark` |
| **视频音频** | Seedance `generate_audio` 默认 `true` | 不需要模型配音/音效时必传 `--no-audio`，避免多算音频 token |
| **时长漂移** | 2.5 `duration` 默认 `-1`（自动） | 分镜排时明确后，显式传入 `--dur <秒数>` |
| **画幅漂移** | `ratio` 默认 `adaptive` | 纯文生视频明确指定 `16:9` / `9:16` / `21:9`；图生视频在 Seedream 出图阶段先定死像素比例 |
| **链接与任务过期** | 下载链接 24h 失效；普通任务 7 天 / `draft` 14 天 | 生成后立即下载到本地目录；`draft` 试片确认后及时用 `--draft-from` 转正式片（注意仅 `doubao-seedance-2-5-260628` 支持 `--draft`，`2.5-flash` 和 `2.0` 不支持） |
| **写实人脸误判隐私** | 清晰、高光照的写实近景/中景人脸图容易触发 `PrivacyInformation` 拦截 | 实拍/写实人像优先用微暗调、侧影、背影起镜，或采用风格化/电影胶片质感降低真人照片感；也可改用纯文生视频或平台已授权角色资产 |
| **本地文件限制** | 图片支持本地路径（脚本转 base64）；视频/音频须为公网 URL | 提示词与参数单中区分本地图路径与公网音视频 URL |

## 五、标准执行与脚本调用

脚本位于 `scripts/ark-media.mjs`（零依赖 Node，读取环境变量 `ARK_API_KEY` 或 `.env`）。

```bash
# 1. Seedream 出首帧（定死 16:9 像素，去水印）
node scripts/ark-media.mjs img --prompt "28岁女性站在雨夜霓虹街口，中景，85mm浅景深，留出右侧运动空间" --size 2048x1152 --no-watermark --out ./out

# 2. Seedance 2.5 480p 草稿试片（校验动作与节奏）
node scripts/ark-media.mjs vid --prompt "画面中的人物先眨眼，再缓缓抬头看向右侧雨幕，镜头缓慢推近" --first ./out/frame.jpeg --dur 5 --draft --no-audio --out ./out

# 3. 试片满意后，用 draftId 一键转 1080p 正式片（并可加 --return-last-frame 供下一镜接镜）
node scripts/ark-media.mjs vid --draft-from <draftId> --res 1080p --return-last-frame --out ./out

# 4. 仅校验请求体与参数互斥（不扣费，无 API Key 也可运行）
node scripts/ark-media.mjs vid --prompt "..." --first ./out/frame.jpeg --dur 5 --dry-run
```

## 六、常见报错速查

| 报错 / 现象 | 原因 | 处理 |
|---|---|---|
| `InvalidParameter.TaskTypeMismatch` | 提示词意图与 `task_type` 不匹配 | 编辑加“编辑/替换/删除”等词，延长加“延长/续写” |
| `InvalidParameter.TaskTypeConstraint` | 参数组合违规（如 `edit` 传了 `duration != -1`） | 按第二节互斥表修正参数，先用 `--dry-run` 预检 |
| `InputImageSensitiveContentDetected.PrivacyInformation` | 输入首帧/参考图包含清晰写实人脸，被风控判定为疑似真人肖像（不扣费） | 改用侧影/背影/暗调构图、增加风格化/胶片质感，或改用纯文生视频/平台已授权角色资产 |
| `401` / `AuthenticationError` | `ARK_API_KEY` 未配置或失效 | 在环境变量或 `.env` 配置有效 Key |
| `403` / 模型未开通 | 对应 Seedance / Seedream 型号未开通 | 在火山方舟控制台开通对应模型 |
| 任务 `failed` | 内容安全拦截或参考素材不合规 | 读取 `error.message`，调整敏感表述或更换素材 |
