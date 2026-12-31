# 时笺 · 版本记录

## [时笺 1.7.5](https://github.com/yangmufan-pyy/Chronote-Android/releases/tag/v1.7.5)

- 词酷和 LongHaul Vocab 的拼写快捷键一致。有内容时按回车或空格提交，留空时记为「不会」。看到反馈后再按任一键继续。两次按键可以混用，按住不连跳。短语用 Shift + 空格分词。
- 新建日程时，在「重复规则」选择「指定日期内每天重复」。开始和结束当天都安排，截止后自动停止。
- 在「设置 → 外观 → 界面材质」选择液态玻璃，动态玻璃可选关闭、柔和或明显，背景流光可以单独开关。

## [时笺 1.7.4](https://github.com/yangmufan-pyy/Chronote-Android/releases/tag/v1.7.4)

修复外刊生成时多段正文被误读成一段的问题。精读校验失败时显示具体原因，可保留草稿并按需修复。请优先更新负责生成的电脑端。

- 长文和双短文仍按原来的词数、逐段译文、重点搭配、长句分析与重复段落要求校验。
- 同一期只显示一条提示。可读取的草稿保留在个人同步空间。重试时保留合格短文，缺少解析时只补解析，篇幅稍短时可补段。
- 在「英语学习 → 外刊」手动生成或修复，每次点击最多请求一次 AI。旧版未保留的失败回复需要重新生成。

## [时笺 1.7.3](https://github.com/yangmufan-pyy/Chronote-Android/releases/tag/v1.7.3)

词酷和 LongHaul Vocab 独立打卡。在「英语学习 → 概况」点选学习组，按日期查看新学、复习和首轮拼写正确率。

- 两组分别统计连续和累计天数。完成该组认词即打卡，拼写可选。
- 首轮正确率按答对数除以已答数计算。「不会」计错，重拼不重复计入，未作答显示「未测试」。
- 无法可靠拆分新学和复习的历史记录保留通过总数。

## [时笺 1.7.2](https://github.com/yangmufan-pyy/Chronote-Android/releases/tag/v1.7.2)

词酷和 LongHaul Vocab 可分别设置关闭拼写、学完后询问或自动开始。升级沿用原选择，保留两组学习和拼写记录。 在「英语学习 → 词酷 → 背词计划」或「学习设置」中分别选择并保存。

## [时笺 1.7.1](https://github.com/yangmufan-pyy/Chronote-Android/releases/tag/v1.7.1)

在「英语学习 → 词酷 → 背词计划」中预设整组拼写，选择关闭、学完后询问或学完自动开始。保存后两组共用，和「学习设置」同步。自动开始后仍可跳过，打卡不受影响。

## [时笺 1.7.0](https://github.com/yangmufan-pyy/Chronote-Android/releases/tag/v1.7.0)

词酷和 LongHaul Vocab 拼写支持回车提交、空格标记不会。查看结果后再按一次进入下一词，短语用 Shift + 空格分词。

## [时笺 1.6.10](https://github.com/yangmufan-pyy/Chronote-Android/releases/tag/v1.6.10)

- 在「英语学习 → 今日」直接学词酷和 LongHaul Vocab。两组进度独立，在「词酷 → 背词计划」分别设置每日新词数和复习数。
- LongHaul Vocab 默认每天 10 新、10 旧，优先未完成和到期的复习词，旧词不足按实际数量安排。已开始的组保留进度，调整从下一组生效。
- 完成任一组认词即自动打卡，同一天只计一次。概况展示连续天数、累计天数和近 14 天两组通过数。
- 翻卡后居中显示，长释义可在卡内滚动。拼写结果明确区分对错，错拼时对照正确答案。

## [时笺 1.6.9](https://github.com/yangmufan-pyy/Chronote-Android/releases/tag/v1.6.9)

本次仅更新平板。正式版构建号为 45，已安装 Beta 1（44）的平板可直接覆盖升级，无需卸载。手机和 Windows 保持 1.6.7。

- 启动动画、日程和侧栏在平板底部自然衔接，兼容保留系统手势条的环境。
- 若底边仍有色差，可在「设置 → 外观 → 高级 → 底边融合」选择当前明暗模式的全屏截图校色。只在本机保存颜色，截图不上传。
- 在「设置 → 数据与更新」检查更新，无需开启测试版。

## [时笺 1.6.8](https://github.com/yangmufan-pyy/Chronote-Android/releases/tag/v1.6.8)

平板打开「设置 → 数据与更新 → 检查更新」即可覆盖升级，无需卸载。平板和通用 APK 构建号为 43。手机和 Windows 继续使用原版 1.6.7。

- 启动画面、日程背景和侧栏延伸至底边，避免把手势区误当成软键盘留出一条色带。
- 支持的平板在全屏手势导航下默认收起底栏，从底边上滑可临时唤出。可在「设置 → 外观 → 高级 → 沉浸式底栏」关闭。保留三键导航和分屏操作。
- 鸿蒙兼容环境的系统栏显示仍取决于宿主支持。

## [时笺 1.6.7](https://github.com/yangmufan-pyy/Chronote-Android/releases/tag/v1.6.7)

- 手机和平板的启动背景延伸到透明系统栏下方，保留内容安全区。旧系统使用主题渐变过渡。
- 词酷和 LongHaul Vocab 拼错的词自动进入下一轮，拼对后完成。提交后查看巩固词卡，按已有词典补充中英释义。
- 词书、学习目标、拼写设置及时间、日期选择弹窗跟随主题。

## [时笺 1.6.6](https://github.com/yangmufan-pyy/Chronote-Android/releases/tag/v1.6.6)

- 英语学习的「今日」在词酷下方新增 LongHaul Vocab，可直接开始或继续精背。两组独立计数。
- 默认新词按难度分层随机混排，过滤基础高频词和常见变形。候选充足时每 10 个新词按 3、4、3 分配。同一天换设备可接着学。
- 升级后旧版未完成的长期精背组不再续学，下次开始时重新抽词。已完成的历史组和普通词酷进度保留。
- 外刊每四天安排两天长文和两天双短文，六个主题轮换。当天分配固定，只在点击生成后调用 AI，旧文章保留。
- 月历按原始日期自动显示名称与周年数。编辑和删除作用于原标注。2 月 29 日的纪念日在平年显示于 2 月 28 日，闰年恢复原日。

## [时笺 1.6.5](https://github.com/yangmufan-pyy/Chronote-Android/releases/tag/v1.6.5)

三端可直接在「设置 → 数据与更新」检查更新，无需开启测试版。更新后优先读取个人后端的版本清单，安装包继续从 GitHub 下载。请保留原应用和数据。

- 英语学习新增独立学习设置、词书与参考词典导入、多个可选扇贝来源及 LongHaul Vocab。个人词典、索引和学习记录不随应用分发。
- 模糊再答对一次，不认识再答对两次。可撤回不认识，整组完成后可选拼写和错拼复习。词汇量自测展示估算结果。
- 外刊每天手动生成一篇长文或两篇短文，保留精读历史。长按查词后点空白收起。
- 月历可添加、修改、删除特殊日子，通过账号同步。

## [时笺 1.6.4](https://github.com/yangmufan-pyy/Chronote-Android/releases/tag/v1.6.4)

- 平板系统启动窗口和双环采用一致的冷光明暗底色，减少图标展开后到手写动画前的白闪。鸿蒙兼容环境即使以小窗口启动平板包，也沿用平板启动色。
- 页面准备好再切换上下栏配色。保留原来的白底黑线桌面图标、手写速度和自定义主题。
- 本次更新平板包和旧版通用包，Android 版本代码为 31。手机专用包和 Windows 继续使用 1.6.3。

## [时笺 1.6.3](https://github.com/yangmufan-pyy/Chronote-Android/releases/tag/v1.6.3)

- 平板闹钟使用随主题变化的 24 小时时间选择器，支持上下滑动和键盘输入。修复横屏、分屏下确认按钮被裁切的问题。
- 手机和平板启动时提前应用主题色，在页面就绪后衔接双环和手写动画，减少闪白。修复重复窗口尺寸通知导致的动画中断，保留约一秒的手写节奏。

Windows 内部构建号为 2026.12.26.5，Android 版本代码为 30。

## [时笺 1.6.2](https://github.com/yangmufan-pyy/Chronote-Android/releases/tag/v1.6.2)

- 启动时，Chronote 手写时长从 2.75 秒缩短至约 1 秒。中间连笔提速，转弯和收笔放缓，最后补上 t 的横笔。
- 完整字样停留约 0.2 秒，再收成双环过渡到首页。保留深浅主题适配、跳过和关闭动画的选项。

Windows 内部构建号为 2026.12.26.4，Android 版本代码为 29。

## [时笺 1.6.1](https://github.com/yangmufan-pyy/Chronote-Android/releases/tag/v1.6.1)

- 在「每日测验 → 历史习题」选择「昨天」，勾选「只看已批改」，就能直接复盘，无需切换日程日期。
- 支持按日期或主题分组，搜索题目、主题或日期。雅思写作区分 Task 1 和 Task 2。
- 打开习题可对照原题、图表、作答和批改。再次提交会保留上次的批改，返回列表时保留筛选和浏览位置。
- 历史习题读取已保存的作答和批改。旧版未保存或已清理的内容无法补回。复盘时不会重新调用 AI。

Windows 内部构建号为 2026.12.26.3，Android 版本代码为 28。

## [时笺 1.6.0](https://github.com/yangmufan-pyy/Chronote-Android/releases/tag/v1.6.0)

- 随记新增心形收藏。列表和编辑工具栏均可操作。「只看收藏」可与搜索、分类一起使用，收藏标记随同一账号跨设备同步。
- 新增本机闹钟插件，支持待办说明、按星期重复、导入铃声、振动和稍后提醒。系统提供 vivo《新世界》时优先使用，否则使用默认铃声。
- 手机和平板将「更多」放到「设置」前，电脑保留左侧导航。
- 三端统一版本号。Windows 内部构建号为 2026.12.26.2，Android 版本代码为 27。

## [Android 0.5.20 和 Windows 2026.12.25.5](https://github.com/yangmufan-pyy/Chronote-Android/releases/tag/v0.5.20)

- 启动时让双环图标引出第一笔，手写部分约 2.75 秒。启动底色跟随深浅主题，减少窗口切换时的闪白。
- 提前准备画布和日程首页，让收笔、双环成形和落位连贯起来。轻触或按键仍可跳过动画。

## [Android 0.5.19 和 Windows 2026.12.25.4](https://github.com/yangmufan-pyy/Chronote-Android/releases/tag/v0.5.19)

- 约 2.75 秒写完 Chronote。手写时只补画新笔迹，暂停背景流光重绘，首页进入时去掉全屏动态模糊。
- 安卓手机、平板和通用包统一使用白底黑线双环，避免白色桌面底板遮住白色线条。电脑版图标不变。

## [Android 0.5.18 和 Windows 2026.12.25.3](https://github.com/yangmufan-pyy/Chronote-Android/releases/tag/v0.5.18)

- 启动时逐笔写出 Chronote，字母 ono 变成双环图标，再过渡到日程首页。笔迹和背景跟随当前主题。
- 支持轻触、点击或按键跳过。「设置 → 外观 → 高级」可在本机关闭启动动画。系统启用减少动态效果时自动跳过。
- 使用屏幕刷新回调实时绘制。实际帧率取决于设备、系统设置和 WebView。

## [Android 0.5.17 和 Windows 2026.12.25.2](https://github.com/yangmufan-pyy/Chronote-Android/releases/tag/v0.5.17)

- 自定义色组在同一账号下加密同步，支持已有色组合并、改名、调色、切换和删除。
- 旧版安卓可在「数据与更新」获取通用安装包，手机、平板分包继续使用各自的更新包。

## [Android 0.5.16 和 Windows 2026.12.25.1](https://github.com/yangmufan-pyy/Chronote-Android/releases/tag/v0.5.16)

- 设置的外观页可命名和编辑自定义色组，分别保存浅色、深色配色。
- 安卓学习页将栏目、导入操作和外部工具分开显示。
- 安卓手机和平板分别提供安装包。旧版请按设备手动覆盖安装一次。

## [Android 0.5.13](https://github.com/yangmufan-pyy/Chronote-Android/releases/tag/v0.5.13) · 手机与平板分别适配

- 手机使用带细灰边的白色双环，白色底板上也能看清。
- 平板沿用 0.5.11 的纯白透明图标。系统报告的最小宽度达到 600 dp 时，自动使用平板资源。
- 已安装 0.5.12 的平板可以直接覆盖更新。Windows 仍为 2026.12.24.3。

## [Android 0.5.12](https://github.com/yangmufan-pyy/Chronote-Android/releases/tag/v0.5.12) · 修复白底图标

- 普通图标和圆形图标的白色双环增加细灰边，解决部分桌面显示空白白圆的问题。
- 新增「时笺 · 透明双环」桌面小组件。适合深色壁纸，轻点纯白双环即可打开时笺。
- Windows 仍为 2026.12.24.3，无需重新安装。

## [Android 0.5.11 与 Windows 2026.12.24.3](https://github.com/yangmufan-pyy/Chronote-Android/releases/tag/v0.5.11) · 透明双环图标

- 图标去掉下方的花体字，只保留白色双环线条。应用名称仍为「时笺 · Chronote」。
- Windows 窗口和任务栏直接读取与程序图标相同的透明图层。
- 手机和平板的常规图标、圆形图标均改用透明 PNG。部分系统桌面或兼容环境可能自行添加底板。

## [Android 0.5.10 与 Windows 2026.12.24.2](https://github.com/yangmufan-pyy/Chronote-Android/releases/tag/v0.5.10) · 时笺新图标

- 时笺换用透明底的白色 ONO 双环简标，下方配小写手写体 chronote。深色壁纸下白色线条更清晰。
- Windows 桌面快捷方式、窗口和任务栏同步更新。手机和平板的桌面图标适配圆形和圆角遮罩。
- 此次更新仅调整图标。手机和平板可在「设置 → 数据与更新 → 软件更新」中检查更新，直接覆盖安装，保留原有资料。

## [Android 0.5.9](https://github.com/yangmufan-pyy/Chronote-Android/releases/tag/v0.5.9) · 「更多」分级导航

- 手机和平板的「更多」按学习与练习、目标与成长、行程与旅行、生活趋势、休闲娱乐分组，只显示已启用的功能。
- 收起时预览组内名称，展开后查看用途。再次打开菜单时，自动展开当前页面所在分类并标记当前位置。
- 「插件库」固定在菜单底部，方便添加或管理功能。Windows 版沿用 2026.12.24.1。

## [Android 0.5.8 与 Windows 2026.12.24.1](https://github.com/yangmufan-pyy/Chronote-Android/releases/tag/v0.5.8) · 随记与插件库

- 插件库新增搜索和折叠分类，输入「雅思」等关键词即可找到相关功能。
- 随记支持从相册或文件管理器拖入照片，按住照片右上角的手柄可调整顺序。连续插图时收起空白段落，正文下方显示字数，保存、撤销和重做固定在编辑区左上角。
- 手机和平板可长按记录、资料或任务打开操作菜单。备选箱支持按住手柄拖动任务。
- 修复部分旧版 WebView 无法读取随记的问题，改进含照片的同步数据传输。

请在原安装环境中覆盖更新，保留本机数据。鸿蒙兼容环境下的随记同步与跨应用拖图仍待真机验证。若来源应用不支持拖放，可用「插入照片」。

## [Android 0.5.7](https://github.com/yangmufan-pyy/Chronote-Android/releases/tag/v0.5.7) · 测验同步修复

手机和平板打开「每日测验」后会核对缺失的作答、批改与成长记录。也可点「核对云端作答」手动检查。题包仍在时，缺失的本机草稿不会触发云端删除。请直接覆盖安装，保留原有数据。Windows 版沿用 2026.12.22.1。

## [Android 0.5.6 与 Windows 2026.12.22.1](https://github.com/yangmufan-pyy/Chronote-Android/releases/tag/v0.5.6) · 学习同步与雅思写作

- 每日测验自动保存草稿。登录同一工作区后，电脑、手机和平板可接续作答，批改和成长记录随草稿同步。
- 雅思写作在宽屏左右分栏，手机上下分区。批改直接显示在答案下方，包含四项估分、逐句精批、结构与逻辑、语言提升、两版范文、学习建议和成长记录。
- 内置 [ielts-writing v1.0.0](https://github.com/YANZHANLIN/ielts-claude-skills) 写作规则。按 7.5+ 目标提供建议，分数仅供练习参考。专项练习、图表依据不足时不估整篇总分。
- 优化 Windows 任务栏图标。

在「设置 → 数据与更新 → 软件更新」检查更新。使用批改前，在当前设备的「设置 → AI 助手」配置 DeepSeek 官方接口、模型及密钥。确认批改后，题目、作答和填写的图表事实将发送给 DeepSeek，一次完整批改使用三次 API 请求，费用由个人账户承担。

## [Android 0.5.4 与 Windows 2026.12.21.2](https://github.com/yangmufan-pyy/Chronote-Android/releases/tag/v0.5.4) · 桌面图标

- Windows 快捷方式图标去除多余透明边距，适配不同显示缩放。
- Android 手机和平板使用自适应图标，绿色背景随桌面图标形状铺满。原有纸笺和时钟图案保留。

## [Android 0.5.3 与 Windows 2026.12.21.1](https://github.com/yangmufan-pyy/Chronote-Android/releases/tag/v0.5.3) · 顶栏、底栏与设置标签

- Windows 标题栏和 Android 手机、平板状态栏与页面上沿采用相同的颜色。切换主题、材质或明暗模式时自动更新。
- 液态玻璃使用当前主题的环境光色，从顶栏平滑过渡到页面流光。平板左栏上方的状态栏也保持同色。
- 安卓底部手势区根据悬浮或贴底布局，分别与页面背景或导航面板衔接。
- 设置页的五个标签共用圆角底栏，短下划线标出当前选项。
- 无需重新设置主题或安装配色集。Windows 的三种导航布局仍在左侧。

## [Android 0.5.2 与 Windows 2026.12.20.2](https://github.com/yangmufan-pyy/Chronote-Android/releases/tag/v0.5.2) · 外观与统计

- 新增[外观设置](README.md#looks)。Windows 保留左侧导航，支持图标、图文和悬浮侧栏。Android 可选顶部导航。按钮形状与主题可分别设置。
- 经典、暖纸和冷光可以直接使用。时笺配色集提供五套可修改的明暗主题。支持纯色、毛玻璃、液态玻璃与主题导入导出。
- [日程统计](README.md#charts)可查看计划数量、完成趋势和标签占比。长期目标、休闲清单、情绪和财务增加图表。
- Windows 2026.12.20.1、Android 0.5.1 可以在应用内更新，旧版本请先备份再覆盖安装。

## [Android 0.5.1 与 Windows 2026.12.20.1](https://github.com/yangmufan-pyy/Chronote-Android/releases/tag/v0.5.1) · 应用内更新

- 在「设置 → 数据与更新」查看当前版本、上次检查时间、版本说明和下载进度。默认仅提示正式版，可单独开启测试版。
- Windows 增加应用内提醒、发布清单签名验证、保存后原位替换和自动重启。
- Android 手机和平板在应用内下载，校验后直接打开系统安装确认。保留系统授权和取消选项。
- 从旧版升级请先手动覆盖安装一次。详见 [Windows 说明](README.md#windows) 和 [Android 说明](README.md#install)。

## [Android 0.5.0 与 Windows 2026.12.19.2](https://github.com/yangmufan-pyy/Chronote-Android/releases/tag/v0.5.0) · 同账号同步

- 日程之外，新增备选箱、标签、自定义颜色、当日备注、随记、照片、分类、资料与草稿等记录的加密同步。
- 行程、旅行、休闲、成长和 K 线数据可在同一账号的电脑、手机与平板间合并。安装和授权按设备管理。
- 大文件分段提交，传输未完成时不替换已有文件。出现不同修改时，可以在设置中导出本机冲突副本。
- 首次升级前请分别备份，登录会合并本地数据，删除也会同步。请阅读[同步范围与例外](README.md#sync)。
- 新增[计划备选箱和标签图解](README.md#inbox)以及[九个插件的使用说明](README.md#plugins)。

## [Windows 2026.12.19.1](https://github.com/yangmufan-pyy/Chronote-Android/releases/download/v0.4.1/Chronote-Windows-x64-2026.12.19.1.exe) · x64 桌面版

- 以独立 EXE 提供完整桌面应用，包含 9 个内置插件和集成测验模块。
- 去掉左上角三色装饰点，保留单行标题和可选桌宠。
- 新用户直接运行。已有用户保存内容、退出程序后覆盖原 EXE。详见 [Windows 使用与升级说明](README.md#windows)。

## [Android 0.4.1](https://github.com/yangmufan-pyy/Chronote-Android/releases/tag/v0.4.1) · 界面适配与公开更新

- 手机和平板按系统栏和屏幕开孔位置调整可用显示区域。键盘收起后重新计算页面高度。
- 平板底部手势区域延续当前页面配色，侧栏背景延伸到屏幕边缘。支持经典和暖纸两种配色的明暗模式。
- 去掉标题前的三色装饰点。手机不再加载或列出桌宠插件，平板保留桌宠。手机 8 个插件，平板 9 个。
- 本机模式可以离线安装随包插件。检查和下载后续完整更新包无需登录时笺，安装由 Android 提示确认。
- 保持原有应用包名与签名。0.4.0 及更早版本请从 GitHub 下载 APK，手动覆盖安装一次。

[使用说明与备份范围](README.md) · [所有安装包](https://github.com/yangmufan-pyy/Chronote-Android/releases)
