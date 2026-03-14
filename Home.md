# Design Doc
---
## Overview
Data organization is essential in research fields where large volumes of information are collected simultaneously. In evolutionary biology, datasets often include extensive metadata associated with biological samples, which must be stored and organized effectively to enable meaningful analyses. Spreadsheets are commonly used to manage these data; however, as datasets grow larger, they can become difficult to read, manage, and interpret. Structured databases provide a more efficient alternative. SQL (Structured Query Language) allows researchers to create databases composed of interconnected tables, enabling users to retrieve and filter information using queries. For example, a researcher could quickly identify all samples associated with a specific species or determine which specimens have undergone DNA extraction. While SQL queries are often straightforward to write, some databases also include graphical user interfaces (GUIs) that allow users to perform searches using buttons or dropdown menus rather than manually writing commands.

Dr. Tauana Cunha's work involves sequencing the genomes of marine invertebrates, particularly gastropods. Genomic analysis allows the construction of phylogenies which can reveal evolutionary relationships, divergence times, and historical dispersal routes (Cunha et al., 2019). The wide geographic distribution of gastropods and Dr. Cunha's focus on studying biodiversity results in a large sample collection spanning wide global and taxonomic distributions. These large datasets include metadata such as location data, taxonomic classifications, and genomic libraries. Therefore, it is critical to consolidate this information into a single, queryable database to maintain organization and accessibility across research applications.

Developing a structured database also improves the long-term management and usability of research data. By organizing information into clearly defined tables with standardized fields, databases reduce redundancy and ensure that metadata are stored consistently across projects. This structure makes it easier for researchers to track samples, maintain accurate records, and retrieve information when needed. In addition, a well designed database facilitates collaboration within and between laboratories, as standardized data formats allow information to be shared and interpreted more easily. Ultimately, improving data organization and accessibility supports more efficient research workflows and helps ensure that valuable biological data remain usable for future analyses.

### References
Cunha, T. J., Lemer, S., Bouchet, P., Kano, Y., & Giribet, G. (2019). Putting keyhole limpets on the map: Phylogeny and biogeography of the globally distributed marine family Fissurellidae (Vetigastropoda, Mollusca). _Molecular Phylogenetics and Evolution_, 135, 249–269. https://doi.org/10.1016/j.ympev.2019.02.008

## Context
The Cunha lab collects marine invertebrate samples across multiple field expeditions, generating large volumes of associated metadata, stored across multiple spreadsheets with inconsistent formatting. This project aims to address these issues by consolidating sample data into a structured SQL based database, improving the organization, accessibility, and long term management of research metadata.

## Goals
* Build a backend database using SQLite to store and organize specimen, event, and genome data from the Panama and La Palma datasets.
* The database should support queries by taxonomic level, voucher IDs, geographic information, dates, and keyword searches without error.
* Create formal, detailed documentation explaining how to write queries and how to add new samples to the existing database, allowing laboratory members of varying experience levels to maintain and use the database efficiently.
* If time allows, develop a graphical user interface (GUI) to improve accessibility and simplify database maintenance without writing SQL directly

## Proposed Solution
### Data Cleaning
1. Organize the Panama and La Palma into structured tables and clean the data by removing unnecessary information, renaming/standardizing columns to match desired structure, and adding new columns with additional metadata.
2. Documentation will specify the new formatting scheme and naming conventions for reference and to ensure the correct formatting of future datasets.

### Creating Database
The cleaned tables will be uploaded into a SQL database, beginning with the Panama dataset, which is the most complete dataset and closest to the preferred final format.
Tables will be linked to each other via unique identifiers, such as EventCode and specimen ID. This will allow a user to access any corresponding data that relates to their query (e.g. a user can search for all specimens from Panama and access their corresponding DNA extraction data).

The four tables will include:

**Event Data:** Data related to each collection event (a field expedition at a particular site on a particular date is considered one event) such as geographic information and collection date, with each entry's unique identifier being their EventCode.

**Specimen Data:** Data related to individual specimens, such as taxonomic classification, voucher ID, and related museum. Entries will contain a unique specimen ID, and will be linked to Event Data via an associated EventCode.

**DNA Extraction Data:** Data related to lab processing of samples, such as extraction date, storage location within the lab, and preservation medium. Entries will be linked via inclusion of their related specimen ID.

The database will be tested with example queries. After finalizing the database with the Panama dataset, the La Palma data will be added to build upon the preestablished format and allow further testing.
If time allows, more datasets will be incorporated into the database.

![Proposed Solution](https://github.com/user-attachments/assets/c5f235e8-cd1d-4dee-8bd0-d9ec4078f606)
### Workflow
![Workflow](https://github.com/user-attachments/assets/ebf5eff2-dff0-4e8d-9534-1d3530b5ec57)
## Milestones
| Week | Sofia | Skye | Grace |
|------|-------|------|-------|
| March 9 | Learn basic SQL- what is it and how it works. Meet with Dr. Cunha. Work on the slides and include references | Learn basic SQL- what is it and how it works. Meet with Dr. Cunha. Work on markdown of design doc | Learn basic SQL- what is it and how it works. Meet with Dr. Cunha. Work on 2nd and 3rd paragraphs of overview + slides |
| March 16 | Independent work on developing a database. Cleaning on Panama dataset | Independent work on developing a database. Cleaning on Panama dataset | Independent work on developing a database. Cleaning on Panama dataset |
| March 23 | Compare databases and combine based on preferences | Compare databases and combine based on preferences | Compare databases and combine based on preferences |
| March 30 | Data cleaning on additional La Palma for testing | Data cleaning on additional La Palma for testing | Data cleaning on additional La Palma for testing |
| April 6 | Plan to have backend database done! | Plan to have backend database done! | Plan to have backend database done! |
| April 13 | Focus on adding additional dataset | Focus on building GUI | Focus on writing documentation + helping with GUI/datasets |
| April 20 | Focus on adding additional dataset. Make final slides. Write application note | Focus on building GUI. Make final slides. Write application note | Focus on writing documentation + helping with GUI/datasets. Make final slides. Write application note |
| May 1 | Due date + presentation | Due date + presentation | Due date + presentation |