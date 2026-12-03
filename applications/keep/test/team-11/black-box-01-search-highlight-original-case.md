# BB-01 搜索高亮改变了显示的笔记标题

## 测试方法和需求依据

黑盒测试。根据搜索不区分大小写的规则，用与标题原文大小写不同的查询词，检查可见标题、高亮片段和笔记区域名称。[REQ-4.1](../../requirements/requirements.yaml#L667-L680) 要求高亮匹配的原文片段，[REQ-2.1](../../requirements/requirements.yaml#L84-L94) 要求活跃笔记区域的可访问名称与可见标题一致。课程 [搜索界面参考图](../../requirements/reference/search_suggested_filters.png) 用于核对搜索入口。

## 与已有测试的区别

[REQ-4.1 基线](../baseline/REQ-4.1.spec.ts) 用小写 `st` 检查结果集合和高亮是否出现，高亮文本按大小写不敏感的表达式判断。本用例以全大写 `ST` 搜索，逐字比较搜索前和搜索中的可见标题，并核对可访问名称。

## 前置条件和步骤

启动课程 Keep，选择一个尚未使用的笔记标题。以下用 `Study schedule Team 11 case 1` 为例。

1. 点击 `Take a note`，输入标题 `Study schedule Team 11 case 1` 和正文 `Math on Monday`，点击 `Close` 保存。
2. 确认卡片可见标题以 `Study` 开头。
3. 在 `Search` 输入大写 `ST`。检查匹配笔记的可见标题和高亮片段。可在浏览器无障碍面板核对该笔记区域的名称。
4. 清空搜索并回到 `Notes`，检查标题是否恢复。

## 预期与实际

| 检查项 | 预期 | 实际 |
| --- | --- | --- |
| 匹配笔记的可见标题 | `Study schedule Team 11 case 1` | `STudy schedule Team 11 case 1` |
| 高亮片段文本 | 标题里的 `St` | 输入词 `ST` |
| 笔记区域可访问名称 | 与可见标题一致 | 仍为原名 `Study schedule Team 11 case 1`，与搜索时的可见标题不一致 |

回到 `Notes` 后标题恢复原样。这一异常可在搜索结果中观察到。

## 实测证据

在课程版本 `cfacdb1` 用两个独立浏览器会话和不同标题复现 2/2 次。

- [搜索前的标题](assets/bb-01/keep-before-search.png)
- [搜索后的标题和高亮](assets/bb-01/keep-after-search.png)
- [两次浏览器观测](assets/bb-01/observed.json)
