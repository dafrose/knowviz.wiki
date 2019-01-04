# Roadmap for 0.2.0

- first stable version of `jupyter notebook`-based interface using `ipywidgets` (see [issue #1](https://github.com/dafrose/knowviz/issues/1) )

# 0.1.0

- first stable version of document-based database with YAML files (see [issue #2](https://github.com/dafrose/knowviz/issues/2) )
- distinction between _keywords_ and _relations_. Keywords are independent information carrying entities and relations are pieces of information that link keywords. 
- keyword information can be stored in any file format. Relation information must be stored in text-based files, because `pyparsing` is used to search for text references to known keywords. 
- all meta information is stored in YAML (1.2) files. They are parsed using `ruamel.yaml`. 
- index files are created automatically from files in the file structure. 
- keywords get independent .yml files that reference corresponding files and keyword synonyms. In fact, keywords may be defined using these .yml files without any additional file present. In the future, it might also be possible to store additional information in these keyword .yml files. 
- since all metadata is stored in .yml files, the actual database can be fully tracked (and synced) using `git`. 

# 0.0.1

- initial package version