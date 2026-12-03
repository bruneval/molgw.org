# molgw.org

This is the markdown source files for the molgw.org website

## Generating the HTML files 

Generate the html files with

```sh
python build_site.py
```

Sources files are located in `docs/`.
Generated html files are located in `site/`.


## AGENTS guidelines

- AGENT should not create new branches, always stay in master
- AGENT should not commit or push without explicit approval
- AGENT should not state its name in the commit message
- Commit message should be one-line long
- AGENT should not edit any file in `site/` since they are generated from markdown files in `docs/`
- AGENT should ask for approval before modifying a markdown file

