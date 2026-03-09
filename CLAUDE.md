# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

PharmaWatch is a static web application that queries PubMed to surface clinical trial articles about drug adverse effects. Users input a disease name and a drug/molecule name; the app uses MeSH terms to find relevant PubMed publications and displays results filterable by date range (slider widget). Results are exportable as CSV with columns: PMID, Title, selection sentence (the passage that matched the search criteria).

**Stack** (planned): Static HTML + Tailwind CSS (frontend), PubMed API (data source), MeSH term-based search logic.

## Architecture

The application is conceptually structured as:

1. **Search input** — disease name + drug/molecule name
2. **PubMed API layer** — fetches articles using MeSH terms, filtered to clinical trials mentioning adverse effects
3. **Result processing** — extracts the matching sentence (selection sentence) from each article
4. **UI** — static web page with Tailwind CSS; date-range slider for filtering
5. **Export** — CSV download (PMID, Title, selection sentence)

No backend server is planned; all logic runs client-side or via direct PubMed API calls (NCBI E-utilities).

## PubMed API Notes

- Base URL: `https://eutils.ncbi.nlm.nih.gov/entrez/eutils/`
- Key endpoints: `esearch.fcgi` (search), `efetch.fcgi` (fetch abstracts), `esummary.fcgi` (metadata)
- Use `retmode=json` for JSON responses
- MeSH terms should be combined with `[MeSH Terms]` field tag in queries
- Filter for clinical trials: add `"Clinical Trial"[pt]` to query
- Filter for adverse effects: use MeSH term `"Drug-Related Side Effects and Adverse Reactions"[MeSH]` or `adverse effects[sh]`
