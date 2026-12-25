# Profile update guide

The public profile is rendered from `README.md`. Every Monday a workflow refreshes two parts of it: the list of journals (from the public ORCID record) and the accepted articles (from `data/accepted_publications.json`).

## Add an accepted article

Open `data/accepted_publications.json` and add one object:

```json
{
  "authors": "**Hassan, M.**, Coauthor, A., & Coauthor, B.",
  "year": 2026,
  "title": "Article title",
  "journal": "Journal Name",
  "doi": "10.xxxx/example"
}
```

Leave `doi` empty until one is assigned. The workflow rebuilds the list after the commit.

## Add a published article

In `README.md`, find the comment `Add newly selected published articles immediately below this comment.` and add one line under it. Every line starts with `1.` and GitHub numbers the list by itself.

```markdown
1. **Hassan, M.**, Coauthor, A., & Coauthor, B. (YEAR). *Article title*. **Journal Name**, volume, pages. [DOI](https://doi.org/DOI-HERE)
```

Keep only selected work here. Google Scholar holds the full record. For an immediate refresh of the journal list, use `Run workflow` in the Actions tab.

## Change the numbers

The numbers are plain text in `assets/stats-light.svg` and `assets/stats-dark.svg`. Edit the same number in both files.

## Add a repository

Add one line to the right group under **Open courses** or **All repositories by topic**.

## Research highlights

The tiles are in `assets/figures/` (900 x 760 px). Each tile links to the full figure on the personal website. To change one, replace the tile file and its link in `README.md`.

## Graphics

Each graphic has a light and a dark version, for example `assets/banner-light.svg` and `assets/banner-dark.svg`. Replace both files and keep the same names.

## Before publishing

- Check every DOI and repository link.
- Preview the light and dark themes.
- Do not upload a CV with phone numbers or the contact details of referees.
