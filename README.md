# 半年英语练习 · English Journey

一个半年期的英语听说练习打卡工具，以静态网页形式运行在 GitHub Pages 上，可以添加到 iPhone 主屏幕当 App 用。

这个仓库只放公开的程序代码，不包含任何个人记录、令牌或设置。

## 功能

- 每日打卡：按阶段设定每项的分钟目标，有计时器、进度环和打卡章。
- 每日听力链接，点开就能听：一期 BBC 6 Minute English 用来精听，一个 TED 演讲用来泛听，每天自动轮换。
- 逐句听写和影子跟读，朗读使用设备自带的英文语音。
- 口语练习的角色扮演提示词、带闪卡复习的表达本、带里程碑的半年计划，以及进度统计。
- 所有日期都按北京时间（Asia/Shanghai）计算，不受设备自身时区影响。

## 数据与同步

记录保存在浏览器的 localStorage 里。配置同步后，还会通过 GitHub Contents API 写入**另一个私有仓库**里的 `english-data.json`。

- 在每台设备上打开“设置”，填写 GitHub 用户名、私有仓库名和一个 Fine-grained 访问令牌。令牌只授权这一个仓库，权限只给 **Contents：读写**，其他都不需要。
- 令牌只保存在这台设备浏览器的 localStorage 里，不会提交到仓库，也只会发送给 api.github.com。
- 如果目标仓库是公开的，程序会拒绝同步。
- 打开页面、切回页面、恢复联网时，以及每次修改后几秒钟，都会自动同步。每天的记录和每条表达按最后修改时间逐条合并，删除操作会保留删除标记，不会被另一台设备“复活”。
- 设备丢失时，到 GitHub → Settings → Developer settings 里吊销它的令牌即可。

## 部署

1. 把 `index.html`、`manifest.json`、`icon-pink-180.png`、`icon-pink-512.png` 和 `.nojekyll` 放到一个公开仓库的根目录。
2. 进入 Settings → Pages，选择从分支 `main`、文件夹 `/ (root)` 部署。
3. 用 Safari 打开 Pages 地址，点“分享”→“添加到主屏幕”。
