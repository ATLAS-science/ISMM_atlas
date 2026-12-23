# ISMM (IWMM) Authors Atlas

**Open the atlas: https://atlas-science.github.io/ISMM_atlas/**

A map of the people of **ISMM (IWMM), the ACM SIGPLAN International Symposium on Memory Management**: a meeting on memory management: how a program gets memory, and how the memory that nobody needs any more is given back.

- Every circle is a person who took part in ISMM (IWMM).
- A line joins two people who wrote a paper together; a thicker line means more joint papers.

Click a circle to see what the person did at ISMM (IWMM).
Type a name or a word of a title in the search box.

## Where it was held

ISMM (IWMM) has its own organizers. It began as the International Workshop on Memory Management (IWMM), which met alone in 1992 and 1995. It then met with OOPSLA, a conference on object-oriented programming, or with PLDI; since 2008 it always meets with PLDI.

| Host | Conference | Years in this atlas |
|---|---|---|
| OOPSLA | The ACM SIGPLAN Conference on Object-Oriented Programming, Systems, Languages, and Applications | 1998, 2000, 2004, 2007 |
| PLDI | The ACM SIGPLAN Conference on Programming Language Design and Implementation | 2002, 2006, 2008, 2009, 2010, 2011, 2012, 2013, 2014, 2015, 2016, 2017, 2018, 2019, 2020, 2021, 2022, 2023, 2024, 2025, 2026 |
| none | held on its own | 1992, 1995 |

## Where the data come from

- The papers and the names of the chairs come from dblp (https://dblp.org/db/conf/iwmm/). Each file in `data/programs/` names its source.
- The people are matched with [dblp](https://dblp.org/), which gives every author an id of their own. A name that
  fits no single person in dblp is written as printed.
- **Not complete yet**: the keynotes of most years.

## Files

| File | What it is |
|---|---|
| `data/sources/editions.tsv` | one row per edition: year, own number, host, dates, place, page |
| `data/sources/items.tsv` | one row per paper or talk: year, kind, title, people (with their dblp ids), source |
| `data/programs/*.txt` | the programme of each year, written by `tools/import_items.py` |
| `data/workshops.yaml` | the list of editions, written by `tools/import_items.py` |
| `data/people.yaml` | our own decisions about people, and the dblp ids |
| `docs/` | the web page (GitHub Pages) |

Build: `python3 tools/import_items.py && python3 tools/check_atlas.py && python3 tools/build_atlas.py`.
The tools and the page are the same in every conference atlas: see [CONFERENCE-ATLAS.md](CONFERENCE-ATLAS.md).

Corrections are welcome: use the button "Suggestions & corrections" on the atlas page.
