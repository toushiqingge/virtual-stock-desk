# virtual-stock-desk

「虚拟盘复盘」工作台的数据仓库。

- `data/portfolio.json`：虚拟账户的全部状态——初始资金 `initialCapital`、交易流水 `trades`、复盘记录 `reviews`。
- 工作台首页读取这个文件（经 GitHub API），实时行情取腾讯行情接口（`qt.gtimg.cn`），自动计算持仓市值、浮动盈亏、今日盈亏；首页只读，不写。
- 记录买卖、保存复盘由豆包对话里的助手通过 GitHub 连接器写入本文件（每次修改一次 commit）。

## 字段

```jsonc
{
  "version": 1,
  "initialCapital": 100000,
  "currency": "CNY",
  "createdAt": "2026-12-23",
  "updatedAt": "2026-12-23T18:40:00+08:00",
  "trades": [
    { "id": "t-20261223-01", "date": "2026-12-23", "time": "14:30", "code": "600519", "name": "贵州茅台", "side": "buy", "price": 1530.0, "qty": 10, "fee": 5, "reason": "回踩 20 日线" }
  ],
  "reviews": [
    { "id": "r-2026-12-23", "date": "2026-12-23", "summary": "追高买入被套，明日不加仓", "content": "…", "tags": [] }
  ]
}
```

- `side`：`buy` 买入 / `sell` 卖出；`,code` 为 6 位 A 股代码。
- 公开仓库，请不要写入个人隐私信息。
