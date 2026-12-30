
手机云端编译说明（GitHub Actions）

本工程已加入 GitHub Actions 自动编译配置。需要用手机浏览器操作 GitHub：
1. 登录或注册 GitHub。
2. 创建一个新的空仓库（Repository），例如 chiikawa-macaron-icon-pack。
3. 解压本 ZIP，将里面所有工程文件和 .github 文件夹上传到仓库根目录（不要把外层文件夹再套一层）。
4. 打开仓库的 Actions 页面；如果 GitHub 提示启用 Actions，选择允许。
5. 选择 “Build Chiikawa Icon Pack APK”，点击 “Run workflow”。
6. 等待运行完成（绿色勾号），打开该次运行页面，在 Artifacts 下载 chiikawa-macaron-debug-apk。
7. 解压下载的 artifact ZIP，得到 app-debug.apk，再传到手机安装。

注意：
- 这是 debug APK，仅用于个人测试。
- GitHub 网页手机端上传整个目录可能比较麻烦；如页面无法上传文件夹，可逐个上传，或使用 GitHub 网页提供的 Upload files 功能。
- 编译成功不代表已通过一加 Ace 3V / OxygenOS 16 原厂桌面兼容性验证；需要安装后实际测试。
