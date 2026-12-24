# Three.js 游戏实验室

多轮生成式 3D 游戏基准的最终可玩产物展示。点击首页即可直接游玩，所有 HTML 均为自包含离线文件。

## 游戏

### 零号竞技场 · Arena Zero（第一人称 5v5 团队竞技射击）

- 第 5 轮 · 主菜单与地图、第 6 轮 · 战术投掷物、第 7 轮 · 竞技赛制（codex / kimi 两版）：见 [Release: games-g1-2026-12](https://github.com/Xnhyacinth/threejs-games/releases/tag/games-g1-2026-12)（下载 `threejs-games-g1-html-2026-12.zip` 解压后本地打开）。
- 大体积自包含 HTML 不纳入 Git 跟踪，Release 提供完整离线文件。

### 符文前线 · Rune Frontline（3D 塔防）

- 第 7 轮 · 波次与 Boss：`g7/codex/cp7.html` / `g7/kimi/cp7.html`
- 第 8 轮 · 战役与检查点：`g7/codex/cp8.html` / `g7/kimi/cp8.html`
- 第 9 轮 · 最终整合：`g7/codex/cp9.html` / `g7/kimi/cp9.html`

## 使用

```bash
python3 -m http.server 8000
# 打开 http://localhost:8000/
```

或直接双击任意 `cp*.html` 文件（自包含，无需服务）。

## 说明

- 仅公开游戏本体，评测评分与过程资料不在此仓库。
- 各轮产物同时提供 `codex` 与 `kimi` 两个模型版本；不包含评测脚本或内部评分记录。
