# 笼中高歌 · Singing in the Cage

AI 视频 + AI 音乐创作项目。用 Hermes（视频+歌词）、Codex（代码）、GitHub（托管）打造。

## 内容
- `index.html` — 歌曲落地页（GitHub Pages 自动发布）
- `song_笼中高歌.md` — 完整歌词 + Suno 提示词 + 素材对应关系
- `Suno_粘贴即用.txt` — 直接粘进 Suno Custom Mode 出歌
- `制作步骤.md` — 7 步执行清单

## 本地预览
```
cd cage-song-studio
python -m http.server 8000
# 浏览器打开 http://localhost:8000
```

## 发布到 GitHub Pages
1. 在 GitHub 建仓库（如 `cage-song-studio`），把本目录内容 push 上去
2. 仓库 Settings → Pages → Source: main 分支 / root
3. 访问 https://<用户名>.github.io/cage-song-studio

## 工具链
Hermes（生成视频/写词）→ Codex（写落地页）→ GitHub（托管发布）→ 平台变现
