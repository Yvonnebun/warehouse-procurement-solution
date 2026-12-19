# Barcode matching / 条码匹配

[English](#english) · [简体中文](#简体中文)

## English

A recognized supplied barcode has priority. Barcodes are strings so that leading zeros are preserved. When the supported catalog links an input style identifier to multiple product families, including when an official style number overlaps with a product ID prefix, matching follows these steps.

1. Limit the search to official catalog variants under the related parent products. Require the complete normalized product name and variant to agree, including series, material, and length where relevant, plus the full color and size. A trim-specific variant requires evidence such as the catalog's matching body and trim color combination.
2. Prefer qualified candidates whose official style number exactly matches the input. Consider candidates under the other related parents if no exact official style candidate passes verification.
3. If multiple equally ranked candidates remain, compare the full color and size against the original specification to distinguish candidates that share a normalized color alias. Apply the match only if a single candidate remains. Otherwise keep the order item pending for matching.

The conflict path avoids fuzzy scoring and stock-based tie-breaking. An ambiguous style identifier does not create barcode equivalence. Catalog-specific normalization for verified specifications can assist parsing while preserving the imported text. The matching-rule version is recorded in the catalog snapshot workflow.

[System architecture](../../architecture.md)

## 简体中文

已识别的输入条码优先，条码按字符串处理以保留前导零。在支持此规则的目录中，如果输入编号关联多个父商品，例如正式款号和商品编号前缀重叠，按以下步骤匹配。

1. 只检查关联父商品下的官方目录变体。要求规范化后的完整品名和规格一致，核对适用的系列、材质、长度，以及完整颜色和尺码。带领饰等特殊规格需要明确证据，例如目录中的主体色与领饰颜色组合。
2. 优先采用通过核验、且正式款号与输入完全一致的候选。没有合格的同正式款号候选时，再考虑其他关联父商品下的候选。
3. 同优先级仍有多个候选时，用原规格中的完整颜色和尺码比对，区分规范化后相同的颜色别名。只剩一个候选时采用其条码，其余情况将订单项保留为待匹配。

冲突分支跳过模糊评分和按库存择优。款号归属冲突本身不能建立等价条码。已核实的个别目录规格可在解析时规范化，导入原文仍保留。目录快照流程记录匹配规则版本。

[系统架构](../../architecture.zh-CN.md)
