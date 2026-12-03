# WB-03 两次独立下单返回同一个订单号

## 测试方法和需求依据

白盒测试。结账处理函数按地址文本、付款方式、配送方式、总额和商品明细查找历史订单。任一历史记录匹配时，函数清空当前购物车并返回该记录。这条分支可以通过两次独立购买同一规格、同一件数的商品触发。见 [store.ts](../../backend/src/slices/store.ts#L474-L500)。

[REQ-5.6](../../requirements/requirements.yaml#L1448-L1463) 规定完成下单后产生新订单，确认页给出分配的订单号。[REQ-7.5](../../requirements/requirements.yaml#L1941-L1953) 要求历史订单能按订单编号识别和查看。PrestaShop 9.0.0 上游以当前购物车判断是否已经转成订单，并为新订单流程分配未使用的订单号。参考行为依据为课程需求及 [上游订单校验和编号生成](https://github.com/PrestaShop/PrestaShop/blob/9.0.0/classes/PaymentModule.php#L214-L270)。

## 与已有测试的区别

[REQ-5.6 基线](../baseline/REQ-5.6.spec.ts) 覆盖一次下单和确认页。[REQ-7.5 基线](../baseline/REQ-7.5.spec.ts) 检查已有订单及详情。本用例在第一次确认后回到首页、重新加购并完整结账第二次，然后比较两次编号和历史订单行数。

## 前置条件和步骤

使用独立运行的课程 PrestaShop 和本地虚构测试账号。账号的订单历史与购物车起始为空，配送地址使用 Home。实测的 Home 街道为 `88 Market Street`，城市 `Shanghai`，邮编 `200000`，国家 `China`。可在第一笔结账的地址步骤通过 UI 创建地址。

1. 从首页打开 `Hummingbird order-confirmation t-shirt`，以 M / White、数量 1 加入购物车，从确认弹窗进入购物车，再点击购物车的 `Proceed to checkout`。
2. 在结账页继续个人信息步骤，收货选 Home，保持 `Use same address`，配送选 `Delivery`，付款选 `Bank wire`，勾选 `Terms and conditions`，点一次 `Place order`。记录确认页订单号和商品。
3. 在订单确认页点 `Continue shopping` 回首页，从商品页重新加入同一件商品。按第 1、2 步独立完成第二次结账，记录第二个确认页的订单号。
4. 通过 `My account` 打开 `Order history and details`，比较两笔订单的编号和行数。

## 预期与实际

预期两次购买各产生一笔订单，编号不同，订单历史有两行。每笔均为一件商品，含 $5.00 运费，总额 $32.00。实际第二次显示确认页，但沿用第一笔编号，历史只有一行。两次独立验证分别得到 `PS-MUWMMM65770 → PS-MUWMMM65770` 和 `PS-MUWMMOLB150 → PS-MUWMMOLB150`。

## 实测证据

在课程版本 `cfacdb1` 用两个独立测试账号复现 2/2 次。操作在本地教学实现中执行。

- [第二次下单后的确认页](assets/wb-03/order-second-confirmation.png)
- [两次下单后订单历史只有一行](assets/wb-03/order-history.png)
- [两次验证中每个账号的两次订单编号](assets/wb-03/observed.json)
