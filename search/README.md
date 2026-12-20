# Search

```python
from src.search import search 
```

```python
df = search(f"""("anterior cruciate ligament"[mh] OR "anterior cruciate ligament reconstruction"[tiab]) AND
("bone-patellar tendon-bone"[tiab] OR "patellar tendon"[tiab] OR "bptb"[tiab]) AND
("review"[pt] OR "review"[tiab] OR "systematic review"[pt] OR "systematic review"[tiab] OR "meta-analysis"[pt] OR "meta-analysis"[tiab])""")
```
