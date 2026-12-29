# Codex 工具介绍

从找一条消息到验收一份补丁

卷 03　 /　95 集　 /　70 分钟 · 2026-12-29

视频来源为抖音作者「有一个全栈的梦」的[《Codex 工具介绍》](https://www.douyin.com/collection/7714932214579857450/1)。本书依据各集简介和演示画面重新编写，补充案例、练习和核对方法。片中编号与数据用于教学。


同事发来一句「把昨天那份接回来」。先别急着找恢复按钮。昨天的东西可能是一段对话、一份未提交的文件、一项仍在执行的任务，也可能只是一个被挪走的侧栏入口。说清丢的是什么，才知道该查哪里。

本册以九十五集为索引。前半部分的英文下划线名称是演示中桌面助手使用的工具标识，适合用来理解动作和查找片段。使用时可直接用中文说明意图。后半部分以 `codex` 开头的才是终端写法。桌面功能随客户端及会话环境而异，演示里出现的入口未必在你的设备上开放。

**先查版本**　命令行部分参照本机 Codex CLI 0.180.0 的帮助。用 `codex --help` 看总表，再用子命令的 `--help` 看参数。示例里的中文编号、路径和功能名要换成实际值。涉及删除、迁移、服务管理的条目用来理解操作范围，普通阅读练习只查帮助即可。

## 第一章　定位一段对话

### 从标题找到发言人

把恢复历史想成翻会议记录。目录能告诉你哪天开过会，正文才能告诉你谁提议了什么。试着让助手「列出昨天网站项目里和按钮有关的会话，先不要展开」。选中合适的候选，再要求取回相关轮次。若只读到了最近几轮，明确说明想查的是哪一天、哪句话。

| 集 | 桌面工具 | 结果怎样使用 |
| --- | --- | --- |
| 02 | `list_threads` | 比较标题、时间和项目，保留候选编号。标题相似时先列出两条。 |
| 01 | `read_thread` | 指定会话并要求包含消息。按提问、建议、确认三列摘记，避免把助手意见当成决定。 |
| 10 | `list_archived_threads` | 活跃列表中缺了旧讨论时查看归档项目，先记下身份再恢复。 |
| 21 | `navigate_to_codex_page` | 打开已确定的会话。检查页面标题与最后一轮，防止跳到重名页面。 |
| 13 | `read_thread_terminal` | 构建停住时取最近一段终端记录，把首个错误和最终退出状态分开看。 |

**诊断题**　上次助手说「我会测试」，现在能写「测试通过」吗？还缺一段实际执行记录。先查会话中有没有结果附件，再对照本次运行的终端末尾。日志里出现了测试命令也只代表曾经启动，仍要核对通过数和失败数。

**视频回看**　[第 2 集](https://www.douyin.com/video/7714968632488512783) · [第 1 集](https://www.douyin.com/video/7714932392019889450) · [第 10 集](https://www.douyin.com/video/7715284839162858803) · [第 21 集](https://www.douyin.com/video/7716410720056888585) · [第 13 集](https://www.douyin.com/video/7715760108491246882)

### 记录会话的生命周期

一条临时讨论变成正式验收任务时，给它明确标题，移到正确项目。原讨论里要保留设计依据时再分叉。不同操作留下的痕迹各不相同。

| 集 | 桌面工具 | 操作后应看到什么 |
| --- | --- | --- |
| 22 | `create_thread` | 为上线检查另开会话，返回新的编号。第一句写清范围、输出和停止条件。 |
| 16 | `set_thread_title` | 标题改为「首页验收 · 手机端」，原编号和消息保持不变。 |
| 17 | `fork_thread` | 从指定历史位置分出新讨论。把新旧编号并列记下，分别追问两种布局。 |
| 19 | `set_thread_read_state` | 标为未读后出现提醒。想让别人接手，还要另写待办和责任人。 |
| 20 | `set_thread_archived` | 收起或恢复这一条会话。用归档清单核对去向。 |
| 18 | `delete_thread` | 只针对明确选定、确定可以丢弃的演练记录。保留历史时优先归档。 |
| 24 | `share_thread` | 为适合共享的内容生成链接。先审查可见范围、参与者和附件，确认是否需要更新快照。 |

**小练习**　把「首页」改名为「首页·图下布局」，分出「首页·图内布局」，再标记后者未读。应有两个不同编号，原讨论仍然可以打开。若两边都指向一份文件，第二章的路径检查必须先做。

**视频回看**　[第 22 集](https://www.douyin.com/video/7716411272815807795) · [第 16 集](https://www.douyin.com/video/7716159623689997609) · [第 17 集](https://www.douyin.com/video/7716159679251959055) · [第 19 集](https://www.douyin.com/video/7716159930977242403) · [第 20 集](https://www.douyin.com/video/7716160053912390955) · [第 18 集](https://www.douyin.com/video/7716159814589566249) · [第 24 集](https://www.douyin.com/video/7716411484376435987)

## 第二章　工作区到底在哪里

### 区分登记、文件和关联

项目列表记录你经常打开的目录，工作树提供一套具体的工作文件，会话附件描述当前讨论关联了什么。一个目录可以已经存在，却没有出现在当前会话。反过来，列表里有旧路径，也无法保证那里的文件仍然完整。

| 集 | 桌面工具 | 核对动作 |
| --- | --- | --- |
| 14 | `list_projects` | 对比两个都叫「首页」的项目时，以完整路径和项目编号判别。 |
| 25 | `move_thread_to_project` | 把错放的讨论移到指定项目。随后查新归属，别据此推断磁盘文件也移动了。 |
| 29 | `create_worktree` | 从正确仓库和起点申请独立工作目录。记录创建任务返回的标识。 |
| 09 | `get_worktree_creation_status` | 查询创建卡在哪一步。失败时保留报错，确认目录是否已部分生成。 |
| 33 | `attach_worktree` | 已有合适目录时，把它接到当前会话，再核对真实路径。 |
| 11 | `list_attachments` | 读取已经登记的关联内容，排除仍指向旧版的情况。 |
| 34 | `create_attachment` | 将已有工作区登记为附件。登记前确认类型、路径和重复项。 |
| 35 | `remove_attachment` | 移除指定关联，重新列出确认消失。清理磁盘空间需另查文件状态。 |

**失败后的顺序**　先看创建结果，再确认目录存在，最后查看会话关联。如果失败发生在登记阶段，先验证目录中的分支和文件，再尝试关联。若创建根本没到写文件阶段，就没有现成工作树可挂接。

**视频回看**　[第 14 集](https://www.douyin.com/video/7715760202133310735) · [第 25 集](https://www.douyin.com/video/7716411562394651923) · [第 29 集](https://www.douyin.com/video/7716776422471191823) · [第 9 集](https://www.douyin.com/video/7715284788533480754) · [第 33 集](https://www.douyin.com/video/7717131508510772516) · [第 11 集](https://www.douyin.com/video/7715759781071408384) · [第 34 集](https://www.douyin.com/video/7717133795945631014) · [第 35 集](https://www.douyin.com/video/7717134349358877967)

### 收好一次未完成的试验

| 集 | 桌面工具 | 留下什么证据 |
| --- | --- | --- |
| 31 | `archive_worktree` | 演示用可恢复快照保存试验。先检查未提交文件和重要的未跟踪素材，保留必要备份。 |
| 32 | `restore_worktree` | 按快照恢复，重新确认位置与关键改动。用文件内容和差异检验恢复效果。 |
| 30 | `open_in_codex` | 打开指定文件，例如工作树里的排版说明。确认编辑器路径与刚恢复的位置一致。 |
| 08 | `load_workspace_dependencies` | 要做表格时先查配套运行时及库路径，再用最小样例验证能否读取和写出。 |

假设两周后要找回一份未提交的动效试验，恢复后第一步先读说明和差异。若只看见标题却找不到动画文件，查的是会话历史，或者恢复到了另一个工作目录。把原文件名、快照标识和预览位置记在同一处，会省去第二次搜索。

**视频回看**　[第 31 集](https://www.douyin.com/video/7717131038996139304) · [第 32 集](https://www.douyin.com/video/7717131118125813032) · [第 30 集](https://www.douyin.com/video/7716776517279305010) · [第 8 集](https://www.douyin.com/video/7715284750323223844)

## 第三章　正在运行，还是正在等你

### 把交接和验收分开

请助手「把首页移动端验收交给独立工作区，保留原会话。回报交接编号、目标会话和实际目录」。有了这三项，接下来每次查询都知道该带哪个编号。

| 集 | 工具 | 适合回答的问题 |
| --- | --- | --- |
| 15 | `handoff_thread` | 要把哪一条会话交到哪个目的地？先记录原编号和目标。 |
| 04 | `get_handoff_status` | 这次交接成功了吗？若失败，先读交接错误，再考虑重试。 |
| 05 | `wait_threads` | 哪条会话已经结束？一次取回多个状态，等待间隔按实际需要决定。 |
| 27 | `send_message_to_thread` | 给正确的验收会话追加 320 像素要求。随后查它是否真正执行。 |
| 23 | `update_running_summary` | 把当前活动概括为「正在测手机宽度」。进度文字只用于导航，结论另附证据。 |
| 03 | `list_cloud_environments` | 云端有哪些可供选择的环境？核对仓库、环境标识和所需依赖。 |

例如，交接任务显示完成，验收会话仍在运行，终端最后一行停在「等待输入输出路径」。此刻应该回答路径问题。若重复发起交接，反而可能产生两份修改。拿到结束状态后，再找最后一次运行对应的报告。

**视频回看**　[第 15 集](https://www.douyin.com/video/7715760398565117203) · [第 4 集](https://www.douyin.com/video/7714969980831419657) · [第 5 集](https://www.douyin.com/video/7714970181277158699) · [第 27 集](https://www.douyin.com/video/7716776245798653227) · [第 23 集](https://www.douyin.com/video/7716411385374051619) · [第 3 集](https://www.douyin.com/video/7714969512961002793)

### 桌面版的四件小事

| 集 | 工具 | 容易误读的地方 |
| --- | --- | --- |
| 06 | `check_app_update` | 查询桌面客户端的更新状态。命令行版本另查。 |
| 12 | `get_usage_limits` | 剩余额度需要和统计窗口、恢复时间一起读，记录时注明时区。 |
| 07 | `capture_screen_context` | 在支持的语音情境里检查当前屏幕。先让目标提示可见，移开无关私人窗口。 |
| 26 | `end_realtime_voice_call` | 结束当前语音通话。已经另行提交的后台任务仍要各自检查。 |

**换班口述模板**　「只核对桌面端有无更新、当前额度何时恢复、明早汇总是否启用。读完三项就结束通话，保持设置不变。」时间敏感的结论在交班时重新确认。

**视频回看**　[第 6 集](https://www.douyin.com/video/7715283736400547106) · [第 12 集](https://www.douyin.com/video/7715760003281341738) · [第 7 集](https://www.douyin.com/video/7715284267873455369) · [第 26 集](https://www.douyin.com/video/7716776144938290466)

## 第四章　给侧栏排班，给晨报定时

### 先判断是哪一层乱了

侧栏里常见三种顺序。组与组之间决定先看到哪一类工作，项目顺序决定先进入哪个目录，组内会话顺序决定点开哪条讨论。假设希望「本周上线」在「以后再看」前面，组内先看回归测试，再看文案，先调分组再调会话。

| 集 | 工具 | 一次只变一个条件 |
| --- | --- | --- |
| 36 | `update_sidebar_preferences` | 查看并调整整体排序与分组偏好，防止最近活动不断覆盖手动顺序。 |
| 38 | `create_sidebar_section` | 新建「本周上线」，留下分组编号。 |
| 39 | `move_project_to_sidebar_section` | 把整个网站项目移入分组，核对其他项目仍在原位。 |
| 28 | `move_thread_to_sidebar_section` | 只移动单条验收会话，或按客户端支持的方式置顶。 |
| 40 | `rename_sidebar_section` | 临时组长期沿用时改名，保持现有成员。 |
| 41 | `reorder_sidebar_sections` | 指定分组之间的先后，检查遗漏的组。 |
| 42 | `reorder_section` | 同组内把回归测试排到文案前面，检查两条会话的身份。 |
| 43 | `reorder_sidebar_projects` | 调整项目顺序，例如网站先于移动客户端。 |
| 37 | `delete_sidebar_section` | 撤掉临时分组前，记下成员后续入口，查看客户端的影响提示。 |

这些名称按视频画面记录。当前客户端如果只提供手动排序，在侧栏做同一件事即可。操作之后收起分组、重新展开，试着不靠搜索找到第一项检查。

**视频回看**　[第 36 集](https://www.douyin.com/video/7717591518143401250) · [第 38 集](https://www.douyin.com/video/7717591914568092966) · [第 39 集](https://www.douyin.com/video/7717592119673752886) · [第 28 集](https://www.douyin.com/video/7716776327243795727) · [第 40 集](https://www.douyin.com/video/7717592313748327695) · [第 41 集](https://www.douyin.com/video/7717956139664575787) · [第 42 集](https://www.douyin.com/video/7717956392040008998) · [第 43 集](https://www.douyin.com/video/7717956612102688042) · [第 37 集](https://www.douyin.com/video/7717591741116779826)

### 从计划到可读的交付物

第 44 集的 `automation_update` 既涉及查看计划，也涉及登记或变更。用户问「几点跑」时，先找到已有任务，读启用状态、时间、时区和执行位置。用户要改到九点半时，按同一个任务编号更新，再核对只保留一份计划。第二天还要看实际输出。

第 45 集的 `create_latex_project` 建立排版项目。先打开主文件，写一行容易手算的公式。第 46 集的 `compile_latex_document` 把它编译为可查看的文档。失败时读第一个错误及所在行，成功时检查 PDF 的时间和内容，防止旧预览仍停在屏幕上。

**练习**　晨报里总计 60 位，剩 12 位。请写出两个交叉检查。可以用已占 48 加余位 12 等于总位 60，再用 48 除以 60 得到 80%。只有两项都正确，才把结果写进正文。

**视频回看**　[第 44 集](https://www.douyin.com/video/7717956821394263346) · [第 45 集](https://www.douyin.com/video/7717957022175464755) · [第 46 集](https://www.douyin.com/video/7718341997295193378)

## 第五章　把桌面动作翻译成终端任务

### 需要追问时开对话，只求一份结果时执行一次

先在练习目录运行 `pwd`。第 47 集用 `codex` 进入交互界面，你可以要求列出首页入口，再追问路由依据。第 48 集的 `codex exec` 把一次任务完整说清，便于保存标准输出。想把写入限制落实到执行环境，先查本机帮助中的沙箱选项。

```sh
codex exec --sandbox read-only "概括当前目录的首页结构，给出入口文件和判断依据。"
```

阅读答案时抽查一个文件路径。目录中若同时有源码和打包结果，要求解释哪个才是平时应编辑的文件。接下来决定要续聊、分叉，还是把问题排到一条正在运行的会话之后。

| 集 | 终端写法 | 选择理由 |
| --- | --- | --- |
| 49 | `codex resume` | 选择已有交互会话，沿用原来的问题继续。 |
| 51 | `codex fork` | 保留此前上下文，另开讨论。原始分支和新分支各记一个编号。 |
| 55 | `codex agents` | 并行跟进多项工作时浏览和切换会话。 |
| 50 | `codex queue --thread "编号" --message "补测小屏"` | 指定收件会话和补充内容。加 `--resume` 会尝试恢复运行，恢复失败时仍可能已入队。 |
| 52 | `codex archive "编号"` | 先收起暂时不用的记录，保留后续恢复路径。 |
| 53 | `codex unarchive "编号"` | 恢复已经归档的会话，再从列表核验。 |
| 54 | `codex delete --help` | 查清永久删除的参数和作用范围。只想整理列表就选归档。 |

**排错题**　排队命令返回成功，也出现了恢复警告。此时先查看目标队列和会话状态，确认是否已有一条待处理消息，再决定要不要恢复会话。直接重发可能让同一个检查跑两次。

**视频回看**　[第 47 集](https://www.douyin.com/video/7718342159086259490) · [第 48 集](https://www.douyin.com/video/7718342393543658787) · [第 49 集](https://www.douyin.com/video/7718342602751331627) · [第 51 集](https://www.douyin.com/video/7718797292941217051) · [第 55 集](https://www.douyin.com/video/7718798004903267635) · [第 50 集](https://www.douyin.com/video/7718342793650851113) · [第 52 集](https://www.douyin.com/video/7718797526077361435) · [第 53 集](https://www.douyin.com/video/7718797660039286016) · [第 54 集](https://www.douyin.com/video/7718797886498098482)

### 提交前只检查本轮的差异

第 57 集的 `codex review --uncommitted` 针对尚未提交的改动。运行前后都查一次 `git status --short`。报告若指出 `home.css` 在窄屏上可能越界，请把描述转成一条能失败的测试，例如「在 320 像素视口，按钮右边界不得超过容器右边界」。

审查意见应至少能指向一个位置、一种输入和一个可观察后果。若只能看到「布局可能有问题」，补充当前提交、最小样例和实际测量值。已经提交的变更要另查 `codex review --help` 选择范围。

**视频回看**　[第 57 集](https://www.douyin.com/video/7719173761647398154)

## 第六章　同事能用，我这台为什么不行

### 先做一次只读对照

```sh
codex --version
codex doctor
codex features list
```

第 58 集从安装、配置和账号环境里找异常。第 59 集进一步把目标功能的准确名称、阶段、有效状态写在一行。若你和同事的版本都不同，暂时不能把差异归因于开关。若本机列表根本没有该条目，先核对版本与渠道。

第 60、61 集演示 `codex features enable "功能名"` 与 `codex features disable "功能名"`。两者都会改配置。先记下原来的有效值和配置来源，得到改动授权后再试。试验结束恢复原设置。一个原本沿用默认值的项目，如果手动写入了显式关闭，将来默认值变化时行为可能不同，恢复时也要考虑这一点。

**建议的实验记录**　目标名称 ____，功能阶段 ____，原始来源 ____，原值 ____，试用期间输出 ____，恢复后检查 ____。只试一个开关，才有机会解释差异。

**视频回看**　[第 58 集](https://www.douyin.com/video/7719173946880314662) · [第 59 集](https://www.douyin.com/video/7719174082821967104) · [第 60 集](https://www.douyin.com/video/7719174303811456299) · [第 61 集](https://www.douyin.com/video/7719525929764146441)

### 比较输入，别只比较答案

| 集 | 命令 | 读结果时的边界 |
| --- | --- | --- |
| 62 | `codex debug models` | 读取模型目录。目录里有一个名字，还需要确认当前账号可选且本轮确实使用。 |
| 63 | `codex debug app-server --help` | 先查当前安装版有哪些应用服务调试动作，避免照抄另一个版本的参数。 |
| 64 | `codex debug prompt-input "只概括按钮变化"` | 查看示例请求在本机形成的输入列表。用无敏感内容的练习目录，别分享整份上下文。 |
| 65 | `codex sandbox -- ls` | 在本机支持的规则下运行目录列举。检查实际工作路径，不能凭一次成功推断其他操作都有权限。 |
| 66 | `codex sandbox uninstall --help` | 这项指向旧 Windows 沙箱的机器级账户与网络规则。普通 macOS 环境排查跳过清理。 |
| 67 | `codex app .` | 核实当前目录后交给桌面端打开，检查窗口中的实际项目路径。 |

做一次小实验。先问「首页改了什么」，再问「只列预订按钮的变化」。把两个提示词中限定范围的词圈出来。前者多提到菜单，很可能是任务范围的差别。只有范围、代码版本和上下文都一致时，比较模型选择才有意义。

**视频回看**　[第 62 集](https://www.douyin.com/video/7719527365390519590) · [第 63 集](https://www.douyin.com/video/7719527812348005642) · [第 64 集](https://www.douyin.com/video/7719528070700436746) · [第 65 集](https://www.douyin.com/video/7719528279186623782) · [第 66 集](https://www.douyin.com/video/7719837626630507814) · [第 67 集](https://www.douyin.com/video/7719838181943872809)

## 第七章　区分客户端、服务和远程连接

写业务页面的读者可以直接去第九章。只有需要维护本机应用服务或开发自己的客户端时，才需要这一章。服务相关命令在本机帮助中列为实验性功能。以下条目按作用整理，不要从上到下依次运行。

### 本机服务的七个动作

以下短语都接在 `codex app-server daemon` 后。先读 `codex app-server daemon --help`，核对目标主机和工作是否已经收尾。

| 集 | 子命令 | 应用条件与复核 |
| --- | --- | --- |
| 71 | `version` | 读取本地 CLI 与运行中服务的版本。先分别记下来，避免只升级了客户端。 |
| 68 | `start` | 托管进程未运行且确有需要时启动。检查原客户端能否恢复正常工作。 |
| 69 | `stop` | 维护时停止目标进程。先确认没有同事正在依赖它。 |
| 70 | `restart` | 需要重新加载进程时使用。记下重启前后的版本和原故障表现。 |
| 72 | `bootstrap` | 为需要长期托管的目标主机安装持久化管理。先评估已有服务管理方式，避免重复。 |
| 73 | `update` | 更新守护进程包，可能中断运行工作。选择维护时间，完成后再查实际运行版本。 |
| 74、75 | `enable-remote-control` / `disable-remote-control` | 调整托管服务的远程控制设置。核对当前实例和以后启动时的配置是否都符合预期。 |

**常见误判**　看到 CLI 版本变了便认为服务也升级了。可以用 `codex app-server daemon version` 再读一次运行信息。若目标机器上没有使用托管服务，先确定客户端到底连向哪里。

**视频回看**　[第 71 集](https://www.douyin.com/video/7720286481994108196) · [第 68 集](https://www.douyin.com/video/7719838275728444672) · [第 69 集](https://www.douyin.com/video/7719838368691064090) · [第 70 集](https://www.douyin.com/video/7719838454443478281) · [第 72 集](https://www.douyin.com/video/7720286570753838355) · [第 73 集](https://www.douyin.com/video/7720286662571330859) · [第 74 集](https://www.douyin.com/video/7720286750437952802) · [第 75 集](https://www.douyin.com/video/7720286785582042406)

### 协议开发只做必要的三件事

第 76 集的 `codex app-server proxy` 在标准输入输出和运行中的应用服务之间传递协议数据。要写客户端时，先约定消息格式。最好把日志和协议输出分开，避免调试文字被当成协议内容。

第 77、78 集分别帮助 TypeScript 编译器和运行时校验器理解消息。先看帮助，再在练习目录中指定全新的输出路径。

```sh
codex app-server generate-ts --out ./protocol-ts
codex app-server generate-json-schema --out ./schema
```

第一份产物用于开发时的类型检查，第二份适合在运行时按模式检查输入。记录生成时所用的 CLI 版本。取一个已知可以通过的无敏感数据样例，再删去一个必填字段，确认校验器能指出相应位置。协议升级时重复这个小实验。

**视频回看**　[第 76 集](https://www.douyin.com/video/7720683938997439782) · [第 77 集](https://www.douyin.com/video/7720684094798974246) · [第 78 集](https://www.douyin.com/video/7720684166378966281)

### 临时连接与长期设置分别核对

| 集 | 命令入口 | 在操作前弄清楚 |
| --- | --- | --- |
| 79 | `codex remote-control start` | 启动支持远程控制的服务。确认是本人获准管理的目标设备，明确协作何时结束。 |
| 81 | `codex remote-control pair` | 按需生成短时手动配对码。只在本人可信设备之间使用，不把配对信息放进工单。 |
| 80 | `codex remote-control stop` | 停止这轮服务后核对连接已结束。若先前还改了持久配置，单独检查该设置。 |
| 82 | `codex exec-server --help` | 查看独立执行服务的监听参数和当前提供的子命令。普通项目阅读无需启动它。 |
| 83 | `codex exec-server forward --help` | 识别远端地址、环境编号、已有服务连接地址所对应的三个对象。仅在明确配置的授权环境中登记。 |

设备维护单至少写清目标设备、工作目的、开始时间、预计结束时间和原有设置。配对码不属于维护记录。收工时分别确认本次运行和持久配置的状态。

**视频回看**　[第 79 集](https://www.douyin.com/video/7720684251099811099) · [第 81 集](https://www.douyin.com/video/7721381583973846323) · [第 80 集](https://www.douyin.com/video/7720684324667870527) · [第 82 集](https://www.douyin.com/video/7721381674176548096) · [第 83 集](https://www.douyin.com/video/7721381758612032810)

## 第八章　升级前后，怎样保住旧会话

### 把身份、版本和补全分开测

第 84 集用 `codex login status` 判断命令行当前认证状态。若电脑属于多人共用，先弄清哪一位使用者的会话正在运行。第 85 集的 `codex logout` 退出当前命令行账号。随后重新查状态，其他客户端分别核对。

第 86 集使用 `codex update`。先读 `codex update --help` 并确认安装来源，记下升级前版本，完成后新开终端查 `codex --version`。如果版本号仍旧，先用 `type -a codex` 检查是否有多个安装入口。

第 87 集的 `codex completion zsh` 输出补全脚本。先确认自己的 shell。若只想试用，可先阅读输出，在经本人确认的 zsh 环境中加载可信安装生成的脚本，输入 `codex rev` 并按 Tab 检查。补全有效、账号可用、软件已更新是三个独立结论。

**视频回看**　[第 84 集](https://www.douyin.com/video/7721381851218087194) · [第 85 集](https://www.douyin.com/video/7721381932642143524) · [第 86 集](https://www.douyin.com/video/7722163143069256986) · [第 87 集](https://www.douyin.com/video/7722163201265126696)

### 两种“迁移”指向不同对象

第 88 集的 `codex migrate-rollouts` 默认检查旧会话迁移候选。先记候选数，挑一条有明确标题和末轮内容的记录做样本。若候选为零，先查当前使用者、安装位置和历史来源。不能单凭零条断言旧会话丢了。

第 89 集为同一命令加 `--apply` 才实际迁移。要执行前，关闭会继续写入的工作，确认有可恢复的备份与合理的维护时间。完成后看历史列表，打开样本，核对消息先后和最后一轮。如果样本不对，保留报告并调查，避免反复执行。

第 90 集的 `codex migrate-nfs-db` 指向共享文件系统环境中的 SQLite 数据库日志模式。帮助中的 `DELETE` 是一种日志模式的名称。这里处理的是数据库配置和文件，和会话分页迁移解决的问题不同。没有对应存储条件和明确迁移需求时，只查看帮助。

**视频回看**　[第 88 集](https://www.douyin.com/video/7722163304986103081) · [第 89 集](https://www.douyin.com/video/7722163366038392099) · [第 90 集](https://www.douyin.com/video/7722163444807470371)

## 第九章　把云端补丁带回正确的仓库

**版本提示**　以下保留视频中的历史写法以便对照。编写时本机 Codex CLI 0.180.0 对 `codex cloud --help` 和 `codex apply --help` 均返回无法识别子命令。遇到相同情况，先用可用的云端任务页面或团队正常的代码评审流程完成相应步骤。下面的命令栏用于识别画面。

| 集 | 片中写法 | 操作所需的信息 | 完成后应掌握 |
| --- | --- | --- | --- |
| 93 | `codex cloud exec --env 环境编号 "检查首页"` | 仓库和可用环境 | 新任务的编号 |
| 91 | `codex cloud list` | 任务描述与创建时间 | 已有工作中哪条才是目标 |
| 92 | `codex cloud status 任务编号` | 上一步选定的编号 | 是等待、运行、失败还是完成 |
| 94 | `codex cloud diff 任务编号` | 生成改动的那次任务 | 文件范围、变动方向、意外删除 |
| 95 | `codex cloud apply 任务编号` | 已核验的任务与目标工作目录 | 本地实际出现的变化 |
| 56 | `codex apply 任务编号` | 另一集演示的应用入口 | 也要核对落地结果，无需重复应用 |

### 用一张验收表挡住错误补丁

假设一项工作只要求把按钮移到右侧，并保持原来的颜色。看到差异里出现菜单文字、计费逻辑或大面积文件删除，就先暂停。若任务只做检查且没有生成任何修改，也就没有补丁要带回。

接收前，记下目标仓库根目录、分支、起点提交和原有改动。接收后比较同样四项，确认新出现的差异能追溯到本次任务。即使云端状态显示完成，本机还需要启动页面、复测窄屏和核对点击去向。

| 验收项 | 通过条件 | 不通过时的下一步 |
| --- | --- | --- |
| 文件范围 | 只涉及目标布局和相应测试 | 逐个说明多出的文件，先别提交 |
| 视觉表现 | 两档宽度均可见，颜色保持原样 | 记录视口宽度、边界与截图 |
| 用户动作 | 点击进入预期页面 | 对照原路由和事件处理逻辑 |
| 回退能力 | 能区分原改动和这次引入的改动 | 回到独立副本核验，保留原工作 |

**视频回看**　[第 93 集](https://www.douyin.com/video/7722497376270732607) · [第 91 集](https://www.douyin.com/video/7722497215524031771) · [第 92 集](https://www.douyin.com/video/7722497313268043044) · [第 94 集](https://www.douyin.com/video/7722497418431958272) · [第 95 集](https://www.douyin.com/video/7722497544172997951) · [第 56 集](https://www.douyin.com/video/7719173597666741531)

## 结课练习　用六句话还原一次工作

请找一份自己可以公开演示的小改动，依次回答下面六句。每一句都要能指出一个可以复查的对象。

1. 谁在什么时候提出了哪个要求？给出会话和相关消息。
2. 改动落在哪里？给出项目路径和实际工作树。
3. 哪一轮任务做了修改？给出任务编号和执行状态。
4. 有没有夹进别的工作？给出文件清单和差异。
5. 谁验证了预期行为？给出测试记录或截图。
6. 下次从哪里接手？给出保留的会话、待办和复核条件。

六个答案连起来，就是一份交给同事也能继续使用的工作记录。更多命令可对照 [Codex 命令参考](https://developers.openai.com/codex/cli/reference/) 和本机帮助。


## 分集索引

- 第 01 集　[读取会话 · read_thread](https://www.douyin.com/video/7714932392019889450) · 01:47
- 第 02 集　[列出会话 · list_threads](https://www.douyin.com/video/7714968632488512783) · 01:40
- 第 03 集　[云端环境 · list_cloud_environments](https://www.douyin.com/video/7714969512961002793) · 00:44
- 第 04 集　[交接进度 · get_handoff_status](https://www.douyin.com/video/7714969980831419657) · 00:42
- 第 05 集　[会话快照 · wait_threads](https://www.douyin.com/video/7714970181277158699) · 00:44
- 第 06 集　[客户端更新 · check_app_update](https://www.douyin.com/video/7715283736400547106) · 00:42
- 第 07 集　[屏幕上下文 · capture_screen_context](https://www.douyin.com/video/7715284267873455369) · 00:45
- 第 08 集　[工作区依赖路径 · load_workspace_dependencies](https://www.douyin.com/video/7715284750323223844) · 00:46
- 第 09 集　[工作区创建进度 · get_worktree_creation_status](https://www.douyin.com/video/7715284788533480754) · 00:43
- 第 10 集　[已归档会话 · list_archived_threads](https://www.douyin.com/video/7715284839162858803) · 00:42
- 第 11 集　[当前附件 · list_attachments](https://www.douyin.com/video/7715759781071408384) · 00:43
- 第 12 集　[用量额度 · get_usage_limits](https://www.douyin.com/video/7715760003281341738) · 00:43
- 第 13 集　[读取会话终端 · read_thread_terminal](https://www.douyin.com/video/7715760108491246882) · 00:44
- 第 14 集　[项目列表 · list_projects](https://www.douyin.com/video/7715760202133310735) · 00:43
- 第 15 集　[交接会话 · handoff_thread](https://www.douyin.com/video/7715760398565117203) · 00:44
- 第 16 集　[修改标题 · set_thread_title](https://www.douyin.com/video/7716159623689997609) · 00:41
- 第 17 集　[分叉会话 · fork_thread](https://www.douyin.com/video/7716159679251959055) · 00:43
- 第 18 集　[删除会话 · delete_thread](https://www.douyin.com/video/7716159814589566249) · 00:40
- 第 19 集　[已读或未读 · set_thread_read_state](https://www.douyin.com/video/7716159930977242403) · 00:41
- 第 20 集　[归档或恢复 · set_thread_archived](https://www.douyin.com/video/7716160053912390955) · 00:45
- 第 21 集　[打开会话页面 · navigate_to_codex_page](https://www.douyin.com/video/7716410720056888585) · 00:40
- 第 22 集　[新建会话 · create_thread](https://www.douyin.com/video/7716411272815807795) · 00:43
- 第 23 集　[更新进行中摘要 · update_running_summary](https://www.douyin.com/video/7716411385374051619) · 00:43
- 第 24 集　[生成分享链接 · share_thread](https://www.douyin.com/video/7716411484376435987) · 00:39
- 第 25 集　[移动到项目 · move_thread_to_project](https://www.douyin.com/video/7716411562394651923) · 00:44
- 第 26 集　[结束语音 · end_realtime_voice_call](https://www.douyin.com/video/7716776144938290466) · 00:39
- 第 27 集　[给会话发消息 · send_message_to_thread](https://www.douyin.com/video/7716776245798653227) · 00:45
- 第 28 集　[置顶或移动分组 · move_thread_to_sidebar_section](https://www.douyin.com/video/7716776327243795727) · 00:40
- 第 29 集　[创建工作区 · create_worktree](https://www.douyin.com/video/7716776422471191823) · 00:44
- 第 30 集　[在桌面打开文件 · open_in_codex](https://www.douyin.com/video/7716776517279305010) · 00:40
- 第 31 集　[归档工作区 · archive_worktree](https://www.douyin.com/video/7717131038996139304) · 00:41
- 第 32 集　[恢复工作区 · restore_worktree](https://www.douyin.com/video/7717131118125813032) · 00:40
- 第 33 集　[挂接工作区 · attach_worktree](https://www.douyin.com/video/7717131508510772516) · 00:42
- 第 34 集　[添加附件 · create_attachment](https://www.douyin.com/video/7717133795945631014) · 00:40
- 第 35 集　[移除附件 · remove_attachment](https://www.douyin.com/video/7717134349358877967) · 00:39
- 第 36 集　[侧栏排序和分组 · update_sidebar_preferences](https://www.douyin.com/video/7717591518143401250) · 00:47
- 第 37 集　[删除侧栏分组 · delete_sidebar_section](https://www.douyin.com/video/7717591741116779826) · 00:40
- 第 38 集　[新建侧栏分组 · create_sidebar_section](https://www.douyin.com/video/7717591914568092966) · 00:42
- 第 39 集　[移动项目分组 · move_project_to_sidebar_section](https://www.douyin.com/video/7717592119673752886) · 00:44
- 第 40 集　[重命名侧栏分组 · rename_sidebar_section](https://www.douyin.com/video/7717592313748327695) · 00:38
- 第 41 集　[重排侧栏分组 · reorder_sidebar_sections](https://www.douyin.com/video/7717956139664575787) · 00:42
- 第 42 集　[重排分组内会话 · reorder_section](https://www.douyin.com/video/7717956392040008998) · 00:43
- 第 43 集　[重排项目 · reorder_sidebar_projects](https://www.douyin.com/video/7717956612102688042) · 00:46
- 第 44 集　[查看或登记自动化](https://www.douyin.com/video/7717956821394263346) · 00:44
- 第 45 集　[新建 LaTeX 项目](https://www.douyin.com/video/7717957022175464755) · 00:46
- 第 46 集　[编译 LaTeX](https://www.douyin.com/video/7718341997295193378) · 00:45
- 第 47 集　[交互界面](https://www.douyin.com/video/7718342159086259490) · 00:45
- 第 48 集　[非交互执行](https://www.douyin.com/video/7718342393543658787) · 00:43
- 第 49 集　[继续会话](https://www.douyin.com/video/7718342602751331627) · 00:42
- 第 50 集　[给会话排队](https://www.douyin.com/video/7718342793650851113) · 00:44
- 第 51 集　[分叉会话](https://www.douyin.com/video/7718797292941217051) · 00:48
- 第 52 集　[归档会话](https://www.douyin.com/video/7718797526077361435) · 00:38
- 第 53 集　[恢复归档](https://www.douyin.com/video/7718797660039286016) · 00:43
- 第 54 集　[删除会话](https://www.douyin.com/video/7718797886498098482) · 00:45
- 第 55 集　[会话中心](https://www.douyin.com/video/7718798004903267635) · 00:42
- 第 56 集　[应用最近的 diff](https://www.douyin.com/video/7719173597666741531) · 00:47
- 第 57 集　[代码审查](https://www.douyin.com/video/7719173761647398154) · 00:47
- 第 58 集　[诊断安装](https://www.douyin.com/video/7719173946880314662) · 00:43
- 第 59 集　[功能开关列表](https://www.douyin.com/video/7719174082821967104) · 00:45
- 第 60 集　[打开功能开关](https://www.douyin.com/video/7719174303811456299) · 00:45
- 第 61 集　[关闭功能开关](https://www.douyin.com/video/7719525929764146441) · 00:40
- 第 62 集　[模型目录原文](https://www.douyin.com/video/7719527365390519590) · 00:43
- 第 63 集　[调试应用服务](https://www.douyin.com/video/7719527812348005642) · 00:41
- 第 64 集　[提示词输入](https://www.douyin.com/video/7719528070700436746) · 00:49
- 第 65 集　[沙箱中运行](https://www.douyin.com/video/7719528279186623782) · 00:40
- 第 66 集　[卸载旧沙箱](https://www.douyin.com/video/7719837626630507814) · 00:48
- 第 67 集　[打开桌面](https://www.douyin.com/video/7719838181943872809) · 00:45
- 第 68 集　[启动应用服务](https://www.douyin.com/video/7719838275728444672) · 00:38
- 第 69 集　[停止应用服务](https://www.douyin.com/video/7719838368691064090) · 00:41
- 第 70 集　[重启应用服务](https://www.douyin.com/video/7719838454443478281) · 00:44
- 第 71 集　[应用服务版本](https://www.douyin.com/video/7720286481994108196) · 00:41
- 第 72 集　[安装服务管理](https://www.douyin.com/video/7720286570753838355) · 00:44
- 第 73 集　[更新应用服务](https://www.douyin.com/video/7720286662571330859) · 00:47
- 第 74 集　[启用远程控制](https://www.douyin.com/video/7720286750437952802) · 00:43
- 第 75 集　[关闭远程控制](https://www.douyin.com/video/7720286785582042406) · 00:40
- 第 76 集　[代理应用服务](https://www.douyin.com/video/7720683938997439782) · 00:45
- 第 77 集　[生成 TypeScript 绑定](https://www.douyin.com/video/7720684094798974246) · 00:43
- 第 78 集　[生成 JSON Schema](https://www.douyin.com/video/7720684166378966281) · 00:42
- 第 79 集　[启动远程控制](https://www.douyin.com/video/7720684251099811099) · 00:42
- 第 80 集　[停止远程控制](https://www.douyin.com/video/7720684324667870527) · 00:40
- 第 81 集　[远程配对码](https://www.douyin.com/video/7721381583973846323) · 00:43
- 第 82 集　[独立执行服务](https://www.douyin.com/video/7721381674176548096) · 00:44
- 第 83 集　[转发执行服务](https://www.douyin.com/video/7721381758612032810) · 00:44
- 第 84 集　[登录状态](https://www.douyin.com/video/7721381851218087194) · 00:40
- 第 85 集　[退出登录](https://www.douyin.com/video/7721381932642143524) · 00:47
- 第 86 集　[更新命令行](https://www.douyin.com/video/7722163143069256986) · 00:42
- 第 87 集　[补全脚本](https://www.douyin.com/video/7722163201265126696) · 00:41
- 第 88 集　[检查旧会话](https://www.douyin.com/video/7722163304986103081) · 00:41
- 第 89 集　[迁移旧会话](https://www.douyin.com/video/7722163366038392099) · 00:43
- 第 90 集　[迁移本地数据库](https://www.douyin.com/video/7722163444807470371) · 00:48
- 第 91 集　[云端任务列表](https://www.douyin.com/video/7722497215524031771) · 00:42
- 第 92 集　[云端任务状态](https://www.douyin.com/video/7722497313268043044) · 00:41
- 第 93 集　[提交云端任务](https://www.douyin.com/video/7722497376270732607) · 00:42
- 第 94 集　[云端任务 diff](https://www.douyin.com/video/7722497418431958272) · 00:40
- 第 95 集　[应用云端 diff](https://www.douyin.com/video/7722497544172997951) · 00:42
