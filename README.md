# Gabriel Wang 王凯扬

Group CFO in Singapore. Twenty years across commodities trading, corporate and
investment banking, and private banking. Since 2026, much of my recurring
finance work is carried out by a fleet of AI agents I built and run personally,
in daily production, next to real money.

What runs here:

- **An enterprise transformation line.** A conventional group ERP re-fronted
  with an AI-native conversational interface: the strangler pattern over the
  ERP's own authenticated APIs, bounded read tools in daily use, write
  workflows staged behind feature gates and acceptance tests. Engineered for
  controlled enterprise rollout.
- **Finance operations lines.** The evening cash position assembled from bank
  documents and released only after sign-off; incoming requests and mail
  sorted into a morning brief; counterparty questionnaires answered from one
  governed document library.
- **Close and reconciliation lines** that build the daily numbers and refuse
  to publish them on any break or implausible input.
- **Field-data lines** that read handwritten paperwork photographed on site,
  cross-check it against independent records, and hand whatever does not tie
  to a named person.
- **Intelligence publications**: market briefs, meeting digests and
  operational dashboards, researched, written and delivered on schedule.
- **Workflow agents** that file, chase and escalate what people promise each
  other.
- **One desk** where these lines meet, so what needs a decision and who is
  waiting on it are visible in one place.
- **A watchdog layer** that watches all of the above, including the watchers.

The code lives in private repositories, next to the data it touches. Working
slices, rebuilt on synthetic data, are public at
[gabrielwang.ai](https://gabrielwang.ai).

## Operating doctrine

- **LLMs judge, code counts.** The model proposes, explains, ranks. Anything
  that touches money is computed, validated and booked by deterministic code.
- **Every send is gated.** A pipeline that can fail silently will, on the day
  it matters most. Breaks and implausible inputs hold the send; a human sees
  why before anyone else sees the number.
- **Page only on confirmed-down.** Retry first; distinguish transient from
  real. An alert channel that cries wolf trains its owner to sleep through
  the fire.
- **Unattended is a discipline, not a default.** Watchdogs watch the jobs; a
  registry watcher watches the watchdogs; a new test must be seen to fail
  once before its green is believed.
- **Human in the loop where judgment matters.** Automation moves the work.
  Accountability doesn't move.

Each of these was paid for by a specific incident. Ask me about any of them.

## 中文

常驻新加坡的集团首席财务官，二十年大宗商品贸易、企业与投资银行及私人银行经验。2026
年起，我日常的大量财务工作交给一批由我亲手搭建并运行的人工智能代理，每天在生产环境里运行，经手的是真实的钱。

这里在运行的：

- **系统转型**：为传统的集团 ERP 加装对话式入口，调用系统原有的已认证接口，只读工具日常在用，写入流程放在功能开关和验收测试之后分阶段开放。
- **财务日常**：每晚的资金头寸由银行单据汇总成稿，签核后才发出；来件和邮件每天早上分拣成一份简报；交易对手的问卷由一套统一管理的文件库作答。
- **结账与对账**：每天出数，对不平或输入不合理就不放行。
- **现场数据**：识读现场拍照上传的手写单据，与独立记录交叉核对，对不上的交到具体的人手上。
- **信息简报**：市场简报、会议纪要、运营看板，按时成稿、按时送达。
- **事务跟进**：替人记下彼此的承诺，到期催办，逾期升级。
- **一张桌面**：各条线汇到一处，哪件事等决定、谁在等，一眼可见。
- **监控层**：盯住以上全部，也盯住监控本身。

运行准则：

- **模型负责判断，代码负责计数。** 凡是碰钱的数字，由确定性的代码计算、校验、入账。
- **每一次发送都过闸门。** 对不平或输入不合理就扣住，先让人看到原因。
- **确认宕机才叫人。** 先重试，分清瞬时和真故障。
- **无人值守是纪律，不是默认。** 新的检查必须亲眼见它红过一次，它的绿才算数。
- **需要判断的地方由人签核。** 自动化搬走的是工作，责任不搬。

代码在私有仓库里，和它处理的数据放在一起。用模拟数据重建的可操作演示见
[gabrielwang.ai](https://gabrielwang.ai)（中英文）。

---

This page changes rarely; the fleet doesn't. Current state: live, in
conversation.

CFA charterholder · CPA (Aust.) · English and Mandarin (native) ·
[gabrielwang.ai](https://gabrielwang.ai)
