# superagent-playground
Test repository for dsh-superagent

## 贪吃蛇 (Snake)

一个无需构建、打开即玩的浏览器贪吃蛇小游戏，全部逻辑都在单文件 [`index.html`](index.html) 中，不依赖任何外部资源。

- **运行**：直接用浏览器打开 `index.html`；或在仓库根目录执行 `python3 -m http.server 8000`，然后访问 <http://localhost:8000/>
- **操作**：方向键 / `W` `A` `S` `D` 移动，`空格` 暂停或继续，`R` 重新开始；手机上可滑动屏幕或使用屏幕方向键
- **规则**：吃到红色食物 +10 分并变长，撞墙或咬到自己即游戏结束；速度随得分逐渐加快，最高分保存在浏览器本地
