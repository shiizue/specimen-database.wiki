# Design Doc
---
## Overview
Data organization is essential in research fields where large volumes of information are collected simultaneously. In evolutionary biology, datasets often include extensive metadata associated with biological samples, which must be stored and organized effectively to enable meaningful analyses. Spreadsheets are commonly used to manage these data; however, as datasets grow larger, they can become difficult to read, manage, and interpret. Structured databases provide a more efficient alternative. SQL (Structured Query Language) allows researchers to create databases composed of interconnected tables, enabling users to retrieve and filter information using queries. For example, a researcher could quickly identify all samples associated with a specific species or determine which specimens have undergone DNA extraction. While SQL queries are often straightforward to write, some databases also include graphical user interfaces (GUIs) that allow users to perform searches using buttons or dropdown menus rather than manually writing commands.

In many laboratories, individual collectors or researchers initially store specimen information in separate spreadsheets containing the data required for their specific studies. However, the large amount of data and metadata generated during sample collection and processing can make these spreadsheets cluttered and difficult to maintain. In this project, we aim to consolidate multiple spreadsheets containing information about invertebrate species samples into a single, consistently formatted SQL based database. Organizing the data in this way will make it easier to access, query, and update information as new samples are collected. Additionally, documentation (and potentially a GUI) will allow researchers with varying levels of coding experience to use the database effectively, ensuring that the system can be widely adopted within the lab.

Developing a structured database also improves the long-term management and usability of research data. By organizing information into clearly defined tables with standardized fields, databases reduce redundancy and ensure that metadata are stored consistently across projects. This structure makes it easier for researchers to track samples, maintain accurate records, and retrieve information when needed. In addition, a well designed database facilitates collaboration within and between laboratories, as standardized data formats allow information to be shared and interpreted more easily. Ultimately, improving data organization and accessibility supports more efficient research workflows and helps ensure that valuable biological data remain usable for future analyses.

## Context
As biological specimens are collected, large volumes of associated metadata are generated, and when these data are stored across multiple unorganized spreadsheets, important information can become difficult to access or may be lost. This project aims to address this issue by consolidating specimen data into a structured SQL based database, improving the organization, accessibility, and long term management of research metadata.

## Goals
Build a backend database using SQL to store and organize specimen data
Write detailed documentation so laboratory members can maintain and update the database 
Test and refine the database using the provided files
If time allows, develop a graphical user interface (GUI) to improve accessibility and simplify database maintenance 
## Proposed Solution
Organize the raw datasets into structured tables and clean the data by removing unnecessary information 
Standardize column names using SQL and/or Python to ensure consistency across datasets
Load the cleaned tables into a SQL database, beginning with the Panama dataset, which is closest to the preferred final format for standardized column names 
Establish connections between tables by linking unique identifiers to build the overall rational database structure
Add La Palma dataset to the database after cleaning and standardizing its columns to match the established format
Refine the database and run test queries to ensure the structure works correctly and allows efficient data search
Create documentation explaining how to write queries and how to add new samples to the existing database
Write formal documentation so laboratory members can maintain and use the database efficiently 
If time allows, design a graphical user interface (GUI) to improve accessibility
If time allows, incorporate more datasets into the database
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