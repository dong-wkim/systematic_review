## Search strategy

```python
import ipywidgets as widgets
from IPython.display import display
from pathlib import Path

def search_strategy(directory = "./data/", filename = "query"):
    directory = Path(f"./data/{directory}")
    directory.mkdir(parents = True, exist_ok = True)
        
    text = widgets.Textarea(placeholder = "Enter the search strategy", layout = {"height": "100px", "width": "80%"})
    button = widgets.Button(description = "Save")
    output = widgets.Output()
    
    def save(b):
        query = text.value
        filepath = directory / f"{filename}.txt"
        filepath.write_text(query, encoding = "utf-8")

        with output:
            output.clear_output()
        
    button.on_click(save)
    display(text, button, output)
```

```python
search_strategy("network_meta-analysis", "query")
```

```python
bptb = f"""("bone-patellar tendon-bone"[tiab] OR OR "bptb"[tiab])"""
ht = f"""("hamstring tendon"[tiab] OR "semitendinosus"[tiab] OR "gracilis"[tiab])"""
qt = f"""("quadriceps tendon"[tiab] OR "qt"[tiab])"""
plt = f"""("peroneus longus"[tiab] OR "fibularis longus"[tiab])"""
at = f"""("achilles tendon"[tiab])"""
ta = f"""("tibialis anterior"[tiab] OR "tibialis posterior"[tiab])"""

rcts = f"""("Randomized Controlled Trial"[pt] OR "randomized controlled trial"[tiab] OR "randomised controlled trial"[tiab])"""
reviews = f"""("Review"[pt] OR "review"[tiab] OR "Systematic Review"[pt] OR "systematic review"[tiab] OR "Meta-Analysis"[pt] OR "meta-analysis"[tiab])"""

P = f"""(("pediatric"[tiab] OR "paediatric"[tiab] OR "adolescent"[tia) OR ("revision"[tiab] OR "repair"[tiab]))""" 
I = f"""("anterior cruciate ligament"[mh] OR "anterior cruciate ligament"[tiab] OR "anterior cruciate ligament reconstruction"[tiab] OR "acl"[tiab])"""
C = f"""({bptb} OR {ht} OR {qt} OR {plt} OR {at} OR {ta})"""
O = f"""("ikdc"[tiab] OR "lysholm"[tiab] OR "tegner"[tiab] OR (("instrumental laxity"[tiab] OR "kt-1000"[tiab] OR "kt-2000"[tiab] OR "rolimeter"[tiab]) OR "pivot shift"[tiab] OR "lachman"[tiab]) OR ("graft failure"[tiab] OR "graft rupture"[tiab]))"""
S = f"{rcts} NOT {reviews}"


```

```python
query = f"{I} AND {C}"
reviews = f"{I} AND {C} AND {reviews}"
rcts = f"{I} AND {C} AND {rcts}"
print(reviews)
```

```python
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
