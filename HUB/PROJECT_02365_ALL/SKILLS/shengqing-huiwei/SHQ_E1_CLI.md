# E1 CLI · 01349

```bash
python3 shq_e1_teach_reinterpret.py init --out $RUN
python3 shq_e1_teach_reinterpret.py freeze-base --src $SRC --out $RUN --require-16x9
python3 shq_e1_teach_reinterpret.py emit-prompts --out $RUN
python3 shq_e1_teach_reinterpret.py gate --out $RUN
```

Or via shq_cli (if wired):

```bash
python3 shq_cli.py e1 -- <args...>
```
