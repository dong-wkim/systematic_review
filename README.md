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


## Search strategy

```python
import ipywidgets as widgets
from IPython.display import display
from pathlib import Path

def search_strategy(directory = "./data/", filename = "query"):
    directory = Path(f"./data/search_strategies/{directory}")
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
search_strategy("journals", "reviews")
```

## Search

```python
def pubmed(directory, filename):
    import ssl
    import certifi
    import xml.etree.ElementTree as ET
    import pandas as pd
    from Bio import Entrez, Medline
    from pathlib import Path
    import openpyxl
    
    input_directory = Path(f"./data/search_strategies/{directory}")
    input_filepath = input_directory / f"{filename}.txt"
    
    output_directory = Path(f"./data/search/{directory}")
    output_directory.mkdir(parents = True, exist_ok = True)
    csv_filepath = output_directory / f"{filename}.csv"
    xlsx_filepath = output_directory / f"{filename}.xlsx"
    
    query = input_filepath.read_text(encoding = "utf-8")
    
    ssl._create_default_https_context = lambda: ssl.create_default_context(
        cafile=certifi.where()
    )

    Entrez.email = "dkim246@jhmi.edu"
    Entrez.api_key = 'bb1c481d8e167acd16f3616593c18b3aab08'

    handle = Entrez.esearch(db= "pubmed", 
                            term = query, 
                            usehistory = "y", 
                            retmax = 2000,
                            retmode = "xml")

    pmids = Entrez.read(handle)["IdList"]
    handle.close()

    if not pmids:
        return pd.DataFrame()

    pmid_string = ",".join(pmids)

    # ncbi e-summary
    handle = Entrez.esummary(db= "pubmed", 
                             id = pmid_string, 
                             retmode = "xml", 
                             usehistory = "y", 
                             retmax = 2000)

    xml = handle.read()
    handle.close()

    root = ET.fromstring(xml)    
    def xml_parse(docsum):
        record = {}
        record["pmid"] = docsum.find("Id").text

        for item in docsum.findall("Item"):
            key = item.attrib.get("Name")
            if item.attrib.get("Type") == "List":
                record[key] = [sub.text for sub in item.findall("Item") if sub.text]
            else:
                record[key] = item.text
        return record

    records = [xml_parse(doc) for doc in root.findall(".//DocSum")]
    df = pd.DataFrame(records)

    # using e-fetch, the abstracts are pulled

    handle = Entrez.efetch(
        db="pubmed",
        id=pmid_string,
        rettype="medline",
        retmode="text"
    )

    text = list(Medline.parse(handle))

    handle.close()

    abstracts = (
        pd.DataFrame(text)
          .rename(columns={"PMID": "pmid", "AB": "abstract"})
          .loc[:, ["pmid", "abstract"]]
    )
    df = df.merge(abstracts, on = "pmid", how = "left")

    data = df.copy()
    
    df["year"] = df["PubDate"].str.extract(r"(\d{4})")
    
    df = df.rename(columns = {
    	"id" : "id",
    	"pmid" : "pmid",
    	"PubDate" : "date",
    	"EPubDate" : "epubdate",
    	"Source" : "journal_abbr",
    	"AuthorList" : "authors",
    	"LastAuthor" : "last_author",
    	"Title" : "title",
    	"Volume" : "volume",
    	"Issue" : "issue",
    	"Pages" : "pages",
    	"LangList" : "language",
    	"NlmUniqueID" : "nlmuniqueid",
    	"ISSN" : "issn",
    	"ESSN" : "essn",
    	"PubTypeList" : "study_design",
    	"RecordStatus" : "recordstatus",
    	"PubStatus" : "pubstatus",
    	"Articlelds" : "articlelds",
    	"DOI" : "doi",
    	"History" : "history",
    	"References" : "references",
    	"HasAbstract" : "hasabstract",
    	"PmcRefCount" : "pmcrefcount",
    	"FullJournalName" : "journal",
    	"ELocationID" : "elocationid",
    	"SO" : "so",
    	"abstract" : "abstract",
    	"source" : "source",
    	"subgroup" : "subgroup"
    })

    df["id"] = range(1, len(df)+1)

    df["authors"] = df["authors"].astype("string").str.strip("[]").str.replace("'", "", regex = False)
    authors = df["authors"].str.replace(r"([A-Z].*?)\s([A-Z].*?),*", r"\g<1>,", regex = True)
    first_author = authors.str.replace(r"([A-Z].*?)\s([A-Z].*?),*(.*)", r"\g<1>", regex = True)
    number_authors = authors.str.count(",")
    
    study = []

    for authors, n, year in zip(authors, number_authors, df["year"]):
        author_list = [a.strip() for a in authors.split(",")]
        if n == 1:
            study.append(f"{author_list[0]} ({year})")
        elif n == 2:
            study.append(f"{author_list[0]} & {author_list[1]} ({year})")
        else:
            study.append(f"{author_list[0]} et al. ({year})")
    
    df["study"] = study
    
    df = pd.DataFrame({
        "id": df["id"],
        "study": df["study"],
        "pmid": df["pmid"],
        "source": "pubmed",
        "doi": df["doi"],
        "authors": df["authors"],
        "journal": df["journal"],
        "title": df["title"],
        "abstract": df["abstract"],
        "year": df["year"],
        "language": df["language"]
    })

    df["language"] = df["language"].astype("string").str.strip("[]").str.replace("'", "")
    df["url"] = "https://doi.org/" + df["doi"]
    df.to_csv(csv_filepath, encoding = "utf-8", index = False)
    df.to_excel(xlsx_filepath, index = False)
    data.to_csv(f"./data/search/{directory}_original.csv", encoding = "utf-8", index = False)
    return df
```

```python
df = pubmed("journals", "reviews")
```

```python
journals = df["journal"].value_counts()
```

```python
journals.head(10)
```

```python

```
