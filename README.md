# AMASA_PRO: Netflix Titles Analysis (Project 1)

Course group **Sec-Project1**. Project 1 of the Data Analysis track.

This repository holds a full analysis of the Netflix titles catalogue: a cleaned and formula-driven Excel workbook, a one-page dashboard built in Power BI Desktop, the source dataset, and the documentation the team needs to keep working on it.

The goal of the project was to take a raw, messy export and show the same dataset at three levels: the untouched source, a cleaned and calculated version, and a visual summary that answers the obvious questions (how much content, what kind, from where, how long, and when it was added).

---

## Table of contents

- [Dataset](#dataset)
- [Repository structure](#repository-structure)
- [The Excel workbook, sheet by sheet](#the-excel-workbook-sheet-by-sheet)
- [The dashboard](#the-dashboard)
- [Run it locally](#run-it-locally)
- [Team workflow](#team-workflow)
- [ملخص بالعربية](#ملخص-بالعربية)

---

## Dataset

| Item | Value |
| --- | --- |
| File | `data/netflix_titles.csv` |
| Source | [Netflix Movies and TV Shows](https://www.kaggle.com/datasets/shivamb/netflix-shows) on Kaggle, published by Shivam Bansal |
| Rows | 8,807 titles |
| Columns | 12 |
| Coverage | Titles released 1925 to 2021, added to the catalogue 2008 to 2021 |

The 12 columns are `show_id`, `type`, `title`, `director`, `cast`, `country`, `date_added`, `release_year`, `rating`, `duration`, `listed_in` and `description`.

The file is the dataset as downloaded, with its original problems kept on purpose: 2,634 titles with no director, 831 with no country, 825 with no cast, 10 with no `date_added`, and 3 rows where a runtime (`74 min`, `84 min`, `66 min`) was typed into the `rating` column instead of `duration`. Fixing those is the job of the `Clean Data` sheet, so the raw file stays raw and the cleaning stays visible and auditable.

`data/netflix_titles.csv` is exported from the workbook's **Raw Data** sheet with the header row intact, so the CSV and the workbook can be compared row for row.

---

## Repository structure

```
AMASA_PRO/
├── README.md                     This file
├── .gitignore                    Files Git must never track
├── data/
│   ├── netflix_titles.csv        The dataset, 8,807 rows, 12 columns
│   └── Netflix_Titles_Excel.xlsx The analysis workbook (9 sheets)
├── dashboard/
│   └── Netflix_Dashboard.pdf     One-page dashboard, 6 charts (Power BI Desktop export)
└── docs/
    ├── git-workflow.md           The exact Git commands for this project
    └── teams-submission.md       The two Teams messages for the TA
```

`data/` and `dashboard/` are the deliverables. `docs/` is the team's operating manual: how we use Git, and what we sent the TA.

---

## The Excel workbook, sheet by sheet

`data/Netflix_Titles_Excel.xlsx` has nine sheets. They are meant to be read in this order.

| # | Sheet | What it does |
| --- | --- | --- |
| 1 | **Read me** | The index. Lists every sheet and what it holds, plus the notes on how the formulas behave. Start here. |
| 2 | **Raw Data** | The source file exactly as downloaded: 8,807 titles and 12 columns, with the original blank cells, untrimmed spaces and the 3 rows where a runtime sits in the rating column. Nothing on this sheet is edited. |
| 3 | **Clean Data** | One row per title, cleaned with live formulas instead of hand typing: `TRIM` on the text columns, `IF` to replace blanks with `(not listed)`, `IF` to strip the runtime out of the rating column, `LEFT`/`FIND`/`VALUE` to split the duration into minutes or seasons, `RIGHT`/`VALUE` to pull the year out of `date_added`, and `IF` again to bucket movie length into bands. 14 columns, 8,807 rows. |
| 4 | **Country Split** | The comma-separated `country` list broken into `Country 1`, `Country 2` and `Country 3`, which is the result Excel's Split Text to Columns gives, kept as a sheet so it can be sorted and counted. |
| 5 | **Genre Split** | The same treatment for `listed_in`, broken into `Genre 1`, `Genre 2` and `Genre 3` on its own sheet. |
| 6 | **Calculations** | The summary measures: `COUNTA`, `SUM`, `AVERAGE`, `MEDIAN`, `MAX`, `MIN` and `COUNTIF` over the cleaned columns. Catalogue size, movies versus TV shows, total and average movie minutes, seasons, and the earliest and latest release year. Each row shows the value and the formula behind it. |
| 7 | **Functions** | A worked example of every Excel function the course covers, each with the live formula and its result: `IF`, `SUMIFS`, `COUNTIFS`, `UNIQUE`, `LEFT`, `RIGHT`, `VLOOKUP` and `XLOOKUP`. It also shows `XLOOKUP` returning a "not found" fallback instead of an error. |
| 8 | **Pivot Summary** | What a PivotTable shows, written out as fixed values so it reads correctly without refreshing: titles added per year, top 10 countries by titles with their share, top 10 genres, and average and median movie length by decade. |
| 9 | **PivotTable** | A real, editable PivotTable on `Clean Data`: Type in Rows, Year added in Columns, Count of Show ID in Values. Drag a field or use Data > Refresh All to change it. |

Every value in `Clean Data`, `Calculations` and `Functions` is a formula, not a pasted number. Change a cell in `Raw Data` and the rest of the workbook recalculates.

A note on versions: `UNIQUE`, `XLOOKUP` and `TEXTJOIN` need Excel 2021 or Microsoft 365. In Excel 2019 or LibreOffice, the `UNIQUE` count on the **Functions** sheet shows 1 instead of 14. The formulas are correct; the function just is not there. The **Pivot Summary** and **PivotTable** sheets are unaffected.

---

## The dashboard

`dashboard/Netflix_Dashboard.pdf` is a one-page report built in **Power BI Desktop**, exported to PDF. It answers six questions on a single screen:

1. **Total titles**: 8,807 in the catalogue.
2. **Movies vs TV shows**: 6,131 movies (69.62%) against 2,676 TV shows (30.38%).
3. **Titles by rating**: 14 ratings, led by TV-MA, TV-14 and TV-PG.
4. **Top 10 genres**: International Movies (2,752) and Dramas (2,427) at the top, then Comedies (1,674), International TV Shows (1,351) and Documentaries (869).
5. **Titles by release year**: a clear ramp from the 1920s to a peak around 2019, then a dip in 2020 and 2021.
6. **Top 10 countries**: United States (3,690, 41.9% of all titles), India (1,046), United Kingdom (806), Canada, France, Japan, Spain, South Korea, Germany, Mexico.

The dashboard reads from the cleaned data, so its numbers match the `Pivot Summary` sheet. If a number in the deck and a number in the workbook ever disagree, the workbook wins and the dashboard gets refreshed.

---

## Run it locally

You do not need to write code to open this project. You need two things: a spreadsheet program and, if you want to edit the dashboard rather than just read it, Power BI Desktop.

### 1. Get the files

```bash
git clone https://github.com/yasserashraf797-cell/AMASA_PRO.git
cd AMASA_PRO
```

If you have never used Git, the folder can also be downloaded as a ZIP from the green **Code** button on GitHub and unzipped anywhere.

### 2. Open the workbook

1. Install Microsoft Excel (2016 or later; 2021 or Microsoft 365 recommended, so `UNIQUE` and `XLOOKUP` work) or LibreOffice Calc (free).
2. Open `data/Netflix_Titles_Excel.xlsx`.
3. If Excel shows a yellow **Protected View** bar, click **Enable Editing**. Formulas and the PivotTable will not refresh until you do.
4. Click **Read me** first, then work left to right through the sheets.
5. To see the formulas recalculate, edit any cell on **Raw Data**, then press `F9` or `Ctrl+Alt+F9`. The PivotTable sheet needs **Data > Refresh All**.

There are no add-ins, macros or external data connections. The workbook opens and works offline.

### 3. Open the dashboard

**Just to read it:** open `dashboard/Netflix_Dashboard.pdf` in any PDF reader. That is the submitted version.

**To edit it:** the PDF is an export, so the editable version needs Power BI Desktop.

1. Install **Power BI Desktop** from the Microsoft Store or [powerbi.microsoft.com/desktop](https://powerbi.microsoft.com/desktop/). It is free and Windows only.
2. Open Power BI Desktop and sign in with any Microsoft account (a free one is fine). Signing in is only needed to save and publish; the report opens without it.
3. If you were given the `.pbix` source file, open it with **File > Open report**. If you only have the PDF, the report has to be rebuilt: **Get data > Text/CSV** and point it at `data/netflix_titles.csv`, then recreate the six visuals listed above.
4. To export the PDF again: **File > Export > Export to PDF**.

### 4. Optional: work with the CSV in Python

Not required for the submission, but useful if you want to redo the analysis in code.

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install pandas openpyxl
```

```python
import pandas as pd

df = pd.read_csv("data/netflix_titles.csv")
print(df.shape)                  # (8807, 12)
print(df["type"].value_counts()) # Movie 6131, TV Show 2676
```

### 5. Environment variables

The project needs none. There are no API keys, database passwords or service tokens, so there is no `.env` file to create and nothing to configure before running it. If a later stage adds a database or an API, the values go in a local `.env` file, which is already listed in `.gitignore` so it can never be committed.

---

## Team workflow

We follow the model from the TA's Git session, and we follow it from day one.

**Branches**

| Branch | Purpose |
| --- | --- |
| `main` | Stable, tested, demo-ready code. This is what we would show the supervisor at any moment. |
| `feature/<task>` | One branch per task, named after the task, e.g. `feature/clean-data-sheet`, `feature/dashboard-layout`, `feature/readme-and-docs`. |

**Never commit directly to `main`.** Every change starts on a feature branch and comes back through a pull request that another team member reviews before merging.

**The loop**

```bash
git pull origin main                      # 1. sync
git checkout -b feature/clean-data-sheet  # 2. branch
# ...do the work...
git add .
git commit -m "feat: add TRIM and IF cleaning formulas to Clean Data"
git push origin feature/clean-data-sheet  # 4. push
```

5. Open a pull request on GitHub from the branch into `main`.
6. A teammate reviews it, approves, and merges.

**Commit messages** follow `type: short description`, in the imperative, lowercase after the colon:

| Type | Use it for | Example |
| --- | --- | --- |
| `feat` | New content or a new sheet | `feat: add country split sheet` |
| `fix` | Correcting something wrong | `fix: strip runtime from rating column` |
| `docs` | README, docs, comments | `docs: explain pivot refresh steps` |
| `style` | Formatting only | `style: widen columns on Clean Data` |
| `chore` | Setup, housekeeping | `chore: add gitignore for Excel lock files` |

One commit per logical change, not one per day. `update` on its own is not a commit message.

**Issues and Projects.** Every task exists as an issue first. The issues live on a GitHub Project board with three columns: **To Do**, **In Progress**, **Done**. A branch name references its issue number where possible, and the pull request closes the issue on merge.

The full command sequence, including the errors we hit and how we fixed them, is in [`docs/git-workflow.md`](docs/git-workflow.md).

---

## What is not in this repository yet

The workbook's **Read me** sheet mentions a MySQL import script (`sql/setup.sql`) and the Power BI source file (`Netflix-Dashboard.pbix`). Neither is part of this submission: the dashboard is included as the exported PDF only. Both are tracked as follow-up work.

---

## ملخص بالعربية

هذا المشروع هو المشروع الأول لمادة تحليل البيانات، لمجموعة **Sec-Project1**، وموضوعه تحليل بيانات عناوين نتفليكس.

**البيانات:** ملف `netflix_titles.csv` المأخوذ من Kaggle، ويحتوي على 8,807 عنوان و12 عمود، من أفلام ومسلسلات صدرت بين عامي 1925 و2021.

**ملف الإكسل:** يحتوي على تسعة شيتات: شيت **Read me** للشرح، و**Raw Data** للبيانات الأصلية كما نزلت، و**Clean Data** للتنظيف بالمعادلات الحقيقية، و**Country Split** و**Genre Split** لتقسيم الدولة والتصنيف، و**Calculations** للمعادلات الإحصائية، و**Functions** لشرح دوال الإكسل بالأمثلة، و**Pivot Summary** و**PivotTable** لملخص الجداول المحورية.

**الداشبورد:** صفحة واحدة فيها ست رسوم بيانية، تم بناؤها بـ **Power BI Desktop** وتصديرها PDF: إجمالي العناوين، الأفلام مقابل المسلسلات، التقييمات، أشهر عشرة تصنيفات، عدد العناوين حسب سنة الإصدار، وأشهر عشر دول.

**كيفية التشغيل:** افتح ملف الإكسل في Excel أو LibreOffice Calc واضغط Enable Editing، وافتح ملف الداشبورد كـ PDF للقراءة أو في Power BI Desktop للتعديل. المشروع لا يحتاج أي مفاتيح أو إعدادات إضافية.

**طريقة العمل:** الفرع `main` للكود المستقر الجاهز للعرض فقط، وكل مهمة لها فرع مستقل باسم `feature/...`، ولا يتم الدفع على `main` مباشرة، بل عبر Pull Request يراجعه أحد أعضاء الفريق. وكل مهمة مسجلة كـ Issue على لوحة المشروع.

---

## Team

Course group **Sec-Project1**, supervised by TA Bassant Mamdouh.

| Name | Role |
| --- | --- |
| Yasser Ashraf | Dataset preparation, Excel workbook, dashboard, documentation |

Contributions are visible in the commit history. Add your name here when you contribute.
