# Bangumi 角色中文名增强

> **维护者**: ssabv (fork from [honue/MediaInfoKeeper](https://github.com/honue/MediaInfoKeeper))
> **上游基准版本**: v1.7.6.5 (honue, `f11c922`) + 后续修复 `90291e2`（`upstream/master`，标签 `v1.7.6.6-beta.1`）
> **分支版本**: v1.7.6.5-bangumi（`AssemblyVersion` / `FileVersion`: `1.7.6.5`）

---

## 功能说明

从 [Bangumi](https://bgm.tv) 获取动漫/电影角色的中文名，写入 Emby 元数据。

### 搜索策略（源语言优先）

| 原始语言 | 搜索关键词 | 降级策略 |
|----------|-----------|----------|
| `zh` (国漫) | 中文标题 | 英文标题 |
| `ja` (日漫) | 日文 OriginalTitle | 英文标题 |
| 其他 (美漫等) | 英文标题 | — |

### 国漫额外增强

国漫 (`originalLanguage == "zh"`) 时额外获取声优在 Bangumi 的别名（简体中文名等），与 TMDB 角色-声优映射交叉匹配，提高命中率。

### 多季分季（系列链）

TMDB 一部剧集对应多个 Bangumi 条目（每季/每クール各一条，如无职转生、Re:Zero）。处理方式：

1. 搜索命中**锚点条目**后，沿 Bangumi 关联关系（`GET /v0/subjects/{id}/subjects`）BFS 爬取整条系列链——**只认 `type=2`(动画) 的「续集」「前传」**，剧场版/衍生/不同世界观一律不爬；链上限 40 条防失控
2. 逐条目取开播日期（`GET /v0/subjects/{id}` 的 `date`），与 TMDB 各季 `air_date` **就近归属**（播出日期匹配不上时也兜底到最近的季；无日期的沿链条跟随上一个条目）
3. 每季把归属条目的角色列表**合并**成该季专属索引（`IndexCache` key = `tmdbId:季号` 结构），该季无归属条目时用全系列合并索引兜底
4. 全部请求进进程缓存，一部剧只拉一次

### 角色匹配优先级

1. 角色英文名（Bangumi 别名）→ 中文名
2. **角色名精确匹配**（Bangumi 原名/简体中文名 → 显示名）——治「声优反查抢错角色」：罗小黑战记里山新配 5 个角色，并发构建时 `山新` 键被阿根先占导致主角匹配成配角；现在 TMDB role「罗小黑」直接精确命中
3. 声优反查兜底：该声优只配一个角色 → 直接用；**配多个角色 → 按 Bangumi characters 返回顺序（主角 type=1 在前）取前两个拼接**，例：山新 → `罗小黑/罗小白`

### 日文角色名机翻兜底（DeepL，三级链路）

匹配后仍未拿到中文名、且角色名含日文假名的，用 **DeepL** 机翻成中文，**目标恒为 zh-Hans，只翻角色名（`person.Role`），绝不动声优名**。三级链路依次尝试，全失败 → **回退日文名**（Bangumi 的日文名，不是 TMDB 原文）；完全未命中 → 保留 TMDB 原文：

1. **内置默认反代** `https://translate.942695.xyz`（自建 CF Worker，服务端持有 DeepL key，走官方 `api-free.deepl.com` 配额，CF 出口稳定不受家宽 IP 限流影响）——「机翻接口地址」留空时默认使用
2. **DeepL 官方 API 直连** `api-free.deepl.com/v2/translate`（`DeepL-Auth-Key` 认证）——key 内置（XOR+Base64 混淆存储，非明文），可在「DeepL API Key」配置项自填覆盖；家宽直连该域名可能被干扰
3. **DeepL oneshot 匿名兜底**（`oneshot-free.www.deepl.com/v1/translate`，iOS 客户端同款请求，DeepLX 同配方，无 key）——低峰期可用，高峰期 429

进程级缓存：成功与失败都缓存，同一个角色名在 Emby 进程存续期内只翻译一次，多集共享（重启 Emby 后清零重翻）。Worker 源码在仓库外 `emby-tools/worker.js`。

### 幕后职务词中文映射

幕后人员（Director/Writer/Producer 等）`PersonInfo.Role` 里的英文职务词用**静态硬编码表**翻译成中文：`Director→导演`、`Producer→制片人`、`Series Composition→系列构成`、`Novel→原著` 等 40+ 词条。不查 Bangumi、不发任何请求；只改 Role 显示词，`Type` 保持 Emby 原值（导演/编剧栏分组不受影响）。TMDB 数据本身带这些英文职务词，无需外部数据源。

### 配置项

| 配置 | 位置 | 默认值 | 说明 |
|------|------|--------|------|
| 启用 Bangumi 角色中文名增强 | 元数据设置页 | `false` | 总开关 |
| Bangumi API 地址 | 元数据设置页 | 空 (使用 `https://api.bgm.tv`) | 镜像地址 |
| 已是中文名不替换 | 元数据设置页 | `false` | 角色名已含中文则跳过 |

### 计划任务

- **名称**: `Bangumi 角色中文名增强`
- **分类**: `Auto-MediaInfoKeeper`
- **触发**: 手动（无默认触发器）
- **媒体库范围**: 可配置多选，留空 = 全部
- **执行逻辑**: 获取范围内含 TMDB ID 的 Series/Movie（按 TMDB ID 去重），逐个触发元数据刷新

### 关键修复：剧集级联刷新

计划任务通过 `MetaDataRunner.RefreshMetaDataAsync` 刷新 Series 时，**必须**设置 `MetadataRefreshOptions.Recursive = true`，否则 Emby 不会级联刷新子项 Episode。

根本原因：`MetaDataRunner.cs` 中 `ShouldExpandRecursive` 同时检查 `options.Recursive` 和 `HasRecursiveChildRefreshWork`，缺少其一就不会进入 `RefreshRecursiveFolderAsync`：

```csharp
var options = new MetadataRefreshOptions(...)
{
    Recursive = true,            // 必须设置！否则剧集不刷新
    MetadataRefreshMode = MetadataRefreshMode.FullRefresh,
    // ...
};
```

---

## 集图片默认使用无语言（fork 私有）

> 开关：元数据设置页 → TMDB 组 →「集图片默认使用无语言」，`MetaDataOptions.EnableEpisodeNeutralImage`，默认 `false`

把**集（Episode）**远程图片结果里的无语言版本稳定排到最前，让 Emby 默认采用无文字版图片，同时保留其余语言图片可选。

### 为什么是重排而不是改语言偏好

Emby 向 TMDB 请求图片时用的是 `include_image_language={首选图片语言},null` —— 首选语言和无语言（`null`）**本来就在同一个结果集里**。所以不需要动语言偏好，只要对结果做一次稳定分区、把无语言排到前面即可：

- **不改变可选范围**：图片选择器里其它语言仍然可选，不会出现「某集一个图都没有」
- **不改动库级设置**：`LibraryOptions.PreferredImageLanguage` 保持原样，避免污染全局库配置
- **与「优先原语言海报」兼容**：那个补丁走 prefix 改入参（并复制 `LibraryOptions` 防污染），本补丁走 postfix 改结果，两者可同时开启

### 挂载点与实现

- 目标方法：`Emby.Providers.Manager.ProviderManager.GetAvailableRemoteImages` 的**两个重载**（4 参 sync / 5 参含 `IDirectoryService` 的 async），使用 `HarmonyPostfix`
- 只处理 `item is Episode`，其它条目类型直接放行
- 通过 `ref Task<IEnumerable<RemoteImageInfo>> __result` 替换返回值：await 原任务后做一次稳定分区（无语言在前，其余保持原有相对顺序），返回物化后的 `List<RemoteImageInfo>`
- 无语言判据：`string.IsNullOrWhiteSpace(image.Language)`
- 无语言数量为 0、或等于总数时直接返回原列表，不做多余改动
- Harmony 实例 `mediainfokeeper.episodeneutralimage`，hook 只装一次；`Configure` 只翻 `isEnabled` 标志 → **运行时开关不需要重启，也不需要重装补丁**
- 命中重排时打 debug 日志：`EpisodeNeutralImage 重排：item=...，无语言=N，总数=M`

### 注意

只影响**远程图片列表的获取**，不改已落盘的本地图片 —— 开启后需要**重新刷新集的图片**才看得到效果。

---

## 原语言海报改为结果重排（fork 私有）

> 开关：元数据设置页 → TMDB 组 →「优先原语言海报」，`MetaDataOptions.EnableOriginalPoster`，默认 `false`

`Patch/MetaData/OriginalPoster.cs` **本来是纯上游文件，fork 改过**。上游（以及 fork 的旧版本）用的是 prefix 劫持请求参数：

```csharp
// 旧实现（已废弃）
query.IncludeAllLanguages = false;                          // ← 会覆盖调用方
libraryOptions = CopyLibraryOptions(libraryOptions);
libraryOptions.PreferredImageLanguage = originalLanguage;   // ← 会替换库偏好
```

**这个实现的副作用（就是线上遇到的故障）**：原语言能解析出来，但**图片搜不出来**。

原因：Emby 把 `PreferredImageLanguage` 拼进 TMDB 的 `include_image_language=` 参数，等于把本次图片请求**收窄到只认这一个语言**；一旦 TMDB 上该作品没有这个语言的图，结果就是空的。同时 `IncludeAllLanguages = false` 是**无条件覆盖**，而手动「编辑图片」里勾选「所有语言」正是通过这个开关表达意图的 —— 于是手动搜索也被一起掐死。两个副作用叠加，表现就是「有原语言，但搜不出图」。

**fork 的改法**：改为「prefix 放开过滤 + postfix 重排结果」，两步缺一不可。

- 目标方法不变（`ProviderManager.GetAvailableRemoteImages` 的两个重载）
- **prefix**：`query.IncludeAllLanguages = true`
- **postfix**：经 `ref Task<IEnumerable<RemoteImageInfo>> __result` 替换返回值 —— await 原任务后把 `Language` 等于原语言的图片稳定排到最前，其余保持 Emby 原有相对顺序
- **完全不再改动** `libraryOptions`（`CopyLibraryOptions` 这个反射辅助方法随之删除）
- 命中数为 0、或等于总数时原样返回；debug 日志：`OriginalPoster 重排：item=...，原语言=xx，命中=N，总数=M`

### 为什么必须两步（基于 Emby 4.10.0.40 反编译结论）

1. **TMDB 侧不受 `PreferredImageLanguage` 影响**。`MovieDbSeriesImageProvider.FetchImages` 调
   `EnsureSeriesInfo(providerId, null, ct)`、`MovieDbEpisodeImageProvider.GetImages` 调
   `GetEpisodeInfo(..., null, ...)` —— language 传 `null`，`AddImageLanguageParam` 因此**不附加**
   `include_image_language`，TMDB 返回该作品的**全部语言图片**。两个 Provider 里还都有
   `_ = options.LibraryOptions;`，显式丢弃库配置。**所以改 `PreferredImageLanguage` 根本改不到 TMDB 请求**，
   它只影响下面这条本地过滤 —— 这才是旧实现失效的根因。
2. **真正决定列表内容的是 Emby 的本地过滤**（`ProviderManager.GetAvailableRemoteImages`）：
   ```csharp
   if (preferredImageLanguages.Length != 0 && !query.IncludeAllLanguages)
       results = results.Where(i => string.IsNullOrEmpty(i.Language) || ContainsLanguage(preferredImageLanguages, i.Language));
   ```
   默认（自动刮削）`IncludeAllLanguages = false` → 列表被收窄成「首选图片语言 + 无语言」，
   **原语言图片被丢掉**，postfix 无东西可排；手动「编辑图片」勾选「所有语言」时该值为 true，本来就是全量。
   置 true 即跳过这条过滤 —— `IncludeAllLanguages` 在整个 `Emby.Providers` 里**只被这一处读取**，副作用可控。
3. **选图按列表顺序**。自动刮削 `DownloadImage` 是 `foreach` 列表取**第一张**满足类型与 `minWidth` 的图就 `SaveImage` 并 return，
   所以 postfix 的顺序直接决定最终落盘的是哪张。

最终退化顺序（Emby 自身排序为：首选语言 `2+(len-idx)` > 无语言 `1` > 其他 `0`，`NormalizeLanguages` 还会在末尾补 `en`）：
**原语言 → 库首选语言 → en → 无语言 → 其他语言**。

### 流量影响

不额外耗流量：

- **TMDB API 请求量不变** —— 图片列表本来就在已下载的 JSON 里（请求不含 `include_image_language`），
  这个 flag 只影响本地过滤，不减也不增请求。
- **图片文件下载张数不变** —— `RefreshFromProvider` 对每个单图类型只下载**一张**，Backdrop 受 `backdropLimit` 限制；
  而且条目已具备该 Provider 的全部图片时会整体跳过，连 `GetAvailableRemoteImages` 都不调用。
- 唯一的新增来自「以前被筛成空列表、现在有候选」的条目 —— 那正是本修复的目标。
- 次要：手动图片选择器的 API 响应 JSON 会变大（候选变多），局域网内可忽略。

### 剧集原语言的取值（易踩坑）

**电影**直接用 TMDB 的权威字段 `original_language`（`CompleteMovieData.original_language`）。

**剧集不行** —— `SeriesRootObject`（`EnsureSeriesInfo` 的返回类型）**没有 `original_language` 属性**
（反编译确认：整个 MovieDb.dll 里只有 `CompleteMovieData` 带这个字段）。
fork 早期实现写成 `GetFirstString(languages) ?? original_language`，后半截对剧集是**死代码**，
等于直接取 TMDB `languages[0]`。而 `languages` 是 spoken / available 语言列表，**顺序不可靠**。

实证（`tv/278043`《正反対な君と僕》）：

| 字段 | 值 |
|------|-----|
| `original_language` | `ja` |
| `languages` | **`['en','ja']`** ← 英文在前 |
| `spoken_languages` | `[en, ja]` |
| `origin_country` | `['JP']` |

取 `languages[0]` 会得到 `en`，把英文当成原语言排到最前 —— 这就是「手动能筛到原语言、但英文排第一」的成因。

**fork 的取值链**：

1. **`origin_country` → 语言映射**（`OriginCountryLanguages`，覆盖 JP/CN/TW/HK/KR/US/GB/FR/DE/IT/ES/BR/RU/TH/VN/IN 等约 45 个常见国家）。该字段本来就在 DTO 里，无需额外请求，且 `['JP'] → ja` 正是本例要的结果。
2. 映射不到时，取 `languages` 里**第一个不是 `en` 的**（本例 `['en','ja']` → `ja`）。
3. 再不行才用 `languages[0]`。

电影路径不受影响。若以后 TMDB 给 `SeriesRootObject` 补上 `original_language`，应优先改回直读该字段。

---

## 实现原理

### 数据流

```
Emby 元数据刷新 ──▶ BangumiCharacterProvider.FetchAsync()
                          │
                          ▼ ShouldFetch() ── 检查: 插件启用 + Bangumi启用 + 媒体库启用该Provider
                          │
                          ▼ FetchItemInfoAsync() ── TMDB API 获取 original_language
                          │
                          ▼ 搜索 Bangumi ── 根据 original_language 选搜索词
                          │
                          ▼ FetchCharacterListAsync() ── GET /v0/subjects/{id}/characters
                          │
                          ▼ BuildIndexesAsync() ── 逐个获取角色详情 + 声优详情（仅国漫）
                          │
                          ▼ FetchTmdbActorsAsync() ── TMDB credits 获取角色→声优映射
                          │
                          ▼ MatchPeople() ── 匹配并替换 person.Role 为中文名
```

### 匹配逻辑（MatchPeople）

对每个 Actor 类型的 PersonInfo：

1. 若 `BangumiSkipExistingChinese == true` 且角色名已含中文 → 跳过
2. 用英文角色名直接匹配 `ByEn` 字典 → 替换为中文名
3. 通过 TMDB 声优映射（角色英名 → 声优名），再用声优名匹配 `ByActor` 字典 → 替换为中文名

### 缓存

- `FranchiseCache`: `ConcurrentDictionary<string, FranchiseIndex>` 按 **TMDB ID** 缓存整部作品的系列索引（含每季 `SubjectIndex` + 全系列合并 `Fallback`），一部剧只构建一次
- `SubjectIndex` 包含：`ByEn`(角色英→中)、`ByRoleName`(角色名→中)、`ByActorList`(声优→有序角色中文名)、`ActorMap`(角色→声优，按需)、`OriginalLanguage`
- 单飞保护: 同一 tmdbId 并发刷新共享同一个构建 Task
- 角色名机翻缓存: `TranslationCache` 进程级，成功与失败都缓存 —— **同一个角色名在 Emby 进程存续期内只翻译一次**，多集共享（重启 Emby 后缓存清零会重翻一轮）

---

## 自动更新地址

以下 4 个文件的 `honue/MediaInfoKeeper` 已改为 `ssabv/MediaInfoKeeper`：

| 文件 | 改动内容 |
|------|----------|
| `Options/MainPageOptions.cs` | `UpdatePluginProjectUrl` 标签链接 |
| `Options/GitHubOptions.cs` | `ProjectUrl` 标签链接 |
| `ScheduledTask/UpdatePluginTask.cs` | `Version.json` 原始 URL |
| `Services/ReleaseInfoService.cs` | GitHub API release 列表模板 |

每次上游同步后需重新检查这些 URL 是否仍指向正确的 fork。

---

## 修改文件清单

### 新增文件（4 个，直接复制即可）

| 文件 | 行数 | 说明 |
|------|------|------|
| `Common/BangumiApiClient.cs` | 249 | Bangumi REST API 客户端：搜索、角色列表、角色详情、人物详情 |
| `Provider/BangumiCharacterProvider.cs` | 726 | 核心 Provider：实现 ICustomMetadataProvider，接入 Emby 元数据管线 |
| `ScheduledTask/BangumiCharacterRefreshTask.cs` | 133 | 独立计划任务：批量触发元数据刷新 |
| `Patch/MetaData/EpisodeNeutralImage.cs` | 159 | 集图片无语言优先：postfix 重排远程图片结果（见下方「集图片默认使用无语言」） |

### 编辑文件（12 个，需按模式插入代码）

| 文件 | 改动说明 |
|------|----------|
| `Options/MetaDataOptions.cs` | 在 `TvdbFallbackLanguages` 之后、`Initialize()` 之前添加 3 个 Bangumi 属性；另在 `EnableOriginalPoster` 之后添加 `EnableEpisodeNeutralImage` 属性，并加入 `AddGroup("TMDB", ...)` |
| `Options/MainPageOptions.cs` | 添加 `BangumiCharacterTaskEditorOptions` 类 + `ScheduledTaskEditorOptions.BangumiCharacter` 属性 + `EnsureScheduledTaskEditors`/`PrepareScheduledTaskEditorForUi`/`BuildScheduledTaskEntries` 中的对应代码 |
| `Options/MainPageOptions.cs` | `UpdatePluginProjectUrl` 改为 ssabv 地址 |
| `Options/GitHubOptions.cs` | `ProjectUrl` 改为 ssabv 地址 |
| `Options/View/MainPageView.cs` | 添加 `BangumiCharacterDialogCommandId`/`BangumiCharacterRunCommandId` 常量 + DialogView/RunCommand 分支 |
| `Options/View/MainPageScheduledTaskDialogs.cs` | 文件末尾添加 `BangumiCharacterTaskDialogView` 类 |
| `Patch/MetaData/OriginalPoster.cs` | **本是上游文件，fork 已改**：把 prefix 劫持请求参数改为 postfix 结果重排（详见下方「原语言海报改为结果重排」）；同步上游后必须重新套用，否则会退回旧实现 |
| `Patch/PatchManager.cs` | 在 `OriginalPoster` registration 之后添加 `EpisodeNeutralImage` registration |
| `Plugin.cs` | `NormalizePluginOptions` 中添加 `BangumiCharacter.BangumiCharacterLibraries` 规范化 |
| `Patch/Enhance/ChineseSearch.cs` | 3 处 `LoadTokenizerExtension(connection, false)` → `true` |
| `ScheduledTask/UpdatePluginTask.cs` | `RepoVersionUrl` 改为 ssabv 地址 |
| `Services/ReleaseInfoService.cs` | `RepoReleaseUrlTemplate` 改为 ssabv API 地址 |

---

## 代码位置与依赖

### Provider 注册

`BangumiCharacterProvider` 通过实现以下接口被 Emby 自动发现：

- `ICustomMetadataProvider<Series>` — 剧集
- `ICustomMetadataProvider<Movie>` — 电影
- `ICustomMetadataProvider<Episode>` — 单集
- `IRemoteMetadataProvider<Series, SeriesInfo>` — 远程元数据
- `IHasOrder` — 排序优先级：`int.MaxValue - 5`

无需在 `Plugin.cs` 中显式注册。

### 计划任务注册

`BangumiCharacterRefreshTask` 实现 `IScheduledTask`，Emby 通过 DI 自动发现，无需额外注册。

### 外部依赖

| 依赖 | 说明 |
|------|------|
| Bangumi API (`api.bgm.tv`) | 搜索、角色、声优数据 |
| TMDB API | 获取 original_language + credits 映射 |
| `Plugin.LibraryService.FetchScheduledTaskLibraryItems()` | 计划任务获取媒体库条目 |
| `MetaDataRunner.RefreshMetaDataAsync()` | 触发 Emby 元数据刷新 |

### 无额外 NuGet 依赖

所有新增代码使用的都是项目已有的依赖（`System.Text.Json`、`MediaBrowser.Controller` 等）。

---

## API 端点参考

| 端点 | 方法 | 说明 |
|------|------|------|
| `/v0/search/subjects` | POST | 搜索科目（body: `{"keyword":"...", "filter":{"type":[2]}}`) |
| `/v0/subjects/{id}/characters` | GET | 获取角色列表 |
| `/v0/characters/{id}` | GET | 获取角色详情（中文名、英文名） |
| `/v0/persons/{id}` | GET | 获取人物详情（别名） |

---

## 配置序列化兼容

- `BangumiCharacterTaskEditorOptions` 为新增类，`ScheduledTaskEditorOptions` 中的 `BangumiCharacter` 属性为新增
- `EnsureScheduledTaskEditors()` 使用 `??=` 确保旧配置反序列化后自动初始化
- `PluginOptionsStore.TransformLoadedJson` 无需额外迁移（默认值即正确处理缺失字段）

---

## 上游同步步骤

当上游 [honue/MediaInfoKeeper](https://github.com/honue/MediaInfoKeeper) 发布新版本时，按以下步骤进行。

### 注意事项（务必遵守）

1. **先备份再清理** — `git clean -fd` 会删除未跟踪的 `Docs/` 文件；reset 前备份文档和 4 个新增 Bangumi 源文件，reset/clean 后再恢复
2. **强制推送是必需的** — `git reset --hard upstream/master` 后本地历史与 fork 分叉，确认远端未被他人更新后使用 `git push --force-with-lease origin master`
3. **自动更新地址需重检** — 每次同步后检查 4 个 URL 是否仍指向 `ssabv/MediaInfoKeeper`
4. **三方合并 base 必须用上游真实基准 commit** — fork 可能重写了本地 tag（指向含 Bangumi 的同步提交，而非上游干净版本）。三方合并时 base 应使用上游真实 commit，用 `git rev-parse upstream/<基准 tag>` 或直接取 `upstream/master` 中的版本提交确认，**不要**用本地 fork tag
5. **Windows 下 `git merge-file` 不接受 MSYS 路径** — `/d/foo/...` 会报 `Could not stat`，必须用 `D:/foo/...` 形式的 Windows 路径
6. **一次推送 = 一次发布** — `ci.yml` 比较 push 前后 csproj 的 `AssemblyVersion`：变了 = stable（tag `vX.Y.Z`）；没变 = beta（base 为 AssemblyVersion 最后一段加 1，beta 后缀按已有 tag 递增）。被 `paths-ignore` 忽略的文件（`Docs/**`、`README.md`、`.gitignore`、`LICENSE`、`.github/workflows/**`）单独推不会触发构建，所以版本记录要和代码改动放进同一个 push
7. **`run` 被取消时直接重跑** — `POST /repos/{owner}/{repo}/actions/runs/{id}/rerun`（需带 token），tag 会按当时的规则正确计算，不必重新提交或重新推送

### 1. 保存当前 Bangumi 和配置文件

```bash
# 必须在步骤 2 reset 之前记录 fork 的 HEAD，供三方合并使用
THEIRS=$(git rev-parse HEAD)

# 备份 Bangumi 新增文件
cp Common/BangumiApiClient.cs /tmp/
cp Provider/BangumiCharacterProvider.cs /tmp/
cp ScheduledTask/BangumiCharacterRefreshTask.cs /tmp/
cp Patch/MetaData/EpisodeNeutralImage.cs /tmp/

# 备份本文档和配置
cp Docs/bangumi-character-enhancement.md /tmp/ 2>/dev/null
```

### 2. 获取上游最新并重置

```bash
# 如果尚未添加上游远程，先执行：
# git remote add upstream https://github.com/honue/MediaInfoKeeper.git
git fetch upstream
git reset --hard upstream/master
git clean -fd
```

### 3. 恢复新增文件

```bash
cp /tmp/BangumiApiClient.cs Common/
cp /tmp/BangumiCharacterProvider.cs Provider/
cp /tmp/BangumiCharacterRefreshTask.cs ScheduledTask/
cp /tmp/EpisodeNeutralImage.cs Patch/MetaData/
```

### 4. 恢复配置文件和文档

```bash
# 恢复文档（确保目录存在）
mkdir -p Docs
cp /tmp/bangumi-character-enhancement.md Docs/ 2>/dev/null
```

### 5. 应用修改（方法选择）

上游大重构时，文档插值方法可能失效（插入点变了或不存在）。推荐优先使用三方合并：

**方法 A：三方合并（推荐，处理上游大重构）**

```bash
# 取上游真实基准 tag 到独立命名空间，避免被 fork 同名 tag 覆盖
# 当前同步基准: v1.7.6.6-beta.1 -> 90291e2；稳定 v1.7.6.5 -> f11c922
git fetch upstream "refs/tags/v1.7.6.6-beta.1:refs/tags/upstream-v1.7.6.6-beta.1"
UPSTREAM_BASE=$(git rev-parse "upstream-v1.7.6.6-beta.1^{commit}")
: "${THEIRS:?请先在步骤 1 保存 reset 之前的 fork HEAD}"
echo "UPSTREAM_BASE=$UPSTREAM_BASE  THEIRS=$THEIRS"

# 准备 base / theirs 目录（Windows 上 M 用 D:/... 形式，见下方注意）
M=D:/mik-merge
mkdir -p "$M/base" "$M/theirs"
FILES=(Options/GitHubOptions.cs Options/MainPageOptions.cs Options/MediaInfoOptions.cs Options/MetaDataOptions.cs Options/View/MainPageScheduledTaskDialogs.cs Options/View/MainPageView.cs Patch/Enhance/ChineseSearch.cs Patch/MediaInfo/PlaybackFfprocess.cs Patch/MetaData/OriginalPoster.cs Patch/PatchManager.cs Plugin.cs ScheduledTask/UpdatePluginTask.cs Services/ReleaseInfoService.cs)
for f in "${FILES[@]}"; do
  d=$(dirname "$f")
  mkdir -p "$M/base/$d" "$M/theirs/$d"
  git show $UPSTREAM_BASE:$f > "$M/base/$f" 2>/dev/null
  git show $THEIRS:$f > "$M/theirs/$f" 2>/dev/null
done

# 对比两侧修改范围，确认重叠文件；三方合并后检查每个 rc 和冲突标记
git diff --name-status $UPSTREAM_BASE $THEIRS
git diff --name-status $UPSTREAM_BASE upstream/master

# 工作区保留步骤 2 reset 后的新版上游文件，不要 checkout fork 版覆盖它们
# merge-file 的三方分别为：新版上游（工作区）、旧版上游（base）、旧 fork（theirs）

# 三方合并（冲突标记写入工作区文件，无冲突则 rc=0）
# 注意：Windows 上 base/theirs 路径必须写成 D:/... 形式，MSYS 的 /d/... 会报
#       "Could not stat ...: No such file or directory"，rc=255
for f in "${FILES[@]}"; do
  git merge-file "$f" "$M/base/$f" "$M/theirs/$f"
  echo "rc=$?  $f"
done

# 验证：无冲突标记且关键代码保留
grep -rn "^<<<<<<<\|^=======\|^>>>>>>>" Options/ Patch/ Plugin.cs ScheduledTask/UpdatePluginTask.cs Services/ReleaseInfoService.cs && echo "ERROR: 存在冲突标记" || echo "无冲突标记 ✓"
grep -c Bangumi Options/MetaDataOptions.cs && grep -c "BlockPlaybackMediaInfoExtract" Options/MediaInfoOptions.cs && echo "关键代码保留 ✓"

# 最强校验：若上游确实没动这批文件，合并结果应与 fork 版本逐字节相同
for f in "${FILES[@]}"; do
  git show $THEIRS:"$f" | diff -q - "$f" >/dev/null && echo "IDENTICAL  $f" || echo "CHANGED    $f"
done
```

**方法 B：文档插值（仅适用于上游小重构，插入点仍在）**

跳过本节，直接执行下方步骤 6–13（原有文档插值步骤）。

---

### 6. 修改 MetaDataOptions.cs

在 `TvdbFallbackLanguages` 属性定义之后、`Initialize()` 方法之前插入：

```csharp
[DisplayName("启用 Bangumi 角色中文名增强")]
[Description("开启后从 Bangumi 获取角色中文名。国漫用中文搜索、日漫用日文搜索、美漫用英文搜索，首次搜索无结果时降级为英文。")]
public bool EnableBangumiCharacters { get; set; } = false;

[DisplayName("Bangumi API 地址")]
[Description("默认使用 https://api.bgm.tv，可替换为镜像地址。")]
public string BangumiApiBaseUrl { get; set; } = string.Empty;

[DisplayName("已是中文名不替换")]
[Description("开启后，如果角色名已包含中文则跳过替换。")]
public bool BangumiSkipExistingChinese { get; set; } = false;
```

### 7. 修改 MainPageOptions.cs

**7a.** 在 `EnsureScheduledTaskEditors()` 末尾添加：
```csharp
ScheduledTasksEditor.BangumiCharacter ??= new BangumiCharacterTaskEditorOptions();
```

**7b.** 在 `PrepareScheduledTaskEditorForUi()` 中添加：
```csharp
ScheduledTasksEditor.BangumiCharacter.LibraryList = LibraryList;
```

**7c.** 在 `BuildScheduledTaskEntries()` 的 `更新插件` 条目之后添加：
```csharp
CreateScheduledTaskEntry("Bangumi 角色增强", "main.scheduled.bangumiCharacter", "main.scheduled.run.bangumiCharacter"),
```

**7d.** 在 `ScheduledTaskEditorOptions` 类的 `UpdatePlugin` 属性之后添加：
```csharp
[DisplayName("Bangumi 角色增强")]
public BangumiCharacterTaskEditorOptions BangumiCharacter { get; set; } = new();
```

**7e.** 在文件末尾（`UpdatePluginTaskEditorOptions` 类之后）添加：
```csharp
public class BangumiCharacterTaskEditorOptions : EditableOptionsBase {
    public override string EditorTitle => string.Empty;

    [Browsable(false)] public IEnumerable<EditorSelectOption> LibraryList { get; set; }

    [DisplayName("媒体库范围")]
    [Description("留空表示全部媒体库。")]
    [EditMultilSelect]
    [SelectItemsSource(nameof(LibraryList))]
    public string BangumiCharacterLibraries { get; set; } = string.Empty;
}
```

### 8. 修改 MainPageView.cs

**8a.** 添加常量：
```csharp
private const string BangumiCharacterDialogCommandId = "main.scheduled.bangumiCharacter";
private const string BangumiCharacterRunCommandId = "main.scheduled.run.bangumiCharacter";
```

**8b.** 在 DialogView 分发中添加（`RestoreMediaInfo` 之后）：
```csharp
if (string.Equals(commandId, BangumiCharacterDialogCommandId, StringComparison.Ordinal))
    return Task.FromResult<IPluginUIView>(new BangumiCharacterTaskDialogView(pluginInfo.Id, Options));
```

**8c.** 在 RunCommand 分发中添加（`RestartEmby` 之后）：
```csharp
if (string.Equals(commandId, BangumiCharacterRunCommandId, StringComparison.Ordinal))
    return RunScheduledTaskAsync<BangumiCharacterRefreshTask>();
```

### 9. 修改 MainPageScheduledTaskDialogs.cs

在文件末尾 `}` 之前添加：
```csharp
internal sealed class
    BangumiCharacterTaskDialogView : MainPageTaskDialogView<MainPageOptions.BangumiCharacterTaskEditorOptions> {
    private readonly MainPageOptions owner;

    public BangumiCharacterTaskDialogView(string pluginId, MainPageOptions owner)
        : base(pluginId,
            owner?.ScheduledTasksEditor?.BangumiCharacter ??
            new MainPageOptions.BangumiCharacterTaskEditorOptions(), "Bangumi 角色增强") {
        this.owner = owner;
    }

    public override async Task OnOkCommand(string providerId, string commandId, string data) {
        await base.OnOkCommand(providerId, commandId, data).ConfigureAwait(false);
        if (owner?.ScheduledTasksEditor != null) owner.ScheduledTasksEditor.BangumiCharacter = Options;
    }
}
```

### 10. 修改 Plugin.cs

在 `NormalizePluginOptions` 方法的 `scheduledTasksEditor` 块内添加：
```csharp
scheduledTasksEditor.BangumiCharacter.BangumiCharacterLibraries =
    NormalizeScopedLibraries(scheduledTasksEditor.BangumiCharacter.BangumiCharacterLibraries);
```

### 11. 修改 ChineseSearch.cs

全局搜索替换 `LoadTokenizerExtension(connection, false)` → `LoadTokenizerExtension(connection, true)`（3 处）。

### 12. 修改自动更新地址（4 个文件）

| 文件 | 将 `honue/MediaInfoKeeper` 改为 `ssabv/MediaInfoKeeper` |
|------||
| `Options/MainPageOptions.cs` | `UpdatePluginProjectUrl` |
| `Options/GitHubOptions.cs` | `ProjectUrl` |
| `ScheduledTask/UpdatePluginTask.cs` | `RepoVersionUrl` |
| `Services/ReleaseInfoService.cs` | `RepoReleaseUrlTemplate` |

### 13. 提交、推送并触发 CI 构建

不需要本地编译，push 到 master 后由 GitHub Actions 自动构建和发布。

```bash
git add -A
git commit -m "feat: 上游同步至vX.Y.Z，集成Bangumi角色增强，修改更新地址为ssabv"
git push --force-with-lease origin master
```

push 会自动触发 CI：`AssemblyVersion` 变化时发布对应稳定版，未变化时发布 beta。
本次同步由 `1.7.5.9` 升至 `1.7.6.5`，因此 fork CI 将发布稳定版 `v1.7.6.5`；该标签属于 fork，不会移动上游的同名 tag。

仅在需要替换已经发布的最新稳定版资产时，手动执行（先确认最新稳定版 tag 与目标版本一致）：

```bash
gh workflow run ci.yml -f channel=stable -R ssabv/MediaInfoKeeper
```

---

## 排查 Emby 内部实现的手段（改 patch 前必用）

`AGENTS.md` 要求：改任何针对 Emby 内部的方法签名之前，先读签名快照与反编译源码。
签名快照在 `~/Documents/Emby/dlls/<emby_version>/`，由 `Scripts/pull-dll` / `pull-methods` / `decompile` 生成，
**需要能 SSH 到 NAS 上的 emby 容器**。

**没有 NAS 时**可以直接下官方包自己反编译（包是公开的）：

```bash
# 1) 下官方包（4.10.0.40 约 210MB）
curl -x <proxy> -LO https://github.com/MediaBrowser/Emby.Releases/releases/download/4.10.0.40/embyserver-netcore_4.10.0.40.zip
# 2) 取出需要的程序集 —— 就是 pull-dll 从容器里拷的那几个
python -c "import zipfile;zipfile.ZipFile('embyserver-netcore_4.10.0.40.zip').extract('system/plugins/MovieDb.dll','ex')"
# 3) 反编译
dotnet tool install -g ilspycmd --version 8.2.0.7535   # 最新版在 .NET SDK 8 上装不上
DOTNET_ROLL_FORWARD=LatestMajor ilspycmd -o dec -r ex/system ex/system/Emby.Providers.dll
```

要点：

- `ilspycmd` 8.2 面向 .NET 6；本机只有 SDK 8 时用 `DOTNET_ROLL_FORWARD=LatestMajor` 前滚即可，不必额外装运行时
- 只找字符串常量时用 Python 按 **UTF-16LE** 抽（.NET 的 `#US` 堆是 UTF-16，按 ASCII 抽不到），比反编译快得多
- **本机可直接编译验证**：`dotnet restore`（带代理）→ `dotnet tool install -g dotnet-ilrepack --version 2.0.44` →
  `dotnet build MediaInfoKeeper.csproj`，期望 `0 个警告 0 个错误`；Emby NuGet 包是 `MediaBrowser.Server.Core`

### TMDB 侧数据怎么查

- **网页即可**拿到原语言与海报语言分布：`https://www.themoviedb.org/tv/<id>`（Facts 区有 Original Language）、
  `https://www.themoviedb.org/tv/<id>/images/posters`（语言筛选面板带每语言张数，
  可用正则 `data-language="([a-z]{2})"(.*?)</a>` 提取）
- 需要 `languages` / `origin_country` 这类网页不展示的字段时，才需要走 `api.themoviedb.org`（要有 API key）
- 不想联网时，也可以直接看插件自己的 debug 日志：`OriginalPoster 重排：item=...，原语言=xx，命中=N，总数=M`

---

## 版本变更记录

### v1.7.6.5-bangumi（当前）

- 上游稳定版本: **v1.7.6.5** (`f11c922`)；随后 `upstream/master` 的 `90291e2`（标签 `v1.7.6.6-beta.1`）再修复移除整剧或整季时未同步删除分集媒体信息 JSON。项目 `AssemblyVersion` / `FileVersion` 为 `1.7.6.5`；从 fork `v1.7.5.9` 推送后 CI 判定为 **stable `v1.7.6.5`**
- 变更: 从上游共同基准 `3039369` 整合至 `90291e2`，共 28 个上游提交；13 个 fork 修改文件均以新版上游为当前文件进行 `git merge-file`，全部 rc=0；恢复 4 个 Bangumi 新增源文件及本文档
- 上游本次提交（按历史顺序）:
  - `3712a31` 保留网络请求日志中的 URL 编码
  - `ad52df4` v1.7.6.0；`a89cd4d` 修复 NfoMetadata 人物解析补丁加载；`8721c56` v1.7.6.1
  - `f02fa19` 修复刷新队列去重导致入库完整刷新丢失；`1f463fc` 修复 TMDB 分层编译导致电影中文回退补丁失效；`db530da` 优化文案及媒体入库自动化说明
  - `59ffaa1` 支持 Live TV 直播源直连播放；`47aa6ed` v1.7.6.2；`0ea8e46` 移除 Emby Web 音乐播放器 `crossOrigin` 属性；`1e9b1ab` v1.7.6.3
  - `2b29778` 拆分手动刷新与自动入库服务；`e94fa0c` 并发刷新分集；`024fce2` 按父子依赖调度入库刷新并优先更新季关联；`d80c81b` 仅合并等待中的刷新请求；`7db2b88` 完善刷新日志；`34e7e23` 支持从 `.iso.strm` 文件名提取 ISO 媒体信息
  - `d9b648e` 统计递归刷新剩余条目；`fa1bec1` 补全递归刷新日志；`e027692` 修复 STRM 自动入库刷新时媒体流被清空；`b5fa9a0` 新增 TODB 片头片尾刮削器；`390ce62` v1.7.6.4
  - `70724f6` 修正刷新队列计数和日志；`43f5922` 支持自动生成缩略图及自定义参数；`7cd3ac9` 命中片头或片尾后跳过后续刮削器；`0243633` 支持批量配置媒体库下载器及调整优先级；`f11c922` v1.7.6.5；`90291e2` 修复整剧/整季删除时分集媒体信息 JSON 未同步删除
- 上游与 fork 修改交叠的 5 个重点文件为 `Options/MainPageOptions.cs`、`Options/MediaInfoOptions.cs`、`Options/MetaDataOptions.cs`、`Patch/PatchManager.cs`、`Plugin.cs`；合并保留上游库配置/补丁注册和 fork 的 Bangumi、集图片、播放探测功能
- 已复核 4 处自动更新地址仍指向 `ssabv/MediaInfoKeeper`；`LoadTokenizerExtension(connection, true)` 共 3 处，`minEmbyVersion` 仍为 `4.10.0.40`
- 验证: 13 个三方合并均无冲突标记；`net8.0` 构建未运行（环境未安装 `dotnet`），静态检查通过
- 下次同步的上游真实基准为 `90291e2` (`v1.7.6.6-beta.1`)，而不是稳定标签 `f11c922`；reset 前保存 fork HEAD，并从新版上游文件开始三方合并

### v1.7.5.9-bangumi

- 上游基准: **v1.7.5.9** (honue, `3039369`)；`AssemblyVersion` / `FileVersion` 为 `1.7.5.9`
- 变更: 从上游真实基准 `3c3abfd` 三方合并至 `3039369`，保留全部 fork 修改
- 上游本次改动（`3c3abfd` → `3039369` 共 7 个提交）:
  - `dc8d45b` 快捷菜单生成缩略图：提交提示、重复提交去重、单线程队列 (#61)
  - `4b97073` 修复并优化 STRM 音视频直链 URL 转义
  - `4ba0505` v1.7.5.7
  - `b38abf7` 修复剧集识别后季和集关联未同步的问题
  - `06f49e8` v1.7.5.8
  - `9449be5` 使用 `IgnoreFileChange` 替代 `MediaInfoClearGuard`
  - `3039369` v1.7.5.9

### v1.7.5.6-bangumi

- 上游基准: **v1.7.5.6** (honue, `3c3abfd`)；`AssemblyVersion` 随上游抬到 `1.7.5.6`，推送后 CI 发 **stable `v1.7.5.6`**
- 变更: 同步至 v1.7.5.6，保持 fork 全部修改（13 个修改文件三方合并 rc=0，其中 12 个与 fork 版本逐字节一致）
- 上游本次改动（`a286a48` → `3c3abfd` 共 4 个提交）:
  - `5250fc2` Update TheIntroDB API integration to v4 (#59) —— `Services/TheIntroDbService.cs` + `Options/MetaDataOptions.cs`（TheIntroDb 编辑器删 `BaseUrl`、`ApiKey` 描述改为引导去 theintrodb.org 申请）
  - `9afba39` fix(enhance): 保留 Strm 视频直链 URL 编码 —— `Patch/Enhance/StrmVideoDirectRedirect.cs`
  - `8787798` Docs: README.md
  - `3c3abfd` v1.7.5.6 —— csproj 版本 `1.7.5.5` → `1.7.5.6`
- 与 fork 改动重叠仅 `Options/MetaDataOptions.cs`（上游 TheIntroDb 编辑器区域与 fork 的 Bangumi / 集图片属性区域不重叠），其余上游文件 fork 均未动
- `minEmbyVersion` 仍为 `4.10.0.40`，未变

### v1.7.5.6-bangumi.2

> 开发期迭代出 beta.2~beta.8 八个预发布，**已压缩为单个 fork 功能提交**（`8d15400`，强推触发 CI 发 **beta.9**）；master 现领先上游恰好 2 个提交（同步提交 dd93bbf + 本功能提交）。

- 上游基准未变（仍 v1.7.5.6-beta.1, `a286a48`）；`AssemblyVersion` 不变
- 新增: **多季分季** —— 沿续集/前传链爬整部作品，按播出日期归属 TMDB 季，每季独立角色索引 + 全系列合并兜底（详见上文「多季分季」节）。`BangumiApiClient` 新增 `BuildRelationsUrl`/`BuildSubjectDetailUrl`/`ParseRelations`/`ParseSubjectDate`，`ParseCharacterList` 增加 `type` 字段
- 新增: **角色粒度兜底** —— 每个角色先查本季索引，单个未命中即查全系列合并索引（治 TMDB 畸形条目季桶错位，如 Re:Zero 把 S2~S4 塞进 S1）
- 修复: 罗小黑战记山新（配 5 个角色）被匹配成阿根 —— 新增**角色名精确匹配索引**（`ByRoleName`），并保留 `ByActor`（改为 `ByActorList` 有序列表）声优反查：多角色取 Bangumi 顺序前两个拼接
- 新增: 幕后职务词中文映射（静态表 40+ 词条：Director→导演、Producer→制片人、Series Composition→系列构成 等），不查任何 API；只改 Role，Type 不动
- 新增: **DeepL 免费接口机翻** Bangumi 仅日文的角色名（详见上文「日文角色名机翻兜底」节），失败回退日文名；完全未命中保留 TMDB 原文
- 确认: Writer/Director 不参与 Bangumi 增强（TMDB 已有中文职务），无需改动
- 验证: 本机 `dotnet build` net8.0/net6.0 均 0 警告 0 错误；实测：无职转生续集链 277554→325585→373247→444557→501963 日期齐全；罗小黑战记 13603 山新多角色顺序；异世界舅舅 127714 TMDB 英文角色名 9/9 经声优反查+别名命中；Re:Zero S4 レイド・アストレア 经 DeepL 翻出「雷德·阿斯特雷亚」

### v1.7.5.6-bangumi

- 上游基准: **v1.7.5.6-beta.1** (honue, `a286a48`)；`AssemblyVersion` 未变（仍 `1.7.5.5`），推送后 CI 发 **beta `v1.7.5.6-beta.1`**
- 变更: 同步至 v1.7.5.6-beta.1，保持 fork 全部修改（实测 18 个 fork 文件与同步前逐字节一致，零重叠零冲突）
- 上游本次改动: `a286a48 feat(thumbnail): 新增右键菜单"生成缩略图"命令 (#52)` —— 新增 `Web/Handler/GenerateThumbnailsRouteHandler.cs`，改 `Resources/mediainfokeeper.js`、`Web/MediaInfoKeeperRequests.cs`、`Web/PluginWebResourceService.cs`，与 fork 改动集**完全不重叠**，无需三方合并
- `minEmbyVersion` 仍为 `4.10.0.40`，未变
- 注意: 方法 A 备份/恢复清单原漏了 `Patch/MetaData/EpisodeNeutralImage.cs`，本次已补（fork 新增文件共 4 个）

### v1.7.5.5-bangumi

- 上游基准: **v1.7.5.5** (honue, `cfbbc65`)，`AssemblyVersion` 随上游抬到 `1.7.5.5`，推送后 CI 发 **stable `v1.7.5.5`**
- 变更: 三方合并同步至 v1.7.5.5，保持 fork 全部修改
- 上游本次改动: `b0709ca fix(refresh): 修复 ffprocess 放行依赖刷新队列接管` —— 改 `Patch/MediaInfo/RefreshQueueHijack.cs` + `Patch/PatchManager.cs`（`MetadataRefreshAllowFfProcess` 注册门控去掉 `options.Enhance.TakeOverRefreshQueue` 条件）。仅 `PatchManager.cs` 与 fork 重叠，三方合并 rc=0；其余 12 个 fork 修改文件与 fork 版本逐字节一致
- `minEmbyVersion` 仍为 `4.10.0.40`，未变

### v1.7.5.5（fork 功能版）

> 上游基准未变（仍 v1.7.5.4）。`AssemblyVersion` 保持 `1.7.5.4` 不变，因此 CI 判为 beta 通道，
> 迭代期间产出过 `v1.7.5.5-beta.1` / `-beta.2` / `-beta.3` 三个预发布（base 恒为 `1.7.5.5`，仅后缀递增）。
> master 上已压缩为**一个** fork 功能提交 —— 历史为：上游 `148994c` → 同步提交 `b8eac31` → fork 功能提交。

- 新增: 「集图片默认使用无语言」—— `Patch/MetaData/EpisodeNeutralImage.cs`（`HarmonyPostfix` 重排集的远程图片结果）+ `MetaDataOptions.EnableEpisodeNeutralImage` 选项 + `PatchManager` 注册
- 修复: 「优先原语言海报」导致图片搜不出来 —— 旧 prefix 替换 `PreferredImageLanguage` 并强制 `IncludeAllLanguages = false`，会把本地图片列表筛空，同时掐掉手动「所有语言」搜索
- 变更: `Patch/MetaData/OriginalPoster.cs` 改为「prefix 置 `IncludeAllLanguages = true` + postfix 原语言优先重排」，删除 `CopyLibraryOptions`；该文件已由纯上游文件变为 **fork 已改文件**
- 修复: 剧集「原语言」被解析成英文（英文海报排第一）—— 剧集 DTO `SeriesRootObject` **没有** `original_language` 属性，旧代码等价于直接取 TMDB `languages[0]`；改为三级取值链 `origin_country` 映射 → `languages` 里第一个非 `en` 的 → `languages[0]`（**电影路径不变**）
- 依据: 两处机制结论均来自对 Emby 4.10.0.40 的反编译，详见上文「集图片默认使用无语言」与「原语言海报改为结果重排」两节
- 验证: 本机 `dotnet build` 对 net8.0 / net6.0 均 0 警告 0 错误

### v1.7.5.4-bangumi

- 上游基准: v1.7.5.4 (honue, `148994c`)
- 变更: 三方合并同步至 v1.7.5.4，保持 Bangumi 所有修改（11 个文件与 fork 版本逐字节一致）
- 变更: 自动更新地址 4 处改为 ssabv/MediaInfoKeeper
- 注意: 上游 v1.7.5.4 把 `Version.json` 的 `minEmbyVersion` 抬到 `4.10.0.40`，并按 4.10.0.40 适配了内部方法签名（`FfProcessGuard`/`IsoProbe`/`OriginalPoster`）。**Emby 4.9.x 不再受支持** —— `PatchMethodResolver` 只做精确签名匹配且无多版本回退，4.9 上多项 patch 会解析失败（例：`MovieDbProvider.EnsureMovieInfo` 在 4.10 多了 `bool` 入参，解析不到会让 `OriginalPoster` 整条链静默失效）

### v1.7.5.3-bangumi

- 上游基准: v1.7.5.3 (honue)
- 变更: 三方合并同步至 v1.7.5.3，保持 Bangumi 所有修改
- 变更: 自动更新地址 4 处改为 ssabv/MediaInfoKeeper

### v1.7.4.9-bangumi

- 上游基准: v1.7.4.9 (honue)
- 变更: 三方合并同步至 v1.7.4.9，保持 Bangumi 所有修改
- 变更: 自动更新地址 4 处改为 ssabv/MediaInfoKeeper

### v1.7.4.8-bangumi

- 上游基准: v1.7.4.8 (honue)
- 变更: 三方合并同步至 v1.7.4.8，保持 Bangumi 所有修改
- 变更: 自动更新地址 4 处改为 ssabv/MediaInfoKeeper

### v1.7.4.7-bangumi

- 上游基准: v1.7.4.7 (honue)
- 新增: 基于上游 v1.7.4.7 重新集成全部 Bangumi 修改
- 变更: 修改 `Recursive = true` 修复计划任务剧集级联刷新缺失
- 变更: 自动更新地址 4 处改为 ssabv/MediaInfoKeeper
- 新增: 本文档（上游同步完整指南）

### v1.7.4.5-bangumi

- 上游基准: v1.7.4.5 (honue)
- 首次集成: Bangumi 角色中文名增强全部功能
- 已合并修复: 从 Episode 中提取 Series 加入计划任务目标
