# Search

```python
def pubmed(directory, filename):
    import ssl
    import certifi
    import xml.etree.ElementTree as ET
    import pandas as pd
    from Bio import Entrez, Medline
    from pathlib import Path
    input_directory = Path(f"../search_strategy/data/{directory}")
    input_filepath = input_directory / f"{filename}.txt"
    
    output_directory = Path(f"./data/{directory}")
    output_directory.mkdir(parents = True, exist_ok = True)
    output_filepath = output_directory / f"{filename}.csv"
    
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

    df = pd.DataFrame({
        "id": df["id"],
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

    df["authors"] = df["authors"].astype("string").str.strip("[]").str.replace("'", "", regex = False)
    
    df.to_csv(output_filepath, encoding = "utf-8", index = False)
    return df
```

```python
authors = df["authors"].astype("string").str.strip("[]").str.replace("'", "", regex = False)
print(authors)
```

```python
df = pubmed("network_meta-analysis", "query")
df = pubmed("network_meta-analysis", "reviews")
df = pubmed("network_meta-analysis", "rcts")
```
