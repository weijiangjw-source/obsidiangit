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