![openPangu-7B 在昇腾 910B 上的训练曲线，三种学习率，全局批次为 4](./training.svg)

## 用盘古跑的两个课程实验

### 新闻实体和情感抽取

用 MindSpeed-LLM 微调了 openPangu-7B。选了 3 个学习率，batch size 分别设成 2 和 4，一共跑了 6 组。上图是 batch size 为 4 的那三组。

把学习率从 `5e-6` 调到 `1e-5`，batch size 为 4 时，联合 F1 从 0.3658 涨到 0.4292。换成 2，分数反倒从 0.3925 降到了 0.3800。只测了 20 条新闻，样本有点少。

<details>
<summary>展开看 6 组结果</summary>

| 学习率 | 全局批次 2 | 全局批次 4 |
| :--- | ---: | ---: |
| 1e-5 | 0.3800 | **0.4292** |
| 5e-6 | 0.3925 | 0.3658 |
| 1e-6 | 0.3400 | 0.3442 |

表里是联合 F1，取实体 F1 和实体情感配对 F1 的平均值。

</details>

### 从外卖评论里筛出食品安全问题

这个任务用的是 openPangu-1B。验证集里有 2,000 条评论，其中 302 条涉及食品安全。换成 LoRA 后，少漏了 11 条，多误报了 3 条。

| 方法 | 误报 | 漏报 | 正类 F1 |
| :--- | ---: | ---: | ---: |
| 全量微调 | 7 | 48 | 0.9023 |
| LoRA 微调 | 10 | 37 | **0.9185** |

---

[openPangu 提示词实验 · Notebook](https://github.com/looyulhy/huaweiyun-NLP-course)　/　[7B 全量微调 · Shell 脚本](https://github.com/looyulhy/8th/blob/main/tune_pangu_7b_full_ptd.sh)
