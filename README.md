# 资金四象限手机看板

这是从私有资金流项目发布的静态手机快照页面。页面包括资金四象限、行业 TOP10 个股明细，以及基于当日盘中落盘数据生成的全天资金曲线回放。

- 页面地址：https://nguyenvanxuaanson3626-crypto.github.io/fund-flow-dashboard-mobile/
- 静态镜像不是实时服务；数据交易日和生成时间以页面顶部标注为准。
- `index.html` 仅包含已生成的看板快照，不包含服务端、采集脚本或飞书凭证。
- `main` 分支更新 `index.html` 后，GitHub Actions 自动发布 Pages 并向飞书群发送手机看板链接。