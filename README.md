# 派对游戏合集

单文件网页派对游戏，无需后端，手机浏览器直接玩（联机使用 PeerJS 点对点，房主页面需保持打开）。

| 游戏 | 路径 | 人数 | 简介 |
|---|---|---|---|
| 离谱黑市 | `lipu-heishi/` | 2–8 | 倒卖离谱商品、听八卦、骗朋友 |
| 脑力对赌 | `naoli-duidu/` | 2–8 | 记 6 样东西 + 常识题 + 回忆题，押注计分 |
| 拼写大乱斗 | `pinxie-daluandou/` | 2–8 | 英文单词拼写比赛，暗中用冰冻/迷雾/乱序/催命捣乱，支持电视大屏 |

## 目录结构

```
index.html            游戏列表首页（兼容旧的根目录 ?room= 链接）
lipu-heishi/index.html
naoli-duidu/index.html
pinxie-daluandou/index.html
```

每个游戏都是一个独立的 `index.html`（原生 JS/CSS，无构建步骤）。新增游戏：新建子目录放 `index.html`，并在根目录 `index.html` 加一张卡片。

## 部署

GitHub Pages：Settings → Pages → Deploy from a branch → `main` / root。
