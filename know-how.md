# 网盘资源搜索 Know-how

[SKILL.md](SKILL.md) 的补充手册：如何解析 `pan_drama_search.py` 返回结果，如何按三级优先级排序输出。

---

## 一、搜索结果 JSON 数据结构

`pan_drama_search.py search` 返回的 JSON：

```json
{
  "ok": true,
  "data": {
    "show": "绝命毒师",
    "results": [
      {
        "url": "https://pan.quark.cn/s/xxxx",
        "note": "绝命毒师 Breaking Bad 1080p BluRay x265 全五季 中英字幕",
        "disk_type": "quark",
        "password": "",
        "validation": { "status": "valid", "stoken": "...", "pwd_id": "..." },
        "files": {
          "detail": {
            "files": [
              { "file_name": "Breaking.Bad.S01E01.1080p.BluRay.x265.mkv", "size": 3500000000, "dir": false },
              { "file_name": "Breaking.Bad.S01E01.1080p.BluRay.x265.zh.srt", "size": 80000, "dir": false },
              ...
            ]
          }
        },
        "subtitle_analysis": {
          "score": 75,
          "subtitle_mode": "paired",
          "mkv_count": 62,
          "subtitle_count": 62,
          "video_count": 62,
          "sample_files": ["Breaking.Bad.S01E01.1080p.BluRay.x265.mkv", ...]
        },
        "score": { "total_score": 95, "confidence": "high", ... }
      }
    ]
  }
}
```

### 关键字段说明

| 字段 | 用途 |
|------|------|
| `url` | 网盘分享链接 |
| `disk_type` | 网盘类型：quark / aliyun / baidu / xunlei / 123 / 115 / tianyi / uc |
| `note` | 分享标题/描述，从中提取画质信息 |
| `validation.status` | `valid` = 有效 / `locked` = 需提取码 / `expired` = 已失效 |
| `validation.password` | 提取码（如果有） |
| `files.detail.files[]` | 分享内的文件列表（仅夸克/阿里会拉取） |
| `subtitle_analysis.subtitle_mode` | `paired` = 有配对字幕 / `external` = 有字幕文件 / `mkv_unverified` = 仅 MKV |
| `subtitle_analysis.subtitle_count` | 字幕文件数量 |

### 网盘标签映射

| disk_type | 中文标签 |
|-----------|----------|
| quark | 夸克 |
| aliyun | 阿里 |
| baidu | 百度 |
| xunlei | 迅雷 |
| 123 | 123盘 |
| 115 | 115 |
| tianyi | 天翼 |
| uc | UC |
| others | 网盘 |

---

## 二、三级分类逻辑

### 一级判定：视频 + 字幕捆绑

**条件**（满足任一即可）：

1. `subtitle_analysis.subtitle_mode` 为 `"paired"` 或 `"external"`，且 `subtitle_count > 0`
2. `subtitle_analysis.sample_files` 中同时有 `.mkv`/`.mp4` 和 `.srt`/`.ass` 且文件名同名

**Agent 判断时还要看**：
- 文件列表中是否有同名的视频和字幕文件（如 `xxx.mkv` + `xxx.zh.srt`）
- 如果有，说明下载后外挂字幕即可直接用

**输出提示**：标注「同分享内有配对字幕，下载后直接外挂即可」。

### 二级判定：MKV 文件

**条件**：
- `subtitle_analysis.mkv_count > 0`，或
- `files.detail.files[]` 中有 `.mkv` 结尾的文件

**Agent 需要做的事**：
1. 统计所有 MKV 文件的文件名和大小
2. 从 `note` 和文件名中提取画质/来源/编码信息（见下方关键词表）
3. 按画质排序（4K > 1080p > 720p > 480p）
4. 同画质下按来源排序（REMUX > BluRay > WEB-DL > HDTV）
5. 选一个最佳推荐，说明推荐理由
6. 列出其他 MKV 版本，对比说明区别

### 三级判定：其他视频格式

**条件**：
- `files.detail.files[]` 中有 `.mp4` / `.avi` / `.ts` / `.m2ts` 等非 MKV 视频文件
- 或者 `note` 中标明了这些格式

**Agent 需要做的事**：
1. 列出非 MKV 的视频资源
2. 标注格式类型
3. 简单说明与 MKV 版本的区别

---

## 三、画质 & 文件大小对照参考

### 典型单集文件大小（1080p）

| 来源 + 编码 | 40分钟单集 | 2小时电影 |
|------------|-----------|----------|
| BluRay REMUX x264 | 5–8 GB | 25–40 GB |
| BluRay x265 | 1.5–3 GB | 6–12 GB |
| BluRay x264 | 3–5 GB | 12–20 GB |
| WEB-DL x265 | 1–2.5 GB | 4–10 GB |
| WEB-DL x264 | 2–4 GB | 8–15 GB |
| HDTV x264 | 1–2 GB | 4–8 GB |

### 体积合理性判断

- 4K REMUX → 单集约 8–15 GB，电影 40–80 GB
- 4K x265 → 单集约 3–6 GB，电影 15–25 GB
- 1080p BluRay x265 → 单集约 1.5–3 GB
- 1080p WEB-DL x264 → 单集约 2–4 GB
- 如果大小明显低于以上范围 → 可能是低码率/二次压制版本

---

## 四、推荐逻辑

### 推荐原则

按以下优先级选最佳推荐：

1. **画质最高** → 4K > 1080p > 720p
2. **来源最好** → REMUX > BluRay > WEB-DL > HDTV
3. **编码更优** → x265（同画质体积小）> x264（兼容性好）
4. **体积合适** → 单集 1.5–4 GB 是合理范围
5. **链接有效** → `validation.status == "valid"` 优先

### 推荐话术模板

```
🏆 推荐 #N：[画质] [来源] [编码] 版本
理由：[一句话说清为什么选它]
如果你 [其他需求]，可以选 #M [说明替代方案]
```

### 对比模板

```
#N vs #M：[区别点]
- 画质：#N 是 [xxx]，#M 是 [yyy]
- 体积：#M 比 #N [大/小] [X] 倍
- 适用场景：#N 适合 [xxx场景]，#M 适合 [yyy场景]
```

---

## 五、常见搜索场景

### 场景 A：搜电影

```
用户：「帮我找《奥本海默》网盘资源」
```

Agent 行为：
1. Query 泛化：`奥本海默` / `Oppenheimer`，各试一次
2. 搜索参数：不加 `--season` / `--episode`
3. 输出：按三级分类排列，推荐最佳画质版本

### 场景 B：搜剧（未指定季）

```
用户：「帮我找《风骚律师》」
```

Agent 行为：
1. 先广搜一次看结果
2. 如果有全集分享 → 直接分析输出
3. 如果结果按季分散 → 逐季搜，分季展示

### 场景 C：搜剧（指定季集）

```
用户：「帮我找《绝命毒师》第一季」
```

Agent 行为：
1. Query 保持 `绝命毒师`，不加 `S01E01`
2. 用户口语「第一季」进 `--keyword`
3. 输出时侧重第一季资源

### 场景 D：只搜指定网盘

```
用户：「帮我找夸克上的《黑暗荣耀》」
```

Agent 行为：
1. 加 `--drives quark`
2. 其他逻辑不变

---

## 六、坑 & 处理

| 坑 | 处理 |
|----|------|
| 分享标题写「内封」实际没有 | 不做担保，提醒用户「标题写内封但未验证，请下载后自行确认」 |
| 链接 expired | 丢弃，不展示 |
| 文件大小无法获取 | 标注「大小未知」，不写假数据 |
| 全集分享但没单集文件列表 | 按 note 中标明的信息输出，标注「合集，单集大小待确认」 |
| MKV 和其他格式混在一个分享 | 分别归类到对应级 |
| 搜索结果为空 | 提示换关键词、检查 PanSou 可用性 |
| 字幕分析和文件列表不一致 | 以文件列表为准，`subtitle_analysis` 仅供参考 |

---

## 七、与原有 Skill 的区别

| | pan-drama-subtitle-search（原） | pan-resource-search（新） |
|---|---|---|
| 用途 | 学外语，找视频+字幕对轴 | 找视频资源，按画质推荐 |
| 字幕搜索 | ✅ 搜 OpenSubtitles + 配对 | ❌ 不搜字幕 |
| 输出重点 | 字幕匹配度、版本校对 | 画质对比、体积分析 |
| 输出结构 | 三段（同分享字幕 / 配对字幕 / MKV内封） | 三段（字幕捆绑 / MKV推荐 / 其他格式） |
| 推荐逻辑 | 无 | 基于画质+大小选最佳 |
| 搜索脚本 | 相同 | 相同（复用 pan_drama_search.py） |
