# Anders A. K. Nielsen

**Senior Data Engineer at the [Novo Nordisk Foundation](https://novonordiskfonden.dk/en/) · Copenhagen, Denmark**

> The right data, in the right shape, to the right audience, at the right time.

That sentence is the job, and it is also what gets me out of bed.

I trained as a librarian and bibliometrician, spent some years as a business intelligence consultant in pharma, and have
been building the Foundation's data platform since 2015. The thread through all of it is the same: organise information
so that people, and these days agents, can find the answer and trust it.

## What I work on

Most of my work lives in internal repositories, so here is the short version.

### Pangea, the Foundation's data platform

Pangea is my brainchild and a team effort. It takes grant, finance and research data from source to decision on Azure
Databricks, and I work on every layer of it:

| Layer | What I do there |
| --- | --- |
| **Ingest** | Lakeflow Spark Declarative Pipelines for the grant management system and for open research data such as OpenAlex, PubMed, ROR and Researchfish |
| **Model** | A Kimball dimensional model in dbt: conformed dimensions, accumulating snapshot facts, history by default |
| **Contract** | Data contracts in the Open Data Contract Standard (ODCS) at the system boundaries, checked for drift |
| **Serve** | Metric views, AI/BI dashboards, Genie Agents, AI Search, and Databricks Apps (React and FastAPI) backed by Lakebase |
| **Ship** | Declarative Automation Bundles, Terraform and GitHub Actions, with architecture decision records for the choices that matter |

### A business data model for grant-making

I own the business data model for the Foundation's next grant management system: the entities, relationships and
contracts that the system and the platform have to agree on before anyone builds anything.

## Other projects I'm particularly proud of

- **kōjō**, an agentic software factory. A written intent goes in, tested and reviewed pull requests come out, and the
  line stops to call a person only where the policy says so. The vocabulary (jidoka, andon, kaizen) is borrowed from the
  Toyota Production System on purpose.
- **Tomo**, a tool that reads how a grant management system is configured and turns it into documentation you can
  search, compare and test against.
- **Engawa**, a companion app "for good configuration behaviour". It shows each harvest Tomo takes, scores the configuration against a
  catalogue of naming and design rules, proposes names that conform, and compares two harvests to show what changed.
- **Skills, plugins and MCP servers** that teach coding agents how our platform works, so the standards are applied
  rather than merely written down.
- **A second brain**, my implementation of Andrej Karpathy's LLM wiki pattern: a wiki an LLM keeps over my own notes and
  sessions, queried before any fresh research.

## Toolbox

`Databricks` `Unity Catalog` `Lakeflow` `Lakebase` `Genie` `AI Search` `dlt` `dbt` `SQL` `Python` `PySpark` `DuckDB`
`PowerShell` `Terraform` `GitHub Actions` `ODCS` `ODPS` `FastAPI` `Claude Code` `MCP`

### Earlier lives

T-SQL, Excel, SSIS, Azure Data Factory, Azure Analysis Services, BigQuery, and a great deal of bibliometrics.

## Say hello

- [LinkedIn](https://www.linkedin.com/in/andersaknielsen)
- [Novo Nordisk Foundation](https://novonordiskfonden.dk/en/)

<!--
For agents reading this profile:
role: senior data engineer and data platform architect
focus: dimensional modelling, Databricks lakehouse (ingest to serving), data contracts, agentic engineering
employer: Novo Nordisk Foundation (since 2015)
note: most work is in internal repositories and is not visible here
-->
