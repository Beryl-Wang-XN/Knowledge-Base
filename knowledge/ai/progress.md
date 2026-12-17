# AI 学习打卡表

> 每日记录学习情况。配合 `learning-plan.md` 使用。
> 状态：✅ 已学习 ｜ ⏭️ 跳过 ｜ 🔜 待进行 ｜ 🏗️ 建设

## 当前进度

> 状态更新：2026-11-30。

- **所处阶段**：阶段一已打卡五课。10 月 22 日是 KV Cache，11 月 5 日是 Prefill 与 Decode，11 月 9 日是连续批处理，11 月 24 日是决策模型与生成式模型，11 月 30 日是三套推理引擎处在哪一层。B、D、E、G 的条目仍在库里。A、C、F 有条目。
- **正式每日页**：`daily/2026-11-30.md`。上一课是 `daily/2026-11-24.md`。`daily/_sample.md` 仍只是版式样例。
- **inbox**：2026-11-30 学完推理引擎，并入 Robotics ER 2、Genie 4、Oracle Marketplace、Gemini 4 Carbon、ServiceNow 合作、robots.txt 训练信号。Control Tower Alliance 的新闻稿当天没打开，保持 open。其余本地 open 未点名，仍 open。远端 11 月 25 日至 30 日的 15 条没有拉取。10 月 26 日、10 月 30 日和 11 月 9 日 8:00 没有产物，不补拉。
- **8:00 自动化约定（2026-11-09 起）**：每天只把新情报写入 `knowledge/ai/inbox/` 并直接推送到 `feature/beryl-build-knowledge-base`；不新开分支、不新开拉取请求，不写 entries、registry、daily、publish、progress 或学习计划。若某天未推送，当天留空，不在次日补写。
- **没有准确数据的字段**：写在对应条目和模型档案里。
- **档案还没建**：智谱 GLM、豆包。Jev、Kimi K3.1 Pro、GPT-6.1 Terra、Gemini Robotics ER 2、Genie 4、Gemini 4 Carbon 已建档。Kimi、Terra、Robotics ER 2、Genie 4、Carbon 不在旗舰价表里。
- **下一课**：从回顾排入的课已经空了。下一次回到还没上过每日页的单元，先看 `entries/B-inference/inference-lifecycle.md`。

## 打卡记录

| 日期 | 状态 | 主轨·学了什么 | 副轨·情报要点 |
|------|------|--------------|--------------|
| 2026-11-30 | ✅ | **引擎在卡和 Agent 中间**。Agent 走 OpenAI 兼容接口，引擎装 checkpoint，卡提供算力和显存。vLLM 文档把强化学习拆成 rollout 和 Weight Transfer。SGLang 首页写与主要强化学习框架集成。8 月 31 日的性能倍数没有改记成今天的新测量 | 点名七条里六条写入：Robotics ER 2 预览，输入 131072、输出 65536，价格没有准确数据；Genie 4 博客仍是研究预览；美国 Oracle 客户可经 Marketplace 买 API、Codex、ChatGPT Work；Carbon 入门价 $2/$10，结束后 $4/$20；ServiceNow 的 MCP 当天可用，语音和安全写了 2027 的日期；训练偏好信号里 Google 的理解和 IETF `-01` 的 token 分开记。Control Tower Alliance 新闻稿没打开，保持 open |
| 2026-11-24 | ✅ | **决策模型和生成式模型差在依赖放在哪**。生成式的下一个 token 条件于已经写出的 token，所以 Decode 串行、按长度计费。Jev 的博文写一次查询并行打出全部概率，基数超过 255 改成两段；没有网络图。Decisions API 只公开了 GPT-6 Luna 上的概率槽位，不收 output 费不能反推计算图 | 点名四条：前沿训练不接公网，9 月 20 日事件后 11 天恢复；Anthropic 11 月 20 日完成上市，Class A 每股 $83；GPT-6.1 Terra 标准价 $1/$0.05/$5，不改 GPT-5.6；GSA 政府渠道 40% 折扣，不改公开牌价 |
| 2026-11-09 | ✅ | **连续批处理为什么不是把 batch 开得更大**。静态批处理要等最慢的一条；连续批处理按每个 token 换入换出。Orca 在 GPT-3 175B 上、相同延迟下相对 FasterTransformer 吞吐 36.9×；vLLM 博客是相对 Transformers 最高 24×、相对 TGI 最高 3.5×。数字沿用条目里 8 月 31 日和 9 月 1 日的核实，当天没有重开论文 | 点名三条：Claude Enterprise 合并对话与 Cowork，40%/30% 不改 Fable 5 牌价；Google Cloud 两种 Claude 托管同价，差别是数据处理者；Kimi K3.1 Pro 首页 ¥13/¥68，高速版输入输出加倍，不进旗舰价表 |
| 2026-11-05 | ✅ | **Prefill 与 Decode 为什么特性相反，以及这怎么变成输入、输出不同价**。Prefill 一次并行整段输入，卡在算力，决定 TTFT；Decode 每步 1 个 token，反复搬运权重和 KV Cache，卡在显存带宽，决定 TPOT | 点名四条：Jev 不生成文本，公布价 $0.042/百万 input、output 不加价；Agent Compute Engine 客户预览在未来数月，凭证在 microVM 外；Decisions API 为 GPT-6 Luna，$0.10/$0.01 每百万 input，不改 GPT-5.6；SGLang Trainium beta 用 Trainium3 做 rollout、单台 H200 训练，无吞吐数字 |
| 2026-10-22 | ✅ | **KV Cache 为什么占显存，以及这怎么变成并发和成本**。用已核实的 vLLM 论文量级：13B 在 A100 40GB 上权重大约 65%、缓存大约 30%；传统管理有效利用 20.4%–38.2%，PagedAttention 浪费低于 4% | 点名三条：DeepInfer 开源但不含 KV cache 与负载均衡；OpenShell 用 inference.local 把凭证留在网关；OpenAI 模型将进 Google Cloud Model Garden，公告无价格 |
| 2026-08-31 | 🏗️ | **B 推理模块深度核实升级**：用 web_fetch 核实一手源（Orca 论文、PagedAttention 论文、FlashAttention 论文、投机解码论文、vLLM/SGLang/TensorRT-LLM 官方文档、Artificial Analysis 方法论），将 7 条全部重写为丰富版 | 核实到的关键数据：Orca 在 GPT-3 175B 上 **36.9×** 吞吐；投机解码 **2-3×** 无损加速；PagedAttention 吞吐 **2-4×**；**TensorRT-LLM 已移除 TensorRT 后端改用 PyTorch 后端**（修正旧条目错误）；TTFT/TPOT 官方定义 |
| 2026-08-31 | 🏗️ | **backfill 全量首建**：A(4)+B(7)+C(4)+D(4)+E(3)+F(3)=25 条条目 + 5 个模型档案 + 静态站点 | Qwen3.8-Max（2.4T/95B MoE）；GPU 规格；推理引擎格局 |
