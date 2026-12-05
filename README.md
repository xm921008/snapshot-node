# snapshot-node（xm921008）

快照采集独立仓（2026-12-05 用户拍板迁移；同日晚 009 小号被 GitHub 封禁，再迁 xm921008）。
原 hz/dz 快照与 relay 同仓共享 20 个并发名额，
relay 一占满采集就被推后；独立仓有独立名额预算，09:30 门闩一到立刻开采。

- `snapshot.yml` — hz 池（CF worker cron 北京 09:30 force 主采 + 12:00 补漏 dispatch）
- `snapshot-dz.yml` — dz 池（同上，PAYLOAD_NS=dz 拉 dz 加密包）
- `bootstrap.py` — USE_PAYLOAD 解包（snapshot.py 在加密包里，本仓只有壳文件）

发令方：hz worker（cron-relay worker.js `dispatchSnap650`/`SNAP650_REPOS`），
dispatch PAT=KV `GH_TOKEN_SNAP`（xm921008 PAT）。等待 relay 结束+去重用的
`GH_API_TOKEN` secret 同为 008 PAT（跨仓只读公开 run）。

Secrets：ASSIGN_PASS（两池同值）/ HZ_NB_PASS / DZ_NB_PASS / PAYLOAD_KEY（=payloadKey 旋转后 hz 值）/ USE_PAYLOAD=true / GH_API_TOKEN。

旧仓 `xm921016/cron-relay` 与 `xm921017/dingzhi` 的 snapshot.yml 保留作手动兜底。
配套代码改动：两仓 snapshot.py 加 `SNAP_WORKFLOW` 环境变量（去重按工作流名查）。
