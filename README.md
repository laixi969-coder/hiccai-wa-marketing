# hiccai-wa-marketing

从顾客正在做的选择出发，写一句有依据的广告、回一次价格异议，或找出商家应该先改的服务步骤。

## 先试一个问题

```text
用 $hiccai-wa-marketing 帮我的维修店改门口牌。
车主最常问“明明还能开，为什么要换？”
我们能交还旧件，目前没有统一的换前检测记录。
给我一句今天能贴的话，再给一项值得试行的服务改动。
```

**今天能贴**　换下来的旧件，您可以带走。

这句话只说明旧件去向。车主想知道的是换件是否必要。可以先试一单，在顾客授权前展示故障、适用标准和可选处理方案。记录能否解决疑问，等门店确实能稳定执行再对外宣传。

## 使用

下载仓库后，将 [skills/hiccai-wa-marketing](skills/hiccai-wa-marketing) 整个目录放入 Codex 的技能目录。保留其中的 `SKILL.md`、`agents/` 和 `references/`。单独使用无需安装其他技能。

```text
用 $hiccai-wa-marketing 改写这张海报。保留能查到的事实，只给两条不同场景的标题。

用 $hiccai-wa-marketing 对照这两份报价。按客户实际用量算差价，给一条能直接发的微信。

用 $hiccai-wa-marketing 复盘这次限量销售。产量和广告同时变了，请区分销量、当天贡献和仍不能判断的部分。
```

## 接收洞察

可以直接粘贴访谈或业务资料，也可以输入 [hiccai-insight](https://github.com/laixi969-coder/hiccai-insight-new) 输出的[决策记录](skills/hiccai-wa-marketing/references/decision.schema.json)。指定要处理的记录与交付形式即可。只有需要结构化结果时才要求返回 JSON。

| 要解决的问题 | 参考 |
| --- | --- |
| 顾客为什么选这家，承诺怎样兑现 | [购买理由与经营动作](skills/hiccai-wa-marketing/references/offer.md) |
| 怎么回顾客、写提案、拍验证镜头 | [交付示例](skills/hiccai-wa-marketing/references/delivery.md) |
| 如何核对证据、区分售罄与增收 | [研究与验证](skills/hiccai-wa-marketing/references/evidence.md) |
