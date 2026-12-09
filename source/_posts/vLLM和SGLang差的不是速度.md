---
title: vLLM 和 SGLang，差的不是速度
date: 2026-12-10 20:00:00
categories:
  - 训练
tags:
  - 训练
  - 推理
  - vLLM
  - SGLang
  - KV Cache
cover: /images/vLLM-SGLang/cover.png
description: 两个推理框架的差别不在跑分，在它们假设你的请求长什么样。从 PagedAttention 到 RadixAttention，拆开看 KV cache 这笔账。
---

上个月帮同事看一个推理服务，同一张 A100、同一个 8B 模型、同样压在 200 并发，他们那条链路每天吐的 token 只有我们的一半。硬件没差、模型没差、连启动参数都是抄的。

最后发现原因很朴素：他们的流量是几千个陌生人各自问不同的问题，我们的流量是同一份产品手册被反复问。前者每次都要从头算一遍 prompt，后者大部分 prompt 是同一段前缀。

这件事之后我才真正理解 vLLM 和 SGLang 的分歧：它们不是两个性能不同的引擎，是两个对"你的请求长什么样"做了不同假设的系统。跑分只能反映某个假设下的结果，所以先别急着看数字。

## 一次请求在 GPU 上到底发生了什么

模型生成一段话，在硬件上是两件性质完全不同的事。

第一件叫 prefill。你给的 prompt 有多少 token，它就要一次性把这么多 token 全部过一遍网络，算出每一层的 key 和 value 存起来。这一步是矩阵乘，GPU 的算力吃得比较满，属于计算密集。

第二件叫 decode。从第一个输出 token 开始，每生成一个 token 都要把整个模型权重读一遍，再把这一个 token 的 KV 追加到缓存里。注意这里每次只算一个 token，矩阵乘退化成矩阵向量乘，GPU 的算力大量闲置，瓶颈变成显存带宽——权重有多大，每个 token 就得搬多少。

这两件事的比例决定了一切。一个 8B 模型在 bf16 下权重约 16GB，生成一个 token 至少要读一遍这 16GB；A100 的带宽是 2TB/s，理论上一秒最多读一百多次，也就是单个请求一百多 token/s 就到顶了。想让吞吐翻十倍，唯一的办法是同时跑十个请求——让这十次读权重合并成一次。

这就是批处理。所有推理框架的吞吐优化，本质上都是在回答"怎么在同样的显存里塞下更多同时在跑的请求"。

{% mermaid %}
flowchart LR
    A["请求到达"] --> B{"前缀能命中缓存吗"}
    B -- 命中 --> D["复用已有 KV"]
    B -- 未命中 --> C["prefill：把 prompt 全算一遍"]
    C --> D
    D --> E["加入运行中的批"]
    E --> F["decode：每个 token 读一遍权重"]
    F --> G{"结束了吗"}
    G -- 没有 --> F
    G -- 是 --> H["返回结果，KV 留在显存里"]
{% endmermaid %}

而挡住这件事的，是 KV cache。

一个请求的 KV cache 大小大致是 2 × 层数 × KV 头数 × head_dim × 序列长度 × 字节数。7B 模型、8K 上下文，一个请求就要一两 GB。一张 80G 的卡，扣掉权重，能同时装下的请求数是有上限的——你想开更大的 batch，就得先让每个请求占的显存更少。

拿一个具体的例子算一遍。Llama 系的 7B 模型，32 层、8 个 KV 头、每头 128 维，bf16 每参数 2 字节。跑到 8K 上下文时，单个请求的 KV 是 2 × 32 × 8 × 128 × 8192 × 2 字节，大约 1GB。一张 80G 的卡，权重占掉 16G，框架自己再吃几 G，剩下六十来 G 全给 KV，理论上也就装六十来个满长度请求。

注意这是"满长度"的算法。实际请求大多只用到一两千 token，能装几百个。所以真正的问题不是"装得下几个"，而是**分配策略会不会让显存提前耗尽**——这就是下一节要说的事。

vLLM 和 SGLang 的分歧，从这里开始。

## 那 60% 到 80% 的显存去哪了

vLLM 那篇 PagedAttention 论文里有个数字我记了很久：在此之前的主流系统，KV cache 显存有 60% 到 80% 是浪费掉的。

浪费来自三处。一是按最大长度预留——你不知道这个请求最后会生成多长，只好按 max_len 留够，实际用了一半不到。二是碎片——每个请求要一段连续显存，请求长短不一，分配释放几次之后，中间全是补不上的洞。三是重复——两个请求的 prompt 前缀一模一样，却各存了一份 KV。

PagedAttention 的做法是从操作系统抄来的：不再要求连续，把 KV cache 切成固定大小的块（默认 16 个 token 一块），每个请求维护一张块表，逻辑上连续、物理上散落。用到第几块就分配第几块，不预留。

这带来两个直接好处。显存几乎不浪费，论文里的数字是低于 4%；更重要的是块可以共享——两个请求前缀相同，就让它们的块表指向同一批物理块，谁要写的时候再复制一份，这就是写时复制。beam search 的多个分支、一次请求要采多个样本、并行采样，都能共享前面对话的 KV。

代价也很真实：attention 的计算要按块表去 gather，访存不再连续，kernel 写起来麻烦得多。这就是为什么 PagedAttention 不是一个"算法改进"，而是一整套系统重写。

写时复制值得单独说一句，因为它是很多"免费提速"的来源。假设你要同一个 prompt 采五个样本，朴素做法是把这段 KV 存五份；分页之后，五条序列共用同一批物理块，只有在生成出不同 token、需要写入新块时才各自分配。前缀那部分显存只花了一份，beam search 的多个分支同理。这类场景在评测、自我一致性、拒绝采样里很常见，收益是直接的。

效果是论文里那句被引用最多的话：在相同延迟下，吞吐比 FasterTransformer、Orca 这类系统高 2 到 4 倍，序列越长、模型越大越明显。

## SGLang 押的是另一件事

SGLang 的出发点不是"碎片"，是"重复"。

它注意到一个现象：真实应用里，请求之间往往共享很长的前缀。多轮对话，每一轮都把前面的历史再带一遍；few-shot，同一批示例每次都发；RAG，同一份文档被不同的问题反复引用；agent，system prompt 加工具定义动辄几千 token，每一次工具调用都要重发。

如果这些前缀每次都要重新 prefill，那算力就白烧了。

RadixAttention 把这个问题变成了数据结构问题：把所有请求的 token 序列组织成一棵基数树，树的每个节点对应一段 token，节点上存这段 token 的 KV。新请求进来，沿着树找到最长匹配前缀，命中的部分直接复用，只把没命中的尾巴算一遍。

{% raw %}
<figure>
<img src="/images/vLLM-SGLang/radix-tree.png" alt="RadixAttention 的基数树示意：每个节点存一段 token 对应的 KV，新请求沿树匹配最长前缀" style="border:1px solid #e3e3e8;border-radius:8px">
<figcaption style="text-align:center;color:#8a8a94;font-size:13px;margin-top:8px">RadixAttention 的基数树示意 · 示意图，图源：LMSYS 博客</figcaption>
</figure>
{% endraw %}

这里有个容易被忽略的差别。vLLM 也有前缀缓存，但它是按块做的——对每个填满的块算 hash，命中要求前缀在块边界上对齐。SGLang 的树是按 token 精确匹配的，任意长度的公共前缀都能复用，包括那些只有几十个 token 的短前缀。

在"每轮对话只多几百字"的多轮场景里，这个粒度差别会被放大。

举个能直观感受到的例子。三个请求带着同一段三千 token 的系统提示，各自问不同的问题。第一个请求进来，三千 token 全部要 prefill，假如算力跑 3000 token/s，光这一段就是 1 秒；第二个请求进来，前缀命中，这 1 秒省掉，直接开始 decode；第三个同理。也就是说，在共享前缀的流量里，**只有第一个请求付了 prefill 的钱**，后面的首 token 延迟会低一个数量级。

这也解释了为什么有些团队换到 SGLang 之后 TTFT 掉了特别多，而吞吐只涨了一点——他们真正受益的是缓存命中，不是引擎本身更快。

{% raw %}
<figure>
<img src="/images/vLLM-SGLang/prefix-sharing.png" alt="多个请求共享同一段前缀的 KV，命中部分不重复计算" style="border:1px solid #e3e3e8;border-radius:8px">
<figcaption style="text-align:center;color:#8a8a94;font-size:13px;margin-top:8px">多个请求共享同一段前缀的 KV，命中部分不重复计算 · 示意图，图源：SGLang 项目文档</figcaption>
</figure>
{% endraw %}

树的另一个好处是淘汰策略简单：LRU 从叶子开始回收，热的前缀留在树上，冷的前缀自然掉下去。没人需要手工配置"缓存多少条"。

代价同样存在。树的所有权、并发访问、显存回收都要精确控制，一旦前缀被淘汰而某个正在跑的请求还指着它，就得出错。SGLang 在这块的实现复杂度，不比 vLLM 的分页低。

## 结构化输出：少生成的那些 token

SGLang 论文里的第三个卖点是压缩状态机，这件事和 KV 复用没关系，但同样影响吞吐。

让模型输出 JSON 时，朴素做法是让它自由生成，生成完再解析，格式错了重试。约束解码是另一种做法：把 JSON schema 编译成一个有限状态机，每一步只允许状态机认可的 token，模型想跑偏也跑不了。

听起来很美，代价是每一步都要算一次 mask。词表五万到二十万，每个 token 都要判断合法性，这个开销在 decode 阶段相当可观——decode 本来就慢，再加一层逐 token 的判断，很容易把省下的重试全赔进去。

SGLang 的做法是把状态机压缩到 token 级别，预先展开成"当前位置允许哪些 token"的查表结构，运行时只是查表；更进一步是 jump-forward——状态机进入一段确定的字符串（比如 `{"name": "`），就直接把这串 token 塞进去，根本不让模型生成。

在 agent 这类"每次工具调用都要吐一段 JSON"的场景里，这个优化很实在。vLLM 这边有 guided decoding，接 xgrammar、outlines 这类后端，能力上不比 SGLang 弱多少，差距主要在默认配置和实现细节。我不建议把结构化输出当成选型的决定性理由——两边都在快速补齐。

## 在框架之前，先看看 KV 的形状

有一点很容易被忽略：vLLM 和 SGLang 抢的是同一块显存，而这块显存有多大，很大程度上不是它们决定的，是你选的模型决定的。

同一个 7B 参数，用了分组查询注意力（GQA）的版本，KV 头数只有 8 个而不是 32 个，KV cache 直接小四倍。这意味着同样的卡能装四倍的并发。DeepSeek 那套 MLA 更极端，把 KV 压成一个低秩向量，长上下文下的显存开销比标准 MHA 小一个数量级。这些是模型架构给的，换框架换不来。

模型定了之后，还有三个旋钮，两个框架基本都支持。

第一个是 KV cache 的量化。把 KV 从 bf16 降到 fp8，显存减半，精度损失在多数任务上测不出来。vLLM 用 `--kv-cache-dtype fp8`，SGLang 有对应参数。这一项对吞吐的贡献经常比"换框架"大。

第二个是 GPU 之外的那层。KV cache 可以 offload 到 CPU 内存甚至 NVMe，代价是访存延迟上升。适合的场景是"并发很高但每个请求只需要活跃一会儿"，用带宽换容量。

第三个是注意力窗口。滑动窗口注意力、稀疏注意力这类方法，把每个 token 只跟最近的一段算，KV 的增长率从线性变成常数。这是模型和框架共同支持的能力，配置对了能直接突破长上下文的天花板。

我提这些不是要你把注意力从框架上移开，而是想说清楚一件事：**框架优化的是"给定 KV 预算，怎么多塞几个请求"；模型和配置决定的是"预算本身有多大"**。后者往往动一下就是两倍四倍，而前者要花很大力气才拿到百分之几十。

## 调度器：真正拉开差距的地方

功能列表上，两家现在高度重合。连续批处理都有；chunked prefill 都有（把长 prompt 切成块，混进 decode 的间隙里算，避免一个长请求把整批卡住）；投机解码都有；PD 分离都有；MoE 的专家并行都有。

先说 chunked prefill 为什么重要，它是一个很典型的"不优化就互相拖累"的例子。假设一批里混进一个三万 token 的长文档请求，它的 prefill 要跑好几秒，而这几秒里同一批的其他请求一个 token 都出不来——它们的 decode 被这个长 prefill 堵住了，这叫队头阻塞。用户看到的现象是：平时很快，偶尔有人发长文档，所有人的输出都卡一下。

把长 prefill 切成小块、每个 decode 步只算一块，就能把这个尖峰摊平。代价是长请求自己的首 token 变慢了一点。这是一笔用单请求延迟换整体稳定性的交易，值不值取决于你的 SLA 是看 P50 还是 P99。

差别在默认值和工程完成度。

PD 分离是个好例子。prefill 吃算力、decode 吃带宽，两者对硬件的要求不同，混在一张卡上必然有一边浪费。把 prefill 和 decode 拆到不同实例，各自按比例扩缩，是过去一年最有效的吞吐手段之一。vLLM 和 SGLang 都支持，但 SGLang 1.0 干脆把路由层重写成了 Rust 的 sgl-router，专门管"这个请求该去哪个 worker、prefill 和 decode 怎么配对"。

MoE 也是。SGLang 1.0 提了个叫 Paged Experts 的东西，把专家权重按页管理、按需换入换出，号称能在 16GB 的消费级显卡上跑 DeepSeek-V4-Flash（需要 62GB 内存配合）。这类优化 vLLM 也在做，只是路径不同——vLLM 更倾向于把新模型、新硬件的适配铺开，v0.35 一个版本的发布说明里列了 1709 个提交、571 位贡献者，支持列表里全是各家新模型和新卡。

两家都在往前走，只是走的不是同一条路：一个把"通用性"做到极致，一个把"特定场景的默认性能"做到极致。

## 那些数字该怎么读

现在可以解释开头那个现象了，也可以解释为什么两家的跑分看起来互相矛盾。

vLLM 论文说 2 到 4 倍，博客说最高 24 倍，SGLang 论文说最高 6.4 倍。这些数字没有一个是假的，但它们各自对应一个特定的工作负载。

读这类数字时，至少要看三个变量。

第一个是并发和延迟目标。同一个系统，压到 200 并发和压到 20 并发，吞吐能差一个数量级；而"同延迟下吞吐"和"饱和吞吐"是两个完全不同的指标。论文里那句"same level of latency"很关键，很多二手转述会把它丢掉。

第二个是输入和输出的长度比。长输入短输出（RAG、分类、摘要）几乎全是 prefill，短输入长输出（创作、推理）几乎全是 decode，两者的优化方向相反。跨着不同长度比去比较，结论会完全反过来。

第三个，也是最容易被忽略的：前缀命中率。SGLang 的 6.4 倍里，有相当一部分来自请求之间共享前缀；如果换成几千个互不相干的独立提问，这部分收益会大幅缩水。vLLM 的前缀缓存同理，只是它按块对齐，命中率天然低一些。

{% raw %}
<figure>
<img src="/images/vLLM-SGLang/vllm-throughput.png" alt="vLLM 官方博客中的吞吐与延迟对比图" style="border:1px solid #e3e3e8;border-radius:8px">
<figcaption style="text-align:center;color:#8a8a94;font-size:13px;margin-top:8px">vLLM 官方博客中的吞吐与延迟对比图 · 图源：vLLM 博客</figcaption>
</figure>
{% endraw %}

{% raw %}
<figure>
<img src="/images/vLLM-SGLang/sglang-throughput.png" alt="SGLang 论文中不同系统的吞吐对比" style="border:1px solid #e3e3e8;border-radius:8px">
<figcaption style="text-align:center;color:#8a8a94;font-size:13px;margin-top:8px">SGLang 论文中不同系统的吞吐对比 · 图源：SGLang 项目仓库</figcaption>
</figure>
{% endraw %}

看懂这两张图的形状，比记住任何一个数字有用。它们都说明同一件事：**框架之间的差距不是常数，它随并发上升而放大**。低并发时你几乎感觉不到区别，因为瓶颈是单请求的延迟，不是调度；高并发时才轮到 KV 管理和批处理说话。

所以真正该问的不是"哪个快"，而是"我的流量在哪个区间，那个区间里谁更擅长"。

再举一个具体的误读。某份对比报告给出"A 框架吞吐是 B 的 1.8 倍"，结论看着很明确。但翻到附录会发现：测试用的是 ShareGPT 数据集，输入平均 200 token，输出平均 500 token，并发开到 256，而 A 框架开了前缀缓存、B 没开。这四条信息里有任何一条换成别的取值，结论都可能反过来。

所以看到对比数字时，我习惯先找三样东西：测试数据集和长度分布、并发数和延迟约束、以及两个框架的缓存与量化配置是否对齐。三样都齐了，数字才有意义；缺一样，就只能当参考。

## 起服务：两条命令和几个必须调对的参数

两边的启动方式差不多，都是 OpenAI 兼容的 HTTP 服务。

vLLM：

```bash
vllm serve Qwen/Qwen3-8B \
  --gpu-memory-utilization 0.90 \
  --max-model-len 8192 \
  --enable-prefix-caching
```

SGLang：

```bash
python -m sglang.launch_server \
  --model-path Qwen/Qwen3-8B \
  --mem-fraction-static 0.85 \
  --tp 1
```

参数名以你装的版本为准，这两个项目改配置的频率都不低。但有四个东西必须调对，否则跑分再高也白搭。

一是显存占用比例。vLLM 的 `--gpu-memory-utilization` 和 SGLang 的 `--mem-fraction-static` 是同一个意思：留多少给 KV cache。设太低浪费显存，设太高容易 OOM。0.85 到 0.9 是个常见起点。

二是最大长度。`--max-model-len` 直接决定单个请求最多能占多少 KV。设成模型上限，等于允许一个请求吃掉半张卡。绝大多数场景按实际需要设，别贪心。

三是并行度。单卡不用管，多卡要选张量并行还是流水线并行，还要考虑 MoE 的专家并行。这个选错了，吞吐会掉得很惨，而且不会报错。

四是压测口径。别拿 `ab` 或者随便写的脚本压，用官方工具：vLLM 有 `vllm bench serve`，SGLang 有 `python -m sglang.bench_serving`，都能指定数据集、并发数、输入输出长度。压测时盯四个指标——TTFT（首 token 延迟）、ITL（token 间延迟）、吞吐（token/s）、KV cache 使用率。前两个决定用户感受，后两个决定成本。

如果只能记一件事：**在压测里把"请求之间共享前缀"的比例做成一个可调参数**。0% 和 80% 的共享率，会让两个框架的排名颠倒。

上线之后如果指标不对，症状和原因大致能对上：

| 现象 | 大概率原因 | 先查什么 |
| --- | --- | --- |
| TTFT 高但吞吐正常 | prefill 排队，长 prompt 堵住短请求 | 开 chunked prefill，看排队队列长度 |
| TTFT 正常但 ITL 抖动 | 批里混了长度差很多的请求，KV 反复换入换出 | 看 KV 使用率与抢占次数，调 `max-num-seqs` |
| 两个都正常但吞吐上不去 | 并发没打满 / 模型太小算力闲置 / 采样参数导致提前停 | 看 batch 实际大小与 GPU 利用率 |
| 吞吐随并发先升后崩 | KV 超限触发抢占，请求被反复重算 | 降 `max-model-len` 或加卡，别硬压 |
| 前缀命中率上不去 | 请求开头带了时间戳、随机 ID、user id | 把可变部分挪到 prompt 末尾 |

最后一条是很多人踩过的坑：system prompt 里塞了当前时间，或者每条消息前面拼一个请求 ID，前缀就永远对不上，缓存形同虚设。这类问题在框架层面看不出来，只能靠对比"命中率"和"你以为的命中率"发现。

## 我现在的判断

回到开头那个问题。

如果你的流量像"很多人问同一份文档里的事"——客服知识库、代码助手、agent 多轮工具调用、长 system prompt 的固定人格——SGLang 的假设和你的流量对得上，它在前缀复用上的默认值也更激进。

如果流量像"很多人问各自不同的事"——通用 API、开放域问答、请求之间几乎没有共同前缀——vLLM 更稳，它的分页调度对异构请求更友好，生态和模型覆盖也广得多。这不是保守选择，是它确实在这个方向上积累得更久。

混着用完全正常。我见过比较务实的做法是：前面挂一层路由，按前缀特征分流——命中已知前缀的走 SGLang 集群，没命中的走 vLLM。麻烦的地方不在框架，在你要有一层能识别"这个请求像不像之前那个"的路由，而这层路由本身就要维护缓存状态。

最后一个提醒：这两个框架解决的都是"同样硬件多吐几个 token"。如果模型选错了、prompt 写得冗余、batch 策略没调，换个框架最多帮你挽回百分之二三十。真正的数量级差异，往往来自"要不要让模型算这件事"。

## 参考资料

- PagedAttention / vLLM：*Efficient Memory Management for Large Language Model Serving with PagedAttention*，SOSP 2023，[arXiv:2309.06180](https://arxiv.org/abs/2309.06180)
- vLLM 官方博客：*vLLM: Easy, Fast, and Cheap LLM Serving with PagedAttention*，[blog.vllm.ai](https://blog.vllm.ai/2023/06/20/vllm.html)
- SGLang：*SGLang: Efficient Execution of Structured Language Model Programs*，[arXiv:2312.07104](https://arxiv.org/abs/2312.07104)
- LMSYS 博客：*Fast and Expressive LLM Inference with RadixAttention and SGLang*，[lmsys.org](https://lmsys.org/blog/2024-01-17-sglang/)
- 版本信息：vLLM `v0.35.0`（2026-12-08）、SGLang `v1.0.0`（2026-12-04），均 Apache-2.0

## 相关阅读

- [SFT 入门：把模型的输出调成你要的样子](/2026/12/09/SFT/)
- [PageIndex：不用向量库，让模型像人一样翻目录](/2026/12/08/PageIndex/)
- [Context：从人与人到 Agent 与 Agent](/2026/11/18/Context-%E4%BB%8E%E4%BA%BA%E5%88%B0Agent/)
