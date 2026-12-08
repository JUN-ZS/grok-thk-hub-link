# SHQ_PROCESS · v1.9.0 write 01291

```text
1. read SHQ_CANONICAL + DO_NOT_REPEAT + SHQ_FRAMEWORK
2. pick stick_id from SHQ_STICK.json → PREFLIGHT
3. python3 shq_cli.py run --stick $STICK ...
4. E1→E2→E3→E4 通过后才 E5 elev/hezhong
5. evaluate_gates；无 artifacts 不得 SUCCESS
```

合众金路径：`shq_cli.py hezhong --run-dir $RUN --hd`
语义进化：`shq_cli.py ab ...` 或 `run --stick STICK_SEMANTIC_AB`

## PARTMAP 四角（01329）
见 SHQ_PARTMAP_4CORNER_MAT.md · STICK_PARTMAP_4CORNER_MAT_GUIDED

