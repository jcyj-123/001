# Island Strike · Battle Royale

浏览器即玩的 PUBG 风格第一人称生存射击小游戏，基于 HTML、CSS、JavaScript 和 Three.js。

## 运行

直接用浏览器打开 `index.html` 即可。Three.js 从 jsDelivr CDN 加载，首次启动需要网络连接。

## 操作

- 桌面：WASD 移动、空格跳跃、鼠标瞄准、鼠标左键射击、R 换弹。
- 手机/平板：横屏游玩；左下摇杆移动，右侧拖动视角，JUMP 跳跃，按住 FIRE 射击，RELOAD 换弹。
- 目标：消灭所有敌人并留在安全区内；安全区会逐渐缩小。

## GitHub Pages 发布

将本目录的 `index.html`、`style.css`、`game.js` 与 `.nojekyll` 上传至 GitHub 仓库根目录，然后在 **Settings → Pages** 选择 `Deploy from a branch`、`main` 分支和 `/ (root)`。

当前执行环境没有 Git、GitHub CLI，也没有绑定的 GitHub 仓库远程地址，因此无法从此处直接推送。项目文件可以直接上传到你自己的仓库发布。
