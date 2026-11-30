---
标题: Remotion 漫剧视频合成模板 · 交付说明
创建时间: 2026-11-25 18:06
修改时间: 2026-11-25 18:06
引用渠道: claude code
是否修改: true
标签: []
参考资料: ""
难度: 简单
状态: 已成功
---


# Remotion 漫剧视频合成模板 · 交付说明

> 项目目录：`/Users/eric/projects/remotion-studio`  
> 日期：2026-11-25

## 验证结果

- 已通过 MCP 客户端调用 `render_video` 完成一次真实渲染：`out/DramaVertical.mp4`
    - 1080×1920，30fps，H.264 视频 + AAC 音频，时长 9.47 秒
- `tsc` 类型检查、`eslint` 均通过。
- 竖屏第 40 帧抽帧确认：中文字幕位于底部，按停顿拆为「三年前 / 她被赶出了沈家大门」两行，黑描边、旁白浅青色，清晰可读。
- 横屏 `DramaHorizontal` 已注册（`npx remotion compositions` 可列出，1920×1080，9.47 秒），尚未正式渲染成片。
- 其余抽帧检查图位于 `out/check/`。

## 新增 / 修改的文件

```
src/drama/
├── types.ts              # timeline.json 的数据结构
├── timeline.ts           # 读取 timeline、自动探测时长、解析运镜、对齐字幕
├── Subtitles.tsx         # 中文字幕组件，自带 Noto Sans SC 900 字体
└── DramaComposition.tsx  # 镜头顺序播放：静图 Ken Burns 运镜 + 视频 + TTS 配音 + BGM
src/Root.tsx              # 注册 DramaVertical 和 DramaHorizontal（原 MyComp 保留）
public/timeline.json      # 3 个测试分镜：静图推近 → 视频片段 → 静图左移
public/media/, public/tts/  # 测试素材
mcp-server.mjs            # stdio MCP，提供 render_video
```

新增依赖：`@modelcontextprotocol/sdk`、`zod`、`@remotion/media`、`@remotion/media-utils`、`@remotion/captions`、`@fontsource/noto-sans-sc`。

## 两个 Composition

|ID|尺寸|适用平台|
|---|---|---|
|`DramaVertical`|1080×1920 竖屏|抖音 / 快手 / 视频号|
|`DramaHorizontal`|1920×1080 横屏|B 站 / 西瓜 / YouTube|

两者共用同一模板，默认读取 `public/timeline.json`，也可通过 props 直接传入 `timeline` 对象。

## 模板功能

- **时长自动计算**：镜头写了 `duration` 就用它；未写时，有配音 = 入声时间 + 配音时长 + 0.5 秒留白，视频 = 入点之后剩余片长，其余默认 3 秒。整片时长为各镜头之和。
- **画面适配**：图片与视频统一 object-cover 铺满，上游任意尺寸都不露黑边。
- **运镜（Ken Burns）**：推近、拉远、左移、右移、上移、下移、固定，中文写法与 short-drama-edit 剪辑单一致，也支持英文 `zoomIn` / `zoomOut` / `panLeft` 等。可用 `amount` 调幅度（`0.12` 或 `12` 均表示 12%），或直接写起止 `from` / `to` 关键帧。图片不写运镜时默认轻推近 8%，视频默认固定。
- **字幕对齐**：
    - 写 `subtitles`：使用给定的精确时间轴（如 Whisper 转写结果）。
    - 只写 `dialogue`：按标点分句，再按字数比例铺到配音区间。
- **字幕排版**（遵循 drama 技能字幕规范）：去掉句末句号逗号，句中标点转全角空格，超过单行上限按停顿拆行。单行上限竖屏 12 字、横屏 18 字。颜色按说话人区分：系统青色、旁白浅青、普通对白白色。
- **素材路径**：相对 `public/` 的路径，或 http(s) 链接。

## timeline.json 示例

```json
{
  "version": 1,
  "title": "沈家千金归来 · 测试分镜",
  "fps": 30,
  "tail": 0.5,
  "subtitle": { "enabled": true },
  "bgm": null,
  "shots": [
    {
      "id": "SHOT-EP001-01",
      "type": "image",
      "src": "media/shot01.png",
      "kenBurns": { "preset": "推近", "amount": 0.12 },
      "audio": { "src": "tts/shot01.mp3", "offset": 0.2, "volume": 1 },
      "speaker": "旁白",
      "dialogue": "三年前，她被赶出了沈家大门。"
    },
    {
      "id": "SHOT-EP001-02",
      "type": "video",
      "src": "media/shot02.mp4",
      "trimStart": 1.0,
      "muted": true,
      "audio": { "src": "tts/shot02.mp3", "offset": 0.3 },
      "speaker": "旁白",
      "subtitles": [{ "text": "今天，她回来了。", "start": 0.3, "end": 1.9 }]
    },
    {
      "id": "SHOT-EP001-03",
      "type": "image",
      "src": "media/shot03.jpg",
      "duration": 3.4,
      "kenBurns": "左移",
      "audio": { "src": "tts/shot03.mp3", "offset": 0.2 },
      "speaker": "沈清",
      "dialogue": "这一次，我要拿回属于我的一切！"
    }
  ]
}
```

## MCP 工具：render_video

签名：`render_video(compId, outputPath, timeline?)`

- 在项目目录中执行 `/opt/homebrew/bin/npx remotion render src/index.ts <compId> <outputPath> --overwrite`。
- `compId`：`DramaVertical` 或 `DramaHorizontal`。
- `outputPath`：绝对路径或相对项目根目录的路径；不带扩展名自动补 `.mp4`。支持 `.mp4` / `.mov` / `.webm` / `.mkv` / `.gif`。
- `timeline`（可选）：直接传入时间线对象，覆盖默认的 `public/timeline.json`。
- 渲染过程回传进度；默认 30 分钟超时；失败时返回最后一段渲染日志。
- 可选环境变量：`REMOTION_CONCURRENCY`（并发数）、`REMOTION_RENDER_TIMEOUT_MS`（超时毫秒）、`REMOTION_NPX_BIN`（npx 路径）。

## Toonflow「从 JSON 导入」配置

```json
{
  "mcpServers": {
    "remotion-drama": {
      "command": "/opt/homebrew/bin/node",
      "args": ["/Users/eric/projects/remotion-studio/mcp-server.mjs"],
      "env": {
        "PATH": "/opt/homebrew/bin:/usr/local/bin:/usr/bin:/bin",
        "REMOTION_CONCURRENCY": "4"
      }
    }
  }
}
```

服务会自动定位项目目录，无需另配 `cwd`。`REMOTION_CONCURRENCY` 可删除，删除后使用 Remotion 默认并发。

## 常用命令

```bash
cd /Users/eric/projects/remotion-studio
npm run dev                                                   # 打开 Remotion Studio 预览
npx remotion compositions src/index.ts                        # 列出 Composition
npx remotion render src/index.ts DramaVertical out/DramaVertical.mp4
npx remotion render src/index.ts DramaHorizontal out/DramaHorizontal.mp4
```

## 注意事项

1. **测试素材为占位**：画面是渐变图和分形视频，配音由 macOS `say`（婷婷）合成。接入 Toonflow 时，把 `timeline.json` 中的 `src` 与 `audio.src` 换成真实产物即可。
2. **TTS 配音的视频建议静音**：视频片段使用 TTS 配音时建议设 `"muted": true`，避免模型原声与配音叠加。
3. **可删除文件**：`out/check/` 为抽帧检查图。
4. **尚未提交 git**：所有改动均未提交。
5. **许可证**：公司商用 Remotion 可能需要授权，请对照官方条款确认。

## 待办

- [x] 将 MCP 配置导入 Toonflow 桌面端 ✅ 2026-11-25
- [ ] 渲染一次 `DramaHorizontal` 确认横屏效果


## 更新 · 2026-11-25 晚：本机素材路径 + VoiceStudio 配音接入

### 一、render_video 支持本机路径（v1.1.0）

素材不用再复制进 `public/`，Toonflow 直接传项目文件夹里的路径即可渲染。

**新签名**：`render_video(compId, outputPath, timeline?, projectDir?)`

**Toonflow 工作区**：`/Users/eric/toonflow-workspace`。新建项目时把位置选到这里，不要用默认的 `/Applications/toonflow.app/Contents/MacOS`（升级或重装时可能被清掉）。可用环境变量 `TOONFLOW_WORKSPACE` 改成别的目录。

**路径写法**（`shots[].src`、`shots[].audio.src`、`bgm.src` 通用）：

|写法|例子|解析到|
|---|---|---|
|项目名 + 相对路径|`projectDir: "第一集"`，`src: "分镜/S01.png"`|`~/toonflow-workspace/第一集/分镜/S01.png`|
|本机绝对路径|`/Users/eric/toonflow-workspace/第一集/视频/v1.mp4`|原样使用|
|`~` 开头|`~/toonflow-workspace/第一集/配音/01.wav`|展开为用户目录|
|http(s) 链接|`https://…/a.png`|原样使用|
|旧写法（不写 `projectDir`）|`media/shot01.png`|项目 `public/` 下，与之前一致|

- `projectDir` 可作为参数传入，也可写在 `timeline.json` 顶层；参数优先。可写绝对路径，或工作区下的项目文件夹名。
- 文件名含中文、空格均可。
- 渲染前会先检查所有素材，缺文件时直接报错并列出是哪个镜头、哪个文件，不会去别处找。

**实现方式**：渲染前把本机素材硬链接到 `public/_ext/<渲染ID>/`（同一磁盘不额外占空间，跨盘时改为复制），渲染结束自动删除；服务启动时也会清理异常退出遗留的文件。`public/_ext` 已加入 `.gitignore`。

> 起初用软链接，但 Remotion 打包时不跟随软链接，渲染报 404，所以改成硬链接。

**示例**：

```json
{
  "projectDir": "第一集",
  "fps": 30,
  "shots": [
    {
      "id": "EP001-01",
      "type": "image",
      "src": "分镜/S01.png",
      "kenBurns": "推近",
      "audio": { "src": "配音/01.wav", "offset": 0.2 },
      "speaker": "旁白",
      "dialogue": "三年前，她被赶出了沈家大门。"
    }
  ]
}
```

**改完需要**：在 Toonflow 里重启 `remotion-drama` MCP，新参数才会生效。

### 二、VoiceStudio 配音接入

**分工**：VoiceStudio 已接入 Toonflow，配音由 Toonflow 调用生成；Remotion 只读音频文件，不负责配音，模板无需改动。

**接口信息**（本机无需密钥；远程调用需后端 API 密钥）：

- 基础地址：`http://127.0.0.1:3900/v1`（兼容 OpenAI）
- 配音：`POST /v1/audio/speech`，参数 `model`（如 `tts-1`）、`voice`（如 `default`）、`input`、`response_format`（如 `wav`）
- 转写：`POST /v1/audio/transcriptions`，`model=whisper-1`
- 其他：`GET /v1/models`、`GET /v1/audio/voices`、`GET /health`、`/docs`（接口文档）
- MCP 地址：`http://127.0.0.1:3900/mcp/`，请求头 `X-OmniVoice-Client-Id` 区分调用方，可在 VoiceStudio 设置里给每个客户端分配专属音色

**测试环境**：VoiceStudio 0.5.8，Apple Silicon（MPS）加速，当前引擎 omnivoice。可选配音引擎还有 `kittentts`、`mlx-audio`；自定义音色 `Demo Voice`、`The Neighbor`。

**测试结果**：

- 配音输出 wav，24kHz 单声道 16bit。首句 145 秒（模型首次加载），之后约 1 秒一句。
- 用真实配音加 `项目测试` 的分镜图和视频，渲染了竖屏、横屏两条样片，各 5.1 秒，渲染约 4 秒；音量平均 -16.3 dB、峰值 -1.9 dB，无破音；字幕时间与配音对得上。
    - `~/toonflow-workspace/_render-test/成片-voicestudio-DramaVertical.mp4`
    - `~/toonflow-workspace/_render-test/成片-voicestudio-DramaHorizontal.mp4`
- 转写接口支持 `response_format=verbose_json` 加 `timestamp_granularities[]=word`，能返回每个字的起止时间。

**注意事项**：

1. **模型许可**：首次使用要在 VoiceStudio 的 Model Catalogue 里接受许可，否则配音请求返回 403。`k2-fsa/OmniVoice` 为 **CC-BY-NC（仅限非商业）**，`higgs-audio-v2-tokenizer` 未写明许可。漫剧若要商用变现，需换引擎或另行确认授权。
2. **首次配音较慢**：模型加载约 2–3 分钟，Toonflow 第一次配音慢不是卡死。
3. **转写文字不能直接当字幕**：输出为繁体（「趕」「瀋家大門」），「她」识别成「他」，且没有标点。以后做精确对齐时，字幕文字仍用剧本台词，只借用转写的时间点。

### 三、后续

- 当前字幕按配音时长分配，效果可用，暂不接转写精确对齐；制作中遇到长句、多停顿对不准时再加。
- 测试文件夹 `~/toonflow-workspace/_render-test` 暂时保留。
- 以上改动仍未提交 git。