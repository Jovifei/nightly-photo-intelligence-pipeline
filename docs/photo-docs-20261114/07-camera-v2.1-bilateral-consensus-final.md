# AI 相机拍照姿势 v2.1 双边共识定稿（业主终审通过 2026-11-15 20:16）

- 日期：2026-11-15；合成：Muse（PM）
- 状态：**业主终审通过 2026-11-15 20:16**；双边共识已达成。ChatGPT 确认轮第二回签署“8 项全部确认，v2.1 达成双边共识”（BILATERAL_CONSENSUS: CONFIRMED，TECHNICAL_REVIEW: PASSED）；Gemini 第三轮自认 100% UNCONDITIONAL_CONVERGED_LOCKED。无剩余技术分歧，无需第四轮评审。**本确认不构成任何执行授权；HOLD 与 N2B1P 硬停维持。**
- 评审过程：第一轮独立评审 → 第二轮交叉评审（ChatGPT 有条件接受）→ Gemini 第二轮采纳 → ChatGPT 确认轮（C5① 唯一实质分歧）→ 业主拍板 C5① 严格门槛（19:22）→ Gemini 第三轮逐项采纳 → ChatGPT 确认轮第二回签署。
- 评审方：Gemini（Argon，高）/ ChatGPT（极高）。
- 来源：各轮回复全文（`chatgpt/gemini-camera-*-reply-20261115.md`、`chatgpt-camera-confirmation-reply-20261115.md`、`chatgpt-camera-confirmation2-reply-20261115.md`）。C5② 权威定稿文本已写入 NPI 仓，不在此重复抄录（见第二节）。

## 一、八项定稿

### 1）C3 实时反馈与门禁

- 上屏语义：“每个已完成处理、未过期的有效姿势结果及时上屏”；不要求被背压策略淘汰的帧产生推理结果或上屏。
- 组件归属：LIVE_STREAM 指 MediaPipe 姿态任务运行模式（RunningMode.LIVE_STREAM）；KEEP_ONLY_LATEST 指 CameraX 图像分析背压策略（ImageAnalysis.STRATEGY_KEEP_ONLY_LATEST）。
- 双 5 秒门禁（p95 ≤ 5 秒）、并行阶段说明、500ms 滑动窗口 + 状态滞回绿框防抖保持锁定。

### 2）C5① 米制距离验收（业主拍板，2026-11-15 19:22）

正式条款（拟议验收标准，待业主终审批准）：在预先冻结的适用支持域样本内，必须同时满足——

- 有效米制覆盖率 ≥ 70%（“有效”定义为：非拒答且相对独立真值误差 ≤ 25%）；
- 非拒答结果的米制距离中位相对误差 ≤ 20%。

强制并报：评测报告必须同时并列报告原始非拒答覆盖率与全部 Holdout-20 覆盖率（分母固定为 20）。原始非拒答率 ≥ 70% 保留为冗余门槛，严禁以原始非拒答覆盖率替代有效米制覆盖率判定通过。Gemini 第二轮“原始非拒答率为主门槛、有效覆盖率仅报告”的写法作废。

### 3）C5② 姿势精度口径（CONVERGED_FINAL_LOCKED，不重议）

- 零外扩紧致框 + 长边主口径 PCK_body_tight_long@0.05 + 对角线辅报 + 双分母锁死；COCO-17。
- 权威文本：NPI 仓（Jovifei/nightly-photo-intelligence-pipeline）分支 muse/photo-docs-20261114，01-requirements.md §10，commit 460b706c（DOCUMENT_WRITE 已完成，仅改该文档；main 仍 fd9ded5，draft PR #6）。

### 4）C5③ 计时验收与代理指标边界

- 显式保留回调至显示延迟 p95 ≤ 150ms（配合有效更新率 ≥ 10Hz 与连续运行 20 分钟）。
- T_draw_submitted_proxy 不能等同于屏幕物理发光显示时间；仅能采集到代理指标时，报告中只能报“代理延迟（Proxy Latency）”，严禁宣称“实际上屏延迟门禁”已验证通过。
- 不可观测计数诚实标注：受限于 CameraX 标准接口无法可靠统计的淘汰帧数，必须标注为“不可观测”（UNOBSERVABLE），严禁估算或填造数字。

### 5）C4 同步安全与全局 GPU 租约

- 安全传输硬约束：outbox 索引（Gemini 文本：outbox/published/sync_index.json（或 outbox/index.json））+ HTTPS GET + 复用现有证书 Pinning／设备配对鉴权，严禁退回明文 HTTP 或新增未鉴权端口。
- 全局 GPU 租约覆盖 NPI、App LAN、Ollama 与头像项目全部四个工作负载（共享同一张 RTX 4070 SUPER 12GB，遵守双窗口 09:55 / 18:55 停止接收新作业、整卡峰值 ≤ 10 GiB 与 keep_alive: 0）。

### 6）C6 内参与方向契约（ChatGPT 无条件确认）

- 四态内参、原生拓扑、COCO-17 冻结映射、方向锁、Qwen 情境句权限、独立 gaze 字段；“确定性方位标签”理解为依据模型估计经冻结规则转换的标签，不是几何真值。三层契约、方位锁与 Qwen 情境句权限维持确认。

### 7）文档与主机栈（ChatGPT 无条件确认）

- 六篇主文档不改名；Schema 与指标规范分别保持唯一权威来源；规范性附件（verification-metrics-v2.1.md 待生成，见第四节）。
- 主机栈：RTMW-l GPU 主后端、独立检测／ROI／逆变换、MediaPipe CPU 显式降级、CUDA 算子核对；坐标剥离方位标签；Qwen3-VL-2B 生成契约第三层；后端正则拦截；Outbox 落盘。手机端白天 HTTP Pull + 150ms 实时流。

### 8）C2 数据来源与配额

- max_assets:20 究竟能否解释为“单次作业／单子集上限”，不得仅凭字段字面名称认定，必须在 HOLD 状态下结合现行代码与状态机契约完成静态核对并记录结论；任何配额或状态机变更须经业主单独批准。
- 全套数据防线：Calib-20 与 Holdout-20 物理隔离、SHA-256 清单封存、同源不同裁剪／连拍近重复图跨集排除、App 仓 18 张合成缩略图严禁计入 20+20 真实样本集、D-Photo 真实照片入仓授权门禁。
- 照片来源已解决：`F:\billfish构图\人像`（实测存在，递归 1238 文件）；20+20 切分待方案推进时执行。

## 二、决议记录（业主终审 2026-11-15 20:16）

1. 批准本定稿：**已批准**（业主终审通过，2026-11-15 20:16）。
2. 执行授权：**仍未授权**。本共识为纯纸面定稿，HOLD 与 N2B1P 硬停维持；任何实现、模型运行、门禁解封均须业主另外批准。
3. 附件生成：**仍待生成**。Gemini 已问是否按终版共识输出独立附件《verification-metrics-v2.1.md》定稿文本——终审通过后，Muse 再让 Gemini 生成（或由 Muse 按定稿文本起草），未作答。附件尚未生成，不在本仓。

## 三、门禁声明

HOLD 与 N2B1P 严格维持。本定稿的签署仅表示技术讨论收敛，不解封任何执行门禁，不产生代码修改、模型运行或执行授权。
