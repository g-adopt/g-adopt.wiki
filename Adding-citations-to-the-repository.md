# Updating citation info on the G-ADOPT repository
Github has a feature to automatically provide a software citation if there is a citation file in the repository (for more info see here: https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-citation-files). 

## Making a new G-ADOPT release
When making a new G-ADOPT version release this should create a Zenodo repo with this permanent link (https://zenodo.org/doi/10.5281/zenodo.5644391). There is a helper script get_software_citation.py which creates a CITATION.cff file based on the latest Zenodo release. 

After pushing the updated citation file to a new branch, copy the APA and Bibtex snippets to the Readme file.  Currently (10th July 2024) we suggest that users of G-ADOPT should cite the software citation along with Davies et al. 2022 and Ghelickhkan et al. 2024, though this may change in the future. 

# Updating citation info on the website
There are two locations that need to be updated to get citations to appear on the [publications](https://gadopt.org/publications/) page. 
* Update the all.bib file on [BibBase](https://bibbase.org/) (user: wscott password: G@d0pt!). This should automatically render in the section 'Journal papers and conference proceedings about G-ADOPT' with the intention this is for any papers related to the wider project. 
* Edit gadopt.bib on the website repo (https://github.com/g-adopt/g-adopt.github.io). Ideally this should have the same information as the readme file on the github repository (i.e. the up to date software citation, Davies et al. 2022 and Ghelickhkan et al. 2024 - see above!)