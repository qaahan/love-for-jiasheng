写给赵家声的告白网页｜音乐修复版

音乐修复：
- 使用参考项目仓库中的 bgm.mp3 官方原始文件地址（仓库名统一为小写）。
- 播放按钮置于动画层上方，避免被星空 Canvas 覆盖。
- 增加加载中、播放中、暂停、加载失败与点击重试状态。
- 浏览器禁止自动播放，因此需要访问者主动点击右上角音乐按钮。
- 音乐来源仓库：https://github.com/qzydustin/love-letter-website
- 原始音乐文件：https://github.com/qzydustin/love-letter-website/blob/main/bgm.mp3

发布步骤：
1. 解压 ZIP。
2. 把 index.html 和 assets 文件夹一起上传到 GitHub 仓库根目录。
3. 如果仓库原来有旧的 index.html，选择覆盖。
4. GitHub 仓库 Settings → Pages → Build and deployment，选择 Deploy from a branch。
5. Branch 选择 main，目录选择 /(root)，点击 Save。
6. 等待 Pages 部署完成，在 Settings → Pages 复制公开网址，发给对方。
7. 测试音乐时请用 HTTPS 网址打开，并点击右上角“♫ 播放音乐”。浏览器不会允许网页未经点击自动发声。

提醒：公开页面中的照片和文字任何获得链接的人都可能看到；确认照片及音乐具有公开分享权限。
