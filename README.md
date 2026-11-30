林知远 · 个人索引 / index

一个单文件、零构建的个人主页。视觉上借鉴了 studio 类站点的「技术文档」气质：四角取景框、等宽小字标签、编号索引、超大留白、悬停出图；配色仍严格用「薄荷奶咖」莫兰迪色卡。

文件结构

.
├── index.html    # 整站（结构 + 样式 + 交互 + 三张封面图全部内联）
└── README.md


只有一个文件，三张作品封面以 base64 内嵌在 HTML 里，因此不需要 assets 目录，直接放进 GitHub 仓库根目录即可，也不会出现图片链接过期或裂图。

本地预览

双击 index.html 即可；或：

python3 -m http.server 8000
# 浏览器打开 http://localhost:8000


上传到 GitHub

git init
git add .
git commit -m "feat: personal index（薄荷奶咖 + 技术文档式排版）"
git branch -M main
git remote add origin https://github.com/<你的用户名>/<仓库名>.git
git push -u origin main


用 GitHub Pages 上线

1. 仓库 → Settings → Pages
2. Source 选 Deploy from a branch，分支 main，目录 / (root)
3. 一分钟后访问 https://<你的用户名>.github.io/<仓库名>/

入口文件是 index.html，根目录部署无需额外配置。

页面结构
区块	标号	内容
Hero	—	大字号主标题、英文副行、版本号、坐标与索引编号
Works	# 01	三条作品索引行，悬停出图，点击侧滑看完整案例
Ethos	# 02	一段理念陈述 + 三条原则
Visual feed	# 03	六格图形练习，纯 CSS 生成，未用图片
Contact	# 04	大字号邀请、邮箱及复制按钮、四条社交链接
Marquee	—	底部无限滚动字带

视觉规范
变量	色值	用途
--bg	#e2ece1	全站主背景，极淡奶薄荷白
--bg-2	#dbe6d9	联系区等次级底色
--mint	#bfc8b7	卡片 / 标签 / 按钮 / 高亮块
--ink	#63524a	主文字与标题，全站无纯黑
--ink-2	#735b51	次要文字、强调、悬停色
--ink-3	#8b7b71	最浅一级标注

其他约定：卡片圆角 10–14px、按钮全圆角；阴影只用 0 18px 44px rgba(99,82,74,.18) 这类弥散值；不使用大面积高光渐变；中文用 Noto Serif SC（标题）与 Noto Sans SC（正文），英文标签统一等宽字体。

交互

- 悬停预览：鼠标在作品行上移动时，封面图跟随光标浮动（桌面端，触屏自动关闭）
- 侧滑案例：点击作品行，右侧抽屉滑出完整案例；Esc、点遮罩、点关闭均可退出，退出后焦点回到原行
- 实时时钟：顶栏 / 底栏显示本机时间，每秒刷新
- 滚动进场：标题按行上移揭示，区块淡入，同组错开 80ms
- 跑马灯：底部字带无限滚动，悬停暂停
- 复制邮箱：写入剪贴板并弹提示，不支持 Clipboard API 时降级为 execCommand
- 手机菜单：≤1100px 显示汉堡按钮，全屏菜单，点链接自动收起
- 导航高亮：滚动到对应区块时顶栏编号自动加深
- 开启系统「减少动态效果」后，所有动画直接呈现

需要替换的内容

- 姓名 / 标题：<title>、.sig、.display 两行主标题、.hero-sub、页脚
- 元信息：v2.0 — rev.b、001/006、QINGDAO, CN、Est. 2018
- 作品行：三个 <article class="work"> 的编号、标题、描述、标签、年份；data-work 与脚本里的 DATA 键名对应
- 案例内容：脚本中的 DATA 对象，每条含 num / year / role / team / title / desc / points / tags
- 作品封面：每行 <img class="work-thumb" src="data:image/jpeg;base64,...">，换成自己的图时替换 base64 或改为 assets/xxx.jpg
- 联系方式：mailto: 链接、#copyBtn 的 data-email、四条 .social-row 的 href

说明

- 纯静态、无框架、无接口；作品详情来自页面内的数据对象
- 三张封面为 AI 生成的示意图，仅作版式占位，可随时替换为真实项目图
- 视觉笔记六格是 CSS 图形（网格、圆环、斜切、排线、圆点、画框），不加载任何图片
