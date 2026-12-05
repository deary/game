# EdgeOne 街机厅 20 合 1（静态源码存档）

爬取自 <https://me.edgeone.dev/>，2026-12-05 UTC。原站没有署名、没有版权行、没有公开仓库。

## 内容

- `index.html` —— 街机厅入口（分类筛选 + `iframe` 弹窗装载游戏，纯 CSS + 内联 JS）
- 20 个独立游戏页，每个页面自带全部逻辑，无外部依赖（Canvas 绘制、WebAudio 合成音效）：
  `plane.html`（雷霆战机 2.0）、`xiangqi.html`（中国象棋）、`gomoku.html`（五子棋）、
  `tank.html`、`contra.html`、`tetris.html`、`snake.html`、`game2048.html`、`minesweeper.html`、
  `pacman.html`、`breakout.html`、`pong.html`、`invaders.html`、`flappy.html`、`jumper.html`、
  `archery.html`、`catcher.html`、`memory.html`、`tictactoe.html`、`tiles.html`

## 缺失（服务端逻辑，不在静态文件里）

这三个是原站 EdgeOne Edge Functions，无法下载；实测契约如下：

| 接口 | 方法 | 请求 | 说明 |
| --- | --- | --- | --- |
| `/api/move` | POST | `{board, difficulty}` | 五子棋 AI 落子（空 body 返回 `500 Cannot read properties of undefined (reading '0')`） |
| `/api/xiangqi` | POST | `{board, ...}` | 中国象棋 AI 落子 |
| `/api/score` | POST | `{stageReached, fighterSkin, ...}` | 雷霆战机战绩提交，返回 `{status:"success", stageReached, fighterSkin, rank, edgeRegion, timestamp}` |

想离线跑通这三个游戏，需要自己实现对弈引擎（原页面自称 Alpha-Beta 剪枝）或反向代理原站接口。

## 本地预览

```bash
python3 -m http.server 8080
# 打开 http://127.0.0.1:8080/
```

## 版权说明

代码版权属于原作者，此处仅作个人存档/学习用途；原站未声明开源许可，公开分发前请自行评估。
