# WB-02 编辑收货地址后，独立账单地址被改选

## 测试方法和需求依据

白盒测试。结账页的 `saveAddress` 保存地址后，会同时把收货及账单地址的选择设为刚保存的地址。让两个地址先指向不同记录，再编辑收货地址，可以观察保存是否影响另一项选择。见 [Checkout.tsx](../../frontend/src/pages/Checkout.tsx#L88-L102)。

[REQ-5.4](../../requirements/requirements.yaml#L1352-L1362) 支持独立选择账单地址，并要求编辑或重开时保持结账步骤的数据。[REQ-5.7](../../requirements/requirements.yaml#L1507-L1517) 要求编辑 Home 地址后，该地址仍可选且商品和汇总保持一致。课程 [地址页参考图](../../requirements/reference/checkout_address.png) 用于核对结账地址界面。

## 与已有测试的区别

[REQ-5.4 基线](../baseline/REQ-5.4.spec.ts) 检查取消同地址后出现账单地址区，使用的是单个 Home 地址。[REQ-5.7 基线](../baseline/REQ-5.7.spec.ts) 检查 Home 街道更新及结账继续。新增用例使用两条地址，检查保存 Home 后另一条 Office 的选中状态。

## 前置条件和步骤

启动课程 PrestaShop，使用空购物车、无地址记录的本地测试账号。通过 UI 加入一件默认 M / White 的 `Hummingbird order-confirmation t-shirt`（$27.00），进入购物车，再进入结账。

1. 在 `Personal Information` 点 `Continue`，进入 `Addresses`。
2. 通过 `Add new address` 创建 Home（`1 Commerce Road`）和 Office（`77 Market Street`）。两条地址均可填写测试姓名 `Team Tester`、城市 `Shanghai`、邮编 `200000`、国家 `China` 和课程示例电话 `13800000020`。
3. 收货选 Home。取消 `Use same address`，在 `Invoice address` 中选 Office，确认已经选中。
4. 点击 `Edit address Home`，只把 `Address` 从 `1 Commerce Road` 改为 `88 Market Street`，点击 `Save`。
5. 检查收货地址、`Use same address` 和账单地址的实际选择。

## 预期与实际

预期收货地址为更新后的 Home，`Use same address` 维持未勾选，账单地址仍选 Office。实际 Home 更新成功，复选框仍未勾选，账单地址却从 Office 跳到 Home。两次实测中商品仍为一件，订单汇总总额均为 $32.00。

## 实测证据

在课程版本 `cfacdb1` 用两个独立测试账号复现 2/2 次。实测范围到结账表单的账单地址选择。

- [编辑前，收货 Home、账单 Office](assets/wb-02/invoice-before-edit.png)
- [保存后，收货和账单均为 Home](assets/wb-02/invoice-after-edit.png)
- [两次浏览器观测](assets/wb-02/observed.json)
