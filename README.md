---
name: literature-windows-report-plant
usage: Windows local script
description: |
  Windows 版植物农学科研文献定时扫描与邮件推送工具。专为植物科学、作物科学、农业生物信息学领域设计，支持最近1天文献自动扫描、HTML报告输出、QQ邮箱自动发送，以及手动即时扫描与定时扫描开关控制。
---

# Windows 版植物农学文献速递工具

## 🎯 核心功能

本工具用于在 **Windows 环境** 下自动生成 **植物/农学 × AI/生物信息学交叉领域** 的文献报告，并通过 **QQ 邮箱** 将结果发送到指定邮箱。

主要功能包括：

1. **📊 最近1天文献采集**  
   自动抓取 PubMed、bioRxiv、arXiv 最近 **1 天** 的植物/农学相关文献。

2. **🌱 植物专项语义筛选**  
   基于植物/作物关键词和 AI/生信方法学关键词进行筛选，自动剔除纯人类/动物非方法学研究。

3. **🤖 DeepSeek LLM 结构化总结**  
   使用 DeepSeek 大模型为每篇文献生成中文结构化总结，包括：
   - 研究目的
   - 研究方法
   - 研究结论

4. **📅 精确元数据提取**  
   支持提取：
   - 精确发表日期（YYYY-MM-DD）
   - 通讯作者单位（PubMed 文献优先）

5. **📰 HTML 报告输出**  
   输出完整 HTML 报告，便于：
   - 浏览器查看
   - 作为邮件附件发送
   - 本地归档保存

6. **📧 QQ 邮箱自动发送**  
   使用 QQ 邮箱 SMTP 自动发送报告，邮件正文仅包含：
   - 日期
   - 文献总数
   - 来源统计
   - 附件说明  
   **不包含文献内容本身**

7. **⏰ 定时扫描 + 手动即时扫描**
   同时支持：
   - 每天上午 9 点自动扫描并发送邮件
   - 用户手动随时立即扫描

8. **🔘 自动扫描开关控制**
   支持两层控制：
   - Windows 任务计划程序启用/禁用
   - 脚本内部自动扫描开关启用/关闭

---

## 🚀 使用场景

本工具适用于以下需求：

- 想要定期接收植物/农学方向最新文献
- 希望自动整合最近 1 天文献并邮件推送
- 希望既能自动扫描，也能在需要时手动立即运行
- 希望报告以 HTML 格式保存和发送
- 希望邮件只包含统计信息，不直接暴露具体文献内容

---

## 📂 文件组成

典型目录结构如下：

```text
literature_windows_pkg/
├── literature_collector_windows.py   # 主脚本
├── literature_config.py              # 配置文件
├── run_literature_now.bat            # 手动立即运行
├── run_literature_scheduled.bat      # 计划任务自动运行
├── install_scheduled_task.ps1        # 安装计划任务
├── enable_schedule.ps1               # 启用计划任务
├── disable_schedule.ps1              # 禁用计划任务
├── remove_schedule.ps1               # 删除计划任务
├── set_auto_scan_on.ps1              # 打开脚本内部自动扫描
├── set_auto_scan_off.ps1             # 关闭脚本内部自动扫描
└── README_windows_literature_report.md

输出目录示例：

D:\literature_report\
├── output\
│   ├── literature-plant-YYYY-MM-DD.html
│   └── latest-plant.html
├── logs\
│   ├── literature_report.log
│   └── literature_report_error.log
⚙️ 工作流程
Step 1：文献采集

从以下来源获取最近 1 天文献：

来源	查询范围	说明
PubMed	最近 1 天	已发表论文，支持 PMID 和通讯作者单位提取
bioRxiv	最近 1 天	预印本，支持 DOI
arXiv	最近 1 天	计算生物学 / AI / q-bio 类植物相关预印本

特点：

所有来源统一为 最近 1 天
不再设置常规最大文献数量截断
更符合“每日收集最近1天结果”的需求
Step 2：植物专项筛选

系统采用植物/农学专项分类逻辑，对标题和摘要进行分类与过滤。

方法学方向
生信方法
AI/ML
预测模型构建
生物学方向
单细胞组学
群体遗传学
遗传学
功能基因组学
基因组学
植物限定词

包括但不限于：

plant
crop
rice
maize
wheat
soybean
Arabidopsis
agriculture
核心过滤逻辑
命中方法学类别 → 保留
命中生物学类别且属于植物/作物研究 → 保留
纯生物学研究但与植物无关 → 剔除
Step 3：DeepSeek 中文总结

每篇文献摘要会调用 DeepSeek 进行结构化中文总结，输出格式为：

【研究目的】
【研究方法】
【研究结论】

若 API 未配置或调用失败，则自动降级为：

返回原始摘要前若干字符作为备用内容
Step 4：HTML 报告生成

系统会生成完整 HTML 报告，内容通常包括：

编辑前言
CNS / 植物科学顶刊精选
重点推荐
按研究领域分组的完整文献列表
每日趋势总结

输出文件：

literature-plant-YYYY-MM-DD.html
latest-plant.html
Step 5：QQ 邮箱发送

系统通过 QQ 邮箱 SMTP 自动发送报告。

邮件正文内容

邮件正文只保留基本统计信息，例如：

报告日期
文献总数
来源统计
附件说明
邮件附件

附件为当次生成的 HTML 文件。

邮件中不包含
具体文献标题
摘要内容
中文总结正文
📧 QQ 邮箱配置说明

以下参数通常显式写入配置文件中：

MAIL_TO = ["your_target@qq.com"]

SMTP_HOST = "smtp.qq.com"
SMTP_PORT = 465
SMTP_USE_SSL = True

SMTP_USERNAME = "your_sender@qq.com"
SMTP_PASSWORD = "your_smtp_authorization_code"
MAIL_FROM = "your_sender@qq.com"

参数含义：

MAIL_TO：收件人邮箱
SMTP_HOST：QQ 邮箱 SMTP 服务器地址
SMTP_PORT：SMTP 端口，QQ SSL 常用 465
SMTP_USE_SSL：是否使用 SSL 加密连接
SMTP_USERNAME：SMTP 登录邮箱账号
SMTP_PASSWORD：QQ 邮箱 SMTP 授权码，不是网页登录密码
MAIL_FROM：发件人邮箱地址
QQ 邮箱授权码获取方式
登录 QQ 邮箱网页版
打开“设置”
开启 SMTP 服务
获取授权码
将授权码填入 SMTP_PASSWORD
⏰ 定时扫描与手动扫描
自动扫描

通过 Windows 任务计划程序实现：

每天
上午 9:00
自动运行主脚本
手动扫描

可通过双击以下文件立即执行一次扫描：

run_literature_now.bat

适用于：

想立即获取最新结果
调试配置是否正确
不想等待计划任务触发
🔘 定时开关控制

本工具支持两层开关。

第一层：任务计划程序开关

通过 PowerShell 脚本管理：

enable_schedule.ps1：启用计划任务
disable_schedule.ps1：禁用计划任务
remove_schedule.ps1：删除计划任务
第二层：脚本内部自动扫描开关

通过 PowerShell 脚本控制配置状态：

set_auto_scan_on.ps1：允许自动扫描
set_auto_scan_off.ps1：禁止自动扫描

这样你可以做到：

计划任务仍保留，但脚本内部禁止执行
或者
彻底禁用任务计划程序
同时仍可通过 run_literature_now.bat 手动即时运行
🛠 推荐使用流程
首次配置
修改 literature_config.py
设置 QQ 邮箱参数
设置 DeepSeek API Key
运行 run_literature_now.bat 测试
确认 HTML 正常生成、邮件可正常发送
开启自动扫描
运行 install_scheduled_task.ps1
运行 enable_schedule.ps1
确认 Windows 任务计划程序中已创建对应任务
暂停自动扫描

有两种方法：

方法 A：禁用计划任务

运行：

disable_schedule.ps1
方法 B：关闭脚本内部自动扫描

运行：

set_auto_scan_off.ps1
需要时立即扫描

运行：

run_literature_now.bat
🔧 常见可配置项

建议在配置文件中维护以下内容：

SEARCH_DAYS_BACK = 1
OUTPUT_FORMAT = "html"

MAIL_TO = ["your_target@qq.com"]

SMTP_HOST = "smtp.qq.com"
SMTP_PORT = 465
SMTP_USE_SSL = True
SMTP_USERNAME = "your_sender@qq.com"
SMTP_PASSWORD = "your_smtp_authorization_code"
MAIL_FROM = "your_sender@qq.com"

AUTO_SCAN_ENABLED = True
SCHEDULE_FREQUENCY = "daily"
SCHEDULE_TIME = "09:00"
🧪 邮件正文示例

邮件正文建议类似如下：

本次文献速递已生成完成。

日期：2026-04-14
总文献数：42
来源统计：
- PubMed：24
- PubMed-CNS：3
- bioRxiv：10
- arXiv：5

完整报告见附件 HTML 文件。
📞 故障排查

遇到问题时可优先检查：

QQ 邮箱发送失败
是否正确开启 SMTP
SMTP_PASSWORD 是否填的是授权码而非登录密码
SMTP_PORT 和 SMTP_USE_SSL 是否匹配
HTML 未生成
检查输出目录是否存在
检查脚本是否有写权限
计划任务未执行
检查 Windows 任务计划程序中任务状态
检查 AUTO_SCAN_ENABLED 是否为 True
DeepSeek 总结失败
检查 API Key 是否正确
检查网络是否能访问接口
无文献结果
检查检索关键词是否过严
检查最近 1 天是否确实有相关结果
✅ 总结

该 Windows 版工具适合用于植物/农学方向科研文献的自动化追踪与管理，核心特点是：

最近 1 天统一扫描
HTML 报告输出
QQ 邮箱自动发送
邮件正文仅保留数量统计
支持自动定时与手动即时扫描
支持自动扫描开关控制

版本：Windows 定时扫描版
适用环境：Windows + QQ 邮箱 + HTML 输出 + 最近1天植物农学文献采集
