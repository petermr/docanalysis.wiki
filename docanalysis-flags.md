## `docanalysis` flags
- `--run_pygetpapers` -> queries EuropePMC via `pygetpapers` `--query` `--hits` needs to be given
- `--query` -> query to `pygetpapers`
- `-hits` -> numbers of papers to download from `pygetpapers`
- `--project_name` -> name of CProject folder (if `pygetpapers` is already run) or 
- `--section` -> section of paper from which you want to extract information (entities and/or key phrases)
- `--dictionary` -> `ami` dictionary containing terms that you will use to narrow down sentences to extract entities from (semi-supervised entity extraction)
- `--entity_extraction` -> extracts specified entities that you choose from a list of entities (CARDINAL, DATE, EVENT, FAC, GPE, LANGUAGE, LAW, LOC, MONEY, NORP, ORDINAL, ORG, PERCENT, PERSON, PRODUCT, QUANTITY, TIME, WORK_OF_ART, GGP, SO, TAXON, CHEBI, GO, CL) 
- `--key_phrase_extraction` -> gives a list of key phrases extracted either from specific sections or sentences for each paper in CProject. 
- `--make_dictionary` -> makes separate dictionaries from key phrases or entities extracted. Merges duplicate entries into one 
--------
#### MIGHT NOT IMPLELEMENT IMMEDIATELY
- `--output_format`-> specify the output format (csv, json), defaults to csv
- `--demo` -> runs a demo entity (GPE and ORG) and key phrase extraction