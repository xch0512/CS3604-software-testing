# WB-01 再次加购同款同规格，提示成功但件数不增加

## 测试方法与设计依据

白盒测试。商品详情页的 `Add to cart` 会调用 `addToCart`。它按当前购物车、商品、尺码和颜色查找已有行。首次加入会插入一行。已有行时，该分支把数量直接写成本次请求的数量。连续两次各买 1 件同款、同尺码、同颜色的商品，可以分别走到这两个分支。见 [被测实现 `store.ts` 第 163–176 行](../../backend/src/slices/store.ts#L163-L176)。

## 对应需求与参考依据

- [REQ-3.3](../../requirements/requirements.yaml#L745-L751) 要求加购成功后购物车件数增加，点 `Continue shopping` 返回同一详情页，从确认框点 `Proceed to checkout` 进入购物车并显示正确的小计。
- [REQ-4.1](../../requirements/requirements.yaml#L1019-L1030) 规定购物车件数按商品单位计，数量和金额应一致。[REQ-4.2](../../requirements/requirements.yaml#L1050-L1058) 给出了同一预置商品数量为 2 时的小计 `$50.00` 和总额 `$55.00`。
- 课程参考 [加购截图](../../requirements/reference/add_to_cart.png) 和 [购物车截图](../../requirements/reference/cart.png) 用于核对页面及字段。PrestaShop 9.0.0 上游源码中，前台加购默认使用 `up`，对于购物车已有的同一商品组合，会在已有数量上增加本次加入量。见 [前台加购入口](https://github.com/PrestaShop/PrestaShop/blob/9.0.0/controllers/front/CartController.php#L441-L468) 和 [数量更新分支](https://github.com/PrestaShop/PrestaShop/blob/9.0.0/classes/Cart.php#L1397-L1437)。上游预期来自源码核对，浏览器实测针对课程被测实现。

## 与已有用例的区别

[REQ-3.3 基线](../baseline/REQ-3.3.spec.ts) 覆盖首次加入、关闭成功弹窗后留在同一详情页，以及从首次弹窗进入购物车。新增用例关闭弹窗后再次点详情页的 `Add to cart`，覆盖购物车已有该规格的加购分支。[REQ-4.2 基线](../baseline/REQ-4.2.spec.ts) 则通过购物车行里的 `Increase quantity` 修改数量。

## 前置条件与复现步骤

启动课程仓库的 PrestaShop 应用。用新的无痕窗口作为访客打开首页，确认顶部是 `Cart (0)`。使用默认预置的 `Hummingbird cart t-shirt`，规格 `M / White`，单价 `$25.00`，可用库存 `50`。

1. 在首页 `Popular Products` 中打开 `Hummingbird cart t-shirt`，保留 `M / White` 和 `Quantity = 1`。
2. 点 `Add to cart`。确认弹出 `Product successfully added to your shopping cart`，顶部变为 `Cart (1)`。
3. 在弹窗中点 `Continue shopping`，确认仍在同一商品详情页，规格不变，`Quantity` 仍为 `1`。
4. 再点一次 `Add to cart`。等待成功弹窗出现，查看顶部的购物车件数。
5. 点第二次弹窗内的 `Proceed to checkout`。在 `Shopping cart` 查看该商品行的数量、小计以及右侧汇总。

## 预期与实际

| 检查项 | 预期 | 实际 |
| --- | --- | --- |
| 第二次加购后的顶部购物车 | `Cart (2)` | 仍为 `Cart (1)`，同时出现成功弹窗 |
| `Hummingbird cart t-shirt` 的 `M / White` 商品行 | 1 行，数量 `2` | 1 行，数量 `1` |
| 行 `Subtotal`、`Items subtotal` | 均为 `$50.00` | 均为 `$25.00` |
| `Shipping`、`Total` | `$5.00`、`$55.00` | `$5.00`、`$30.00` |

对照操作是在记录上述结果后，再点购物车行里的 `Increase quantity`。该操作可以将数量更新为 `2`，行小计和商品小计都更新为 `$50.00`，总额变成 `$55.00`。

## 实测证据

课程实现版本为 `cfacdb1322043bbd3b34b90ac74ad65fef9595c7`。2026-12-03 使用无头 Chrome 做了两批验证，每批从两个独立的空购物车访客会话开始。四次均通过页面操作复现，购物车件数变化均为 `0 → 1 → 1`。

- [第二次加购的成功弹窗](assets/02-second-add.png)
- [第二次加购后购物车仍为 1 件](assets/03-cart-after-second-add.png)
- [四次浏览器观测记录](assets/observed.json)
