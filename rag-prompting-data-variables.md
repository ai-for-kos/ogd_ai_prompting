# How to Use AI to Identify Needed Variables

Determining which datasets, years, and variables needed for answering any given question requires referencing the documentation. Approaches to make it more user-friendly can involve asking a Large Language Model (LLM) to distill the dataset, variables, and what will work in relation to your question. [Retrieval Augmented Generation (RAG)](https://www.ibm.com/think/topics/retrieval-augmented-generation) is a method that directs the LLM to reference specific documents; this has the benefit of returning more up-to-date and relevant information, and reducing hallucinations. RAG can be used in an LLM chat interface using a prompt such as:

> Using the documentation on and linked through the official census.gov site, especially <https://www.census.gov/data/developers/data-sets.html#accordion-a8ec3eb6f0-item-e2df35399d>, related to the American Community Survey, identify the relevant tables and variables related to children living in households. Give a summary that includes the variable name, tables it is used in, a summary of each, the years to which the preceding information applies, and the link to where this information is found.

The output may not include exactly what you want, but the minimum returned will likely look like (this is just an excerpt from Microsoft Copilot):

> **1. Core tables and variables**
> 
> The following are particularly relevant to identifying children living in households.
> 
> | ACS table | Variable | Description | Unit |
> |----|----|----|----|
> | **B09001** | `B09001_001E` | Total population under 18 years | Children |
> | B09001 | `B09001_002E` | Population under 18 living in households | Children |
> | B09001 | `B09001_003E` | Children under 3 living in households | Children |
> |... | ... | ... | ... |
> |**B09002**| `B09002_001E` | Total own children under 18 | Children |
> | B09002 | `B09002_002E` | Own children under 18 in married-couple families | Children |
> | **B11003** | `B11003_001E` | Total families | Families |
> | ... | ... | ... | ... |
>
> These identifiers and descriptions are documented in the Census Bureau's 2024 ACS 5-year API variable groups <https://api.census.gov/data/2024/acs/acs5/groups/B09001.html>
> 
> **Important**: This is a selection of relevant variables, not an exhaustive inventory of every child-related ACS variable.
>
> **2. Table descriptions and applications**
> 
> **B09001: Population Under 18 Years by Age**
> 
> Purpose: Counts children by age, distinguishing children living in households from those living in group quarters.
> 
> This is particularly useful when you need to:
> 
> - Calculate the number of children living in households.
> - Examine the age distribution of children.
> - Compare child populations across geographic areas.
> - 
> **Recommended variable:** `B09001_002E`
>   
> This provides the total number of people under 18 living in households, regardless of their relationship to the householder.
> 
> [Official B09001 variable documentation.](https://api.census.gov/data/2024/acs/acs5/groups/B09001.html)

The LLM will likely point you to **additional relevant variables** in ACS Subject Tables, **years covered**, and caveats about the availability of variables depending on the dataset vintage. It will also likely provide an example REST API request. Take these with a grain of salt, most LLMs do not respect the restrictions related to the number of variables that can be queried at a time, unless instructed to do so.

Remember that Large Language Models (LLMs) are not a true information retrieval system; you will need to verify what the LLM provides. If it does not supply links to sources, keep asking:

> Please include where you sourced this information.

RAG should guide the system for where to look, but an LLM, especially if you are signed into an account, will include context from past prompting sessions unless otherwise instructed.
