# LeetCode Patterns：首先掌握哪 15 个，哪里可以免费练习，以及 AlgoMonster 值得 99 美元或 189 美元吗？（定价、续订和细则）

真正重要且高频的 LeetCode patterns 数量其实很有限：Hash maps, sliding window, two pointers, binary search, tree DFS/BFS, heaps, backtracking, dynamic programming 和 intervals，这覆盖了大多数面试中的核心内容。这些内容的免费资源有很多（完整的题组清单高达 820 题），所以接下来的问题是，免费资源能带给你什么，以及哪里才是付费课程真正值得投资的地方。本指南涵盖了在高频使用中脱颖而出的 15 个 patterns，一份 constraint-to-pattern 速查表，通过两个示例 patterns 的实操演练，AlgoMonster 的当前定价（截至 2026 年底核对：Pro Yearly $99, Pro Lifetime $189, Free plan $0），以及你在付款前应该了解的续订和退款细则。

> **快速推荐：** 如果你已经知道这些 patterns，只需要练习量，那么使用下方的免费资源，不要花钱。如果你需要一套结构化的路径，包含模板和进度跟踪，AlgoMonster Pro 目前定价为 **$99/年**（自动续订）或 **$189 终身买断**，两者均显示 50% 折扣，此外还有免费计划（Free plan）供你在付费前尝试。👉 [查看 AlgoMonster 当前的计划和价格](https://algo.monster/subscribe?fpr=li69)

## 计划一览

AlgoMonster 的定价页面（数据核对时间：2026 年 10 月）列出了三个计划：

| 计划 | 包含内容 | 价格 | 计费周期 | 链接 |
| --- | --- | --- | --- | --- |
| **Free** | 免费课程样本，可尝试后再付费 | $0 | — | [从免费计划开始](https://algo.monster/subscribe?fpr=li69) |
| **Pro Yearly** | 完整内容：Core Patterns, Company Question Banks, AI Coding Interviews, Low-Level Design, Foundation, LLM Fundamentals, Agentic Workflows，包含更新 | $99/年（显示为 50% 折扣） | 每年，自动续订 | [查看 Pro Yearly](https://algo.monster/subscribe?fpr=li69) |
| **Pro Lifetime** | 与 Pro Yearly 相同，一次性买断并包含免费更新 | $189 一次性买断（显示为 50% 折扣） | 一次性 | [查看 Pro Lifetime 定价](https://algo.monster/subscribe?fpr=li69) |

这里没有月度计划，这意味着试用完整产品意味着需要预付一整年的费用。合作伙伴课程，如 Quant SWE Interview Prep，是单独出售的，不包含在上述任何计划中。价格随时间推移有所变动（2026 年 3 月，第三方统计 Pro Yearly 为 $119–$299，Lifetime 为 $459），因此请将任何你看到的价格视为当天的价格，并在结账时确认。

## 值得首先花费时间的 15 个 LeetCode patterns

网上流传的 pattern 数量极其混乱：有 14 个、15 个、19 个、21 个，还有一个最近整理的 GitHub 仓库列出了 41 个。这些并不矛盾，它们只是以不同的粒度切分了同一种材料，而且每个严肃榜单上的高频核心内容都是一样的。按面试频率排序，最近的仓库将它们整理如下：

1. Hash Map / Hash Set
2. Sliding Window
3. Two Pointers
4. Binary Search
5. Prefix Sum
6. String Manipulation / Parsing
7. String Matching
8. Stack
9. Monotonic Stack / Queue
10. Queue / Deque
11. Tree DFS
12. Tree BFS
13. Dynamic Programming (1D)
14. Recursion / Divide and Conquer
15. Backtracking

再往下（heaps, intervals, greedy, graph DFS/BFS, Union-Find, tries）的内容也很重要，但回报是递减的。该仓库作者提出的建议可能是你今天阅读到的最有用的建议：*“在最初的 10-15 个 patterns 上反复练习，直到你无需思考就能应用它们，”* 并且 *“不要盲目刷完所有 820 道题。那是在浪费你的时间。”* 他还给出了关于面试实际运作方式的两个观察，基于他在该仓库的经验：大多数面试流程的成败取决于第一道题，以及面试官会通过后续提问来识别死记硬背的答案，这意味着你必须理解这些 patterns，而不是记住它们。

在针对特定公司进行准备时，公司专属的频率数据会有所帮助，尽管这些数据仅具指示性：LeetCode Discuss 上的汇总一致显示，Amazon 大量考察 sliding window、two pointers 和 Top-K 风格的问题，而 Merge Intervals 和 Trapping Rain Water 则反复出现在 Amazon 和 Meta (Facebook) 以及 Goldman Sachs 的面试中。将这些数据视为一种信号，用于决定优先复习什么，而不是精确的统计数据。

## 如何从 constraint 中识别出 pattern

知道这些 patterns 的名字只是成功了一半；真正的难点在于阅读题目并判断该使用哪一个。最有效的速查表是通过 constraint 来映射的：

| 题目描述 / Constraint | 尝试使用 |
| --- | --- |
| Input array is sorted | Binary search, two pointers |
| 需要 O(1) 查找 | Hash table / hash set |
| 求 max/min 子数组或子序列 | Dynamic programming, sliding window |
| 求 next greater/smaller element | Monotonic stack |
| 求 sliding window max/min | Monotonic queue |
| 需要 range sum/frequency queries | Prefix sum, BIT, segment tree |
| 给定一个 tree | DFS, BFS |
| 给定一个 graph | DFS, BFS, Union-Find |
| 求 top/least K items | Heap, quickselect, bucket sort |
| 合并 sorted lists 或 intervals | Merge sort, heap |
| 给定数据流 | Heap, design |
| 求所有 permutations/subsets/combinations | Backtracking |
| 以上均不是（默认回退） | Hash map/set for O(n) time, or sort for O(n log n) |

运行一遍此表，如果没有任何 constraint 看起来匹配，这本身就是一个信号：这道题很可能是一个需要完整推敲的全新问题，或者你漏掉了一个可以转化为上述某一种情况的细节。

## 实操演练：Two Pointers 和 Sliding Window

以 Two Pointers 为例，展示为什么 categorizing beats grinding。一位在 LeetCode Discuss 上拥有 500 多题经验的作者将其分为五个子 pattern，每个子 pattern 都有各自的复杂度：

| 子 pattern | 时间 | 空间 | 适用场景 |
| --- | --- | --- | --- |
| Opposite direction (left/right) | O(n) | O(1) | Sorted arrays, palindromes, Trapping Rain Water |
| Same direction (fast/slow) | O(n) | O(1) | In-place modification, linked list cycles |
| Sliding window | O(n) | O(k) | Constrained subarrays/substrings |
| Merge | O(n+m) | O(1) | Two sorted arrays/lists |
| Partition (quickselect style) | O(n) | O(1) | Rearranging by condition, Sort Colors |

同一个作者强调的失败模式值得内化：在未排序数组上的 Two Sum 应该使用 hash map，而不是 two pointers。仅仅因为指针速度更快就强行使用它，是人们在有 pattern 意识但识别能力差的情况下最常犯的错误。

Sliding Window 是练习从小到大梯度递进的绝佳 pattern，最近免费仓库中的 20 题列表显示了一个刻意的渐进过程：从 Easy 的 Best Time to Buy and Sell Stock 开始，经过像 Longest Substring Without Repeating Characters 和 Minimum Size Subarray Sum 这样的 Medium 难度变长窗口题目，最后到 Hard 的 Minimum Window Substring、Sliding Window Maximum 和 Subarrays with K Different Integers。同样的仓库在合适的位置替换了 premium-only 的题目，所以整个梯度都可以在免费计划上完成。

## LeetCode pattern 的免费资源能给你什么（以及在哪里停止）

有三个免费资源几乎涵盖了 pattern 目录本身：

- **Automedon 的 ultimate-leetcode-patterns (GitHub)：** 41 个 patterns × 每个包含 20 道题，约 820 道题，按面试频率从高到低排序，没有 premium 门槛，创建于 2026 年年中。
- **Sean Prashad 的 LeetCode Patterns：** 自 2019 年以来，179 道题按 pattern 分组，免费且开源。他基于 constraint 的启发式表格（如上文精简版）仍然是最常被引用的识别指南。
- **Cheatsheet 风格的仓库和 LeetCode Discuss 帖子：** 约 19 行的表格，将每个 pattern 映射到其典型 constraint 和经典问题，外加深入探讨像 14-pattern/130-question 列表和 Two Pointers 细分这样的内容。

它们的限制正是付费产品试图填补的空白。免费资源没有任何进度跟踪，所以你需要自己决定今天学习什么；没有内置的模板或决策流程图；没有错误复习；随着面试形式的变化，没有练习环境。如果这些听起来只是轻微的不便，那么它们确实是，而且你应该坚持使用免费资源。如果你总是坐在一个包含 100 个标签页的浏览器窗口前，却不知道接下来该解决哪道题，那么这就是结构需要付费解决的具体问题。

AlgoMonster 的核心主张（直接来自其产品页面）是围绕大约 48 个可重复使用的 pattern templates 构建的结构：先学习一个 pattern，通过它的 decision flowchart 识别它，然后应用 template。除了核心 DSA 材料外，Pro 还包括 Foundation 课程（适合需要复习基础知识的读者）、Low-Level Design、LLM Fundamentals 和 Agentic Workflows 课程、AI 辅助的 coding interview 练习、一个解答问题的 AI teaching assistant、展示进度和差距的 dashboard，以及一个 Discord 社区。学员评价网站上的用户引用（由 AlgoMonster 自己发布）描述了通常的结果：一位拥有 5 年经验的工程师报告说，在困难题目上挣扎，在开始大约一到两周后达到了 50% 以上的 Medium 题目解出率。像往常一样对待这些推荐，即精挑细选的证据，而不是保证。👉 [在付费前测试免费课程](https://algo.monster/subscribe?fpr=li69)

## 定价、续订和细则

这就是诚实审查 (2026 年 10 月) 发现的漏洞，在你决定之前值得花两分钟时间了解：

- **没有月度计划。** 最短承诺是一整年，预付 $99。
- **自动续订。** Pro Yearly 按当前价格逐年自动续订；一位评论员指出论坛上有关于续订日期让用户感到意外的报道。
- **任何地方都没有公布的退款条款。** 独立评论一致无法找到已发布的退款政策。如果你担心这一点，请在免费计划上试用，并阅读结账时的条款。
- **“限时” 50% 折扣没有列出的截止日期**，而且 AlgoMonster 自己的页面在某些地方显示 $119，而在定价页面显示 $99。这种折扣框架可能是永久性的。要持怀疑态度，但也要务实：截至 2026 年 10 月底的核对，$99/$189 是实际列出的价格。
- **Trustpilot 显示 2.8/5，只有 4 条评论**（2026 年 10 月读取）。样本量太小，没有任何一个方向是有意义的，但在承诺全年订阅之前，请阅读最近的评论。
- **Lifetime 避开了所有续订问题。** $189 一次性买断，包含免费更新，是利用你最担心的细则风险的唯一计划。

👉 [在官方页面上核对 Pro 的当前价格](https://algo.monster/subscribe?fpr=li69)

## FAQ

**到底有多少 LeetCode patterns？** 取决于你如何切分：14 到 41 个取决于粒度。高频核心（Two Pointers, Sliding Window, Binary Search, Hash Map, Tree DFS/BFS, DP, Backtracking, Intervals, Heap）出现在所有列表中。先练习那个核心。

**AlgoMonster 是题库吗？** 不是。LeetCode 有 4,000 多道题；AlgoMonster 有意围绕少数 patterns 组织了一套更精简的课程集。对于纯粹的题量，免费列表每个 pattern 提供 20 道题，这是正确的比较点。

**如果我买得起 LeetCode Premium，免费资源足够吗？** 对于 pattern 练习来说，是的，在很大程度上是这样。Premium 增加了公司专属的题目筛选和锁定题目的访问权限，这是免费列表用替代题目绕过的两件事。

**LEARNPATTERNS 优惠码还在吗？** 它出现在 2026 年 8 月的促销页面上，折扣是 10%（终身计划 $170.10）。该促销活动有明确的有效期，此后一直没有再次确认，所以不要指望它。

## 你应该选择哪一个？

根据你的实际情况进行匹配：

- **你已经了解这些 patterns，并且只需要练习量。** 使用上面的免费列表，按频率顺序刷前 10-15 个 patterns，然后进入针对你目标公司的混合练习。花费：$0。
- **你是初学者或自学成才，需要学习顺序、模板、流程图和进度跟踪。** AlgoMonster Pro 是为这种情况构建的。一次面试季 → **Yearly at $99**。处于连续跳槽模式，或者想在接下来的几年里保持新鲜感 → **Lifetime at $189**，这样可以完全避开自动续订。
- **你刚刚收到面试邀请，有大约 3-4 周的时间。** 现实的做法是混合使用：这周用模板学习这 15 个 patterns，接下来的几周用免费列表进行操练，并且只有当你发现自己因为无计划而浪费了时间时才付费。

在你付款之前，无论选择哪个计划，都要确认两件事：当天的官方价格（价格变动过），以及你接受续订和退款条款，因为它们是自动续订的，而且没有公布的退款政策。如果这两点看起来都合理，👉 [AlgoMonster 的计划和价格都在这里](https://algo.monster/subscribe?fpr=li69)。
