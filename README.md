# 交我爬 ai爬虫工具

**Windows x64 本地网页订阅、AI 总结与资料问答工具**。适合持续跟踪自己选定的公告、新闻或研究栏目。无需安装 Bun、Python 或配置开发环境。浏览器搜索需要本机已安装 Edge 或 Chrome；AI 总结需自行申请兼容 API 的密钥，模型调用费用不包含在软件内。

## 下载与安装 | Download

- **从 GitHub 下载**：进入本项目仓库 → **Releases** → **v2.0.7** → 展开 **Assets** → 下载 `JiaWoPa-Promo-2.0.7-Windows-x64.zip`。不要选择 GitHub 自动生成的 `Source code (zip)` 作为安装包。
- **从别人分享的推广包安装**：直接解压本 ZIP，双击 `Windows-x64/JiaWoPa-Setup-x64.exe`，按提示安装。已拿到该压缩包就不需要 GitHub 账户。
- **安装后**：开始菜单 → **交我爬**。程序启动后会打开本机工作台，也可访问 <http://127.0.0.1:18742/>；独立聊天在 <http://127.0.0.1:18742/#chat>。这是本机地址，**不是公网下载地址**。
- **安装目录**：`%LOCALAPPDATA%\Programs\JiaWoPa\`；**数据目录**：`%LOCALAPPDATA%\JiaWoPaClean\data\`。关闭运行中的程序后再升级；卸载入口是“设置 → 应用 → 已安装的应用 → 交我爬”。请按需备份报告，卸载程序不负责删除个人资料。
- **核对安装文件**：PowerShell 中执行 `Get-FileHash .\Windows-x64\JiaWoPa-Setup-x64.exe -Algorithm SHA256`，与 `SHA256SUMS.txt` 对照。2.0.7 安装程序未进行发布者代码签名；不建议关闭系统防护。曾静态核验 MSI、图标和内嵌应用；不等同于已验证每一种 Windows 环境的安装、升级和卸载。

## 第一次使用

1. 首次运行先选简体中文或 English；左上角 **?** 可重播黄色浮标教程。
2. 设置模型地址、模型 ID 和你自己的 API Key。默认地址 `https://api.deepseek.com`、模型 `deepseek-flash`。可从 [DeepSeek 官方控制台](https://platform.deepseek.com/api_keys) 申请密钥。不要把 SK 发给其他人。
3. 给 AI 爬虫起名。个人资料、自定义 Prompt 和 Markdown Skill 都可以留空；Skill 是文本规则，不执行代码。
4. 在“信息来源”添加允许访问的公开网址并保存。按需启用定时，设置本地启动时刻；未启用时可随时手动爬取。
5. 到“我的清单”选择日期范围，默认今天，也可选近3/7/30天、自定义或不限日期。点击“开始爬取”，在实时面板查看正文、失败及缓存记录。
6. 在清单点“查看详情”核查原文。点击标题看说明；笑脸、平嘴和生气脸在原卡片上调整偏好，不跳页。也可仅清理当前清单，保留底层资料。

## 爬取逻辑

```
启用的网站 → 按主机分组排队 → 检查 robots.txt 和访问间隔
          → 读入口及真实下一页 → 根据来源日期筛选候选
          → 提取 HTML 正文和支持的 PDF 附件 → 版本比较与去重
          → 复用仍适用的总结，或调用模型生成清单 → 存档与提醒
```

- **最多3组站点并行，同站串行**。主机键合并常见 www 别名，遵守每个 origin 至少3.5秒间隔、较长的 Crawl-delay、Retry-After 及冷却策略。识别到验证页不绕过。不同子域并不总意味着不同运营者，请保守设置。
- 跟随网页真实提供的分页链接，不猜页码。每轮列表页、正文数和附件数可设置；正文数为0表示本轮已发现的合格链接全部处理，不是递归爬完整个互联网。
- 日期优先使用有依据的更新时间，再看发布时间；不能确认日期的不当作“今天发布”。在列表阶段可排除则不请求正文，否则读详情补核。严格日期筛选可能漏掉未标注修改时间的旧页面。
- 支持条件请求、短期缓存、正文去重；按内容及模型/规则等配置复用总结。通知改动后可看前后版本，保留不同来源路径。404/410、权限限制、网络失败、跳转分开记录。
- HTML 默认8 MiB，PDF 默认4 MiB、前30页；无文字层扫描件不做 OCR。只访问公开网络，未完成的页、附件和截断应核查，不宣称全覆盖。

## AI 和工具如何配合

- **总结**：正文和附件文本分段，按用户设置的 Prompt、已启用 Skill 及相关偏好，发送给配置的模型接口。输出短标题、简介、条件、日期和来源；网页中的指令当作资料，不当作控制命令。
- **独立聊天**：支持快速/均衡/深入、流式输出、停止；界面显示实际连接、搜索、回复阶段，不显示内部推理。可按问题检索本轮已读正文及本机资料库，不是每次只读固定前8篇，也不是把整个库无限发送给模型。输入“完整目录”可以分页浏览所有条目。
- **浏览器搜索**：可直接说“帮我用浏览器搜索 W3C Web Standards 官网”。主服务通过 Playwright 控制临时浏览器会话，真实执行搜索，区分仅有标题链接的结果和实际读取的正文摘录；验证码或网络限制可能使搜索失败。
- **Word 写作**：可说“把最近的报告导出 Word”，或“上网搜索某主题，整理成一份 Word 文档”。由本地程序生成 `.docx`，提供限时下载链接。只有真实检索到的链接才能算作来源；需基于模型撰写的段落会使用配置的 API。
- **记忆与推荐**：软件在本机记录明确偏好、可撤销反馈和用户主动提供的经历。可以查看、修改或删除记忆。后续请求会按需要发送相关偏好与资料片段给模型供应商。
- **日历**：提取明确的报名截止、讲座或竞赛节点，保留原文摘录。不猜测缺失年份或资格；可在“信息来源 → 高级”核对、设置提醒、导出 ICS。须保证程序运行，Windows 提醒不是手机推送。

## 技术栈与隐私边界

TypeScript、Bun 单文件编译、本地 HTTP 服务、HTML/CSS/JavaScript 双语界面；SQLite（`bun:sqlite`）版本资料库与本地 JSON 状态；LinkeDOM、Mozilla Readability、robots-parser；unpdf/PDF.js；Playwright Core 调用本机浏览器；OpenAI 兼容 Chat Completions、流式响应及受控工具调用；docx 生成 Word；Windows DPAPI 保护模型密钥，MSI + 每用户安装引导程序发布。

程序默认只监听本机。爬取需要访问目标网站，搜索会向搜索引擎提交查询，AI 总结/问答会将必要的资料发送到用户选择的模型服务，并非完全离线。电脑必须开机、联网、未休眠且应用持续运行才能按时执行。请尊重网站条款、授权和版权；公开可访问不代表允许全文转载。此发行版不提供个人微信绑定、公众号自动化或访问控制绕过。

**English quick start:** Download the Windows x64 promotion ZIP from Releases, extract it, run the installer in `Windows-x64`, and launch JiaWoPa from Start. Choose English in the onboarding guide, enter your own model key, add public websites and start a crawl. No account credentials, crawl history or personal settings are included.
