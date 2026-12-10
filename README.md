# ZrsMaaa

我关注金融 Agent 的评测与可靠性。一个经常遇到的问题是：模型能引用正确的财报，为什么仍会报错营收？

**[ClaimCheck](https://github.com/ZrsMaaa/claimcheck)** 能把回答核对到具体的财报单元格。演示里，94,930 百万美元确实是苹果原表上的数字，但它只覆盖三个月。运行同一份答复，分别传入和省略“问题要求全年”这个条件，就能看到两种判定的差别。[一分钟演示](https://github.com/ZrsMaaa/claimcheck#一分钟演示)

**[Agent 实测手记](https://github.com/ZrsMaaa/agent-fieldnotes)** 记录这个问题是怎么发现的。里面有苹果、微软和亚马逊的报表样例，两个取数与复核角色的交接记录，以及检索失败的原始输出。[取数与复核实验](https://github.com/ZrsMaaa/agent-fieldnotes/tree/main/experiments/002-review-agent)

我也做了一款 Python 发布检查工具。它回答一个简单的问题：仓库 README 里的命令，在用户下载到的 wheel 里能找到对应模块吗？[readme-wheel-check 与两份真实发布包对照](https://github.com/ZrsMaaa/readme-wheel-check)
