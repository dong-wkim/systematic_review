## Search strategy

```python
import ipywidgets as widgets
from IPython.display import display

text = widgets.Textarea(placeholder = "Enter the search strategy", layout = {"height": "100px", "width": "80%"})


button = widgets.Button(description = "Save")

def save(b):
    query = text.value
    with open("./search_strategy.txt", "w") as f:
        f.write(query)

button.on_click(save)
display(text, button)
```

```python
import pandas as pd

population = f"""(("pediatric"[tiab] OR "paediatric"[tiab] OR "adolescent"[tia) OR ("revision"[tiab] OR "repair"[tiab]))"""
acl = f"""("anterior cruciate ligament"[mh] OR "anterior cruciate ligament"[tiab] OR "anterior cruciate ligament reconstruction"[tiab] OR "acl"[tiab])"""
rct = f"""("randomized controlled trial"[pt] OR "randomized controlled trial"[tiab] OR "randomised controlled trial"[tiab])"""
reviews = f"""("review"[pt] OR "review"[tiab] OR "systematic review"[pt] OR "systematic review"[tiab] OR "meta-analysis"[pt] OR "meta-analysis"[tiab])"""
study_design = " NOT ".join([rct, reviews])
outcomes = f"""("ikdc"[tiab] OR "lysholm"[tiab] OR "tegner"[tiab] OR (("instrumental laxity"[tiab] OR "kt-1000"[tiab] OR "kt-2000"[tiab] OR "rolimeter"[tiab]) OR "pivot shift"[tiab] OR "lachman"[tiab]) OR ("graft failure"[tiab] OR "graft rupture"[tiab]))"""

bptb = f"""("bone-patellar tendon-bone"[tiab] OR "bone patellar tendon bone"[tiab] OR "patellar tendon"[tiab] OR "bptb"[tiab])"""
ht = f"""("hamstring"[tiab] OR "hamstring tendon"[tiab] OR "semitendinosus"[tiab] OR "gracilis"[tiab])"""
qt = f"""("quadriceps"[tiab] OR "quadriceps tendon"[tiab] OR "qt"[tiab])"""
plt = f"""("peroneus"[tiab] OR "peroneus longus"[tiab] OR "fibularis longus"[tiab])"""
at = f"""("achilles"[tiab] OR "achilles tendon"[tiab])"""
ta = f"""("tibialis"[tiab] OR "tibialis anterior"[tiab] OR "tibialis posterior"[tiab])"""

comparators = f"""{bptb} OR {ht} OR {qt} OR {plt} OR {at} OR {ta}"""

df = pd.DataFrame({
    " ": ["P", "I", "C", "O", "S"], #"", "", ""],
    "Categories": ["Population", "Intervention", "Comparators", "Outcomes", "Study Design"], #"PubMed", "Embase", "Web of Science"],
    "Patellar": [f"NOT {population}", f"{acl}", f"{bptb}", f"{outcomes}", f"{study_design}"], #f"{pm_bptb}", f"{em_bptb}", f"{wos_bptb}"],
    "Hamstring": [f"NOT {population}", f"{acl}", f"{ht}", f"{outcomes}", f"{study_design}"], #f"{pm_ht}", f"{em_ht}", f"{wos_ht}"],
    "Quadriceps": [f"NOT {population}", f"{acl}", f"{qt}", f"{outcomes}", f"{study_design}"], #f"{pm_qt}", f"{em_qt}", f"{wos_qt}"],
    "Peroneus": [f"NOT {population}", f"{acl}", f"{plt}", f"{outcomes}", f"{study_design}"], #f"{pm_plt}", f"{em_plt}", f"{wos_plt}"],
    "Achilles": [f"NOT {population}", f"{acl}", f"{at}", f"{outcomes}", f"{study_design}"], #f"{pm_at}", f"{em_at}", f"{wos_at}"],
    "Tibialis": [f"NOT {population}", f"{acl}", f"{ta}", f"{outcomes}", f"{study_design}"], # f"{pm_ta}", f"{em_ta}", f"{wos_ta}"],
})

df.to_csv("../data/search_strategies.csv", encoding = "utf-8")
from IPython.display import Markdown, display
display(Markdown(df.to_markdown(index = False)))
```

```python

```
