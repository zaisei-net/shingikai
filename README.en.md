# Directory of Government Councils (processed for browsing)

[日本語](README.md)

This repository takes the "Directory of Councils (as of 1 April 2026)" (審議会総覧（令和8年4月1日現在）) published by the Cabinet Bureau of Personnel Affairs, Cabinet Secretariat of Japan, combines the per-council PDFs for its 137 councils into one table, and presents them on a page that can be filtered by ministry and searched in full text. It is not the government's own document: gamishi (the maintainer of this repository) extracted the text from the PDFs and processed it.

- Page: https://zaisei-net.github.io/shingikai/
- Data: `shingikai.csv` (UTF-8 with BOM; one row per council)

## Source

Created by processing "審議会総覧（令和８年４月１日現在）" (Cabinet Secretariat website, https://www.cas.go.jp/jp/gaiyou/jimu/jinjikyoku/satei_01_04_03.html). Content on the Cabinet Secretariat website is used under the Public Data License (Version 1.0) (PDL1.0).

## Coverage

- The 137 councils of the Cabinet Office, the Reconstruction Agency and the eleven ministries (including their external agencies). The number of councils per ministry matches the source.
- The CSV columns are the ministry, the source's thirteen items (name, responsible division, telephone number, website, legal basis, date of establishment, functions, subcommittees, number of members, of which full-time, term, member names, consultations and reports), and the URL of the source PDF.
- The source is dated 1 April 2026, but fields such as the member names carry their own dates for each council (from 29 July 2025 to 23 April 2026). The date of each field is the one noted in that field.

## Errors from text extraction

Because the text was extracted from PDFs, the following errors remain. The exact wording can be checked in the source PDF linked in each row.

- Some non-standard characters were replaced with "□" (eight places in the CSV).
- Some words contain stray spaces or line breaks, and some table cells were split incorrectly.

## How this was made

- gamishi chose the source and the shape of the table.
- The text extraction, the processing and the code of the page were written by Claude Code (Anthropic's AI) following gamishi's instructions.
- It was first built inside zaisei-net/osaka-map in September 2026 and moved to this repository on 18 November 2026. The old location (shingikai.html in osaka-map) now redirects here.

## License

- The code of the page (HTML, CSS, JavaScript) is released under the MIT License; see `LICENSE`.
- The CSV and this README are released under Creative Commons Attribution 4.0 International (CC BY 4.0); see `LICENSE-docs`.
- The content originates from the Cabinet Secretariat, so anyone reusing it must also cite the source above (a condition of PDL1.0).
