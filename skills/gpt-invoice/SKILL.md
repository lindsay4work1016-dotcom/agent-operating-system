---
name: gpt-invoice
description: 下载 Lindsay 的 Google Play 版 ChatGPT Plus 税务发票。用户说「gpt发票」、要求下载 ChatGPT 发票或查找相应开票记录时使用。
---

# gpt发票

- 每次调用默认下载上一个自然月的税务发票，按用户时区（默认 Asia/Shanghai）确定目标年月。用户指定月份或日期范围时，以当次要求为准。
- 这份订阅使用 Chrome 的 Merida 配置。核对 Google Payments 为 Merida 的账户。若需要由用户完成登录或身份验证，通过浏览器交接处理。
- 打开 [Google Payments Activity](https://payments.google.com/gp/w/home/activity)，找到目标月份的 Google Play Apps → ChatGPT Plus (ChatGPT) 已完成交易。若需核对订阅渠道，可在 ChatGPT 设置 → 账单 → 管理查看。月份缺失或出现多笔无法区分的交易时，说明情况并请用户确认，避免用相邻月份代替。
- 打开交易详情，核对日期、产品和金额，点击「Download tax invoice」。验证浏览器下载已完成且文件为 PDF。保留原件，将副本放到本次任务的交付目录，命名为 `ChatGPT-Plus-Tax-Invoice-YYYY-MM-DD.pdf`，避免覆盖已有文件。
- 回复发票日期、金额及 PDF 链接。操作范围为查账和下载，修改账单资料、订阅或付款方式需要用户另行明确要求。
