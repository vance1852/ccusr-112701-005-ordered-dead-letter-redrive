# 按商品保序的隔离队列重投与补位

项目使用合成清册和本地端点观察。两份记录彼此独立，各自从相同初始清册开始。记录中的请求可以未获准。来源也可能在之后才报告真实效果。

## 资料

`examples/inventory.json` 保存已知端点和契约。`examples/shift.jsonl` 与 `examples/contrast.jsonl` 每行一个 JSON 对象。`at` 是观察进入值班端的相对秒数，同一秒内维持原顺序。`kind` 标明记录来源。业务生效时间以事件自己的版本、范围和观测为准。

sequence 是商品内顺序，group 决定消费范围。replay_share 是可同时执行的重投数，normal_share 是正常投递最低保有数。terminal=applied 以消费方存下业务结果为证。replace 来自声明的 producer，from_seq 和 event_id 标明旧序号与替代事件。

## 浏览与检查

在仓库根目录使用 Python 3.11 标准库。

```sh
python3 read_sources.py examples/shift.jsonl
python3 read_sources.py examples/contrast.jsonl
python3 -m unittest discover -s tests -v
```

读取工具按原顺序显示观察。结尾的来源完整性检查只涉及清册和记录。`--kind` 可筛选类型。
