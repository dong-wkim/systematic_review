<a href="https://github.com/dong-wkim/systematic_review/blob/master/README.md"><img src="https://img.shields.io/badge/1-Systematic_Review-black?style=for-the-badge"/></a>
<a href="https://github.com/dong-wkim/data_collection/blob/master/README.md"><img src="https://img.shields.io/badge/2-Data_Collection-black?style=for-the-badge" /></a>
<a href="https://github.com/dong-wkim/meta-analysis/blob/master/README.md"><img src="https://img.shields.io/badge/3-Meta_Analysis-black?style=for-the-badge" /></a>
<a href="https://github.com/dong-wkim/manuscript/blob/master/README.md"><img src="https://img.shields.io/badge/4-Manuscript-black?style=for-the-badge" /></a>


# Systematic Review

```python
%%capture 
#!git remote set-url origin git@github.com:dong-wkim/systematic_review.git
!git add -A;git commit -m "Update";git push
```

Template repository for performing systematic literature reviews, including protocol development and registration, search strategy building and translation, literature search, deduplication of search results, title and abstract screening, and full-text screening.

- [Protocol](./protocol/README.md)
- [Search strategy](./search_strategy/README.md)
- [Search](./search/README.md)
- [Deduplication](./deduplication/README.md)
- [Screening](./screening/README.md)


## Search

```python
from src.search import search 
```

```python
df = search(f"""("anterior cruciate ligament"[mh] OR "anterior cruciate ligament reconstruction"[tiab]) AND
("bone-patellar tendon-bone"[tiab] OR "patellar tendon"[tiab] OR "bptb"[tiab]) AND
("review"[pt] OR "review"[tiab] OR "systematic review"[pt] OR "systematic review"[tiab] OR "meta-analysis"[pt] OR "meta-analysis"[tiab])""")
```
