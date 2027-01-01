# 徐陆宇 A214002 — NoteNest Project 2 操作指南

## 1. 打开 Android Studio
1. 下载并解压项目 ZIP。打开 Android Studio → Open → 选中 A214002_XU_LUYU_NORIZAL_Project2（能看到 settings.gradle.kts 的文件夹）。
2. File → Settings → Build, Execution, Deployment → Build Tools → Gradle → Gradle JDK 选 JDK 17。若只有 21，也可使用 21；不要选 25。不要修改 Gradle wrapper 版本。
3. Tools → SDK Manager → 安装 Android API 35、Build-Tools 35.0.0。
4. 点击 Sync Project with Gradle Files。第一次下载依赖需要网络，等待完成。
5. 选手机模拟器或连接真实 Android 手机（建议真机用于摇动传感器演示），点绿色 Run。
6. 登录：A214002 / 123456（或 Fill demo account）。这是本地课堂演示登录。

## 2. Firebase（一定要做，才能达到云端评分要求）
1. 打开 https://console.firebase.google.com ，登录自己的 Google 账号，Create project。
2. Add app → Android Android 包名填写：
   com.example.a214002_xu_luyu_norizal_project2
3. 下载 google-services.json，放到项目 app 文件夹里面，不是在项目根目录。例如：
   A214002_XU_LUYU_NORIZAL_Project2/app/google-services.json
4. Firebase 左栏 Authentication → Get started → Sign-in method → Anonymous → Enable → Save。
5. Firestore Database → Create database → 选区域 → Production mode。
6. Firestore Database → Rules → 打开项目根目录 firestore.rules，全文复制粘贴到控制台 → Publish。
7. 回 Android Studio，重新 Sync Gradle，然后 Run。
8. Home → Study Community → Refresh from server。填写 Title = Study tips、Topic = Revision、Tip = Review flashcards every day. 勾选分享确认，点 Publish tip。
9. 等到 Published / synced 提示后，在 Firebase 控制台 Data 中进入 study_tips，看到实际文档，证明云端存储成功。
10. 返回软件，刷新列表或重新进入页面；点击 Save to My Notes 把社区内容保存回 Room。可以展示自己帖子的删除功能。

注意：不要把 Firestore 规则设置为 allow read, write: if true。没有 Firebase 配置时，云端页会明确提示，其他功能仍可使用。匿名 Firebase 用户不是本地演示登录用户。社区帖子属于公开给应用内已认证用户共享的内容，不要填写隐私信息。

## 3. 现场演示的顺序
- 登录 → Home（展示三个新增功能）
- Add Note：例如 Title=Mobile Programming, Category=TM2213, Content=Room stores data locally, Priority=High
- My Notes → View Details → Edit Note → Save Note，展示 CRUD
- Study Planner → Add Task → 勾选完成；Study Summary 确认完成率
- Timer：开始，返回首页，再进 Timer，展示计时状态；可暂停
- Flashcards：Question=What is Room? Answer=A local database library.
- Shake Review：真机轻轻摇动，观察 X/Y/Z 数据、Detected 数字和答案变化
- Book Finder：搜索 computer science，等待真实作者和书名出现，再点 Save reference to My Notes
- Study Community：发布 tip、刷新，再到 Firebase Data 核对数据
- Profile：修改目标；退出后重新登录证明本地数据仍在
- Android Studio → View → Tool Windows → App Inspection → Database Inspector → 选择 app 进程 → notenest_project2.db → 展示 notes、study_tasks、flashcards。

## 4. 提交
1. 用真实运行录屏制作不超过 3 分钟的 Project 2 VSR；参考 DEMO_QA.md（英文讲稿和操作顺序）。
2. Lab1–5、Project1、Project2 七个视频传 YouTube，设置 Unlisted（不公开）。
3. 打开 docs/portfolio-data.js，填写七个视频链接、Github 项目链接，替换真实截图文件路径。截图放 docs/evidence/。
4. 双击 docs/index.html 预览 e-Portfolio。确认所有内容和反思符合自己的实际学习经历。
5. 创建 GitHub 仓库 A214002_XU_LUYU_NORIZAL_Project2。上传项目、README、docs 文件夹；不要上传 local.properties、build 文件夹和 google-services.json。
6. GitHub 仓库 → Settings → Pages → Deploy from a branch → main → /docs → Save，等待生成 GitHub Pages 地址。
7. UKMFolio → New Entry：Project 2 / SDG 4 / NoteNest / VSR Link 填 e-Portfolio 地址（不是直接填 YouTube 地址）。
8. 老师要求会现场改代码，练习 DEMO_QA.md 里的 4 类问题。确认课程导师正式姓名拼写。

原 Project 1 和 Lab 5 的功能被保留；Project 2 是新的应用包 ID，可与旧程序同时安装，旧程序已保存的笔记不会自动转移。源代码已完成静态检查，API 服务实际返回数据；本工作环境没有 Android SDK、Gradle 下载失败，所以必须在自己电脑构建和运行。Firebase 属于你自己的账号，必须完成上面的配置。视频与真实截图也需要你完成录制，不能用模拟证据代替。
