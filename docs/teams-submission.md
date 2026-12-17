# Teams submission messages

Two messages for the Sec-Project1 Teams chat, one per task the TA asked for. Copy one, paste it in the chat, send. Each one states what was delivered and leaves the repository link in.

Before sending: replace nothing except the member names if someone else did part of the work. The repository link is already correct.

---

## Message 1: the dataset and the visualization

> مساء الخير م. بسنت،
>
> دي تسليم التاسك الأول: الـ dataset والـ visualization.
>
> **الـ Dataset:** استخدمنا `netflix_titles.csv` من Kaggle، فيه 8,807 عنوان و12 عمود، أفلام ومسلسلات من 1925 لـ 2021. نضّفناه في ملف إكسل من 9 شيتات: Raw Data للبيانات الأصلية، وClean Data للتنظيف بالمعادلات (TRIM و IF وتقسيم المدة والسنة)، وشيتات Country Split وGenre Split لتقسيم الدولة والتصنيف، وCalculations وFunctions للمعادلات والدوال، وPivot Summary وPivotTable للملخص.
>
> **الـ Visualization:** صفحة داشبورد واحدة فيها 6 رسوم بيانية، اتعملت بـ **Power BI Desktop** واتصدّرت PDF: إجمالي العناوين (8,807)، الأفلام (6,131) مقابل المسلسلات (2,676)، العناوين حسب التقييم، أشهر 10 تصنيفات، العناوين حسب سنة الإصدار، وأشهر 10 دول.
>
> الملفات كلها موجودة في الريبو: https://github.com/yasserashraf797-cell/AMASA_PRO
> الـ dataset في `data/`، والداشبورد في `dashboard/`.
>
> شكراً.

---

### English version of Message 1

> Good evening Ms. Bassant,
>
> This is the submission for task one: the dataset and the visualization.
>
> **Dataset:** we used `netflix_titles.csv` from Kaggle. It holds 8,807 titles and 12 columns, movies and TV shows released between 1925 and 2021. We cleaned it in a nine-sheet Excel workbook: Raw Data keeps the original file, Clean Data holds the cleaning as live formulas (TRIM, IF, duration and year splits), Country Split and Genre Split break the country and genre lists, Calculations and Functions hold the measures and worked function examples, and Pivot Summary and PivotTable hold the summary numbers.
>
> **Visualization:** a one-page dashboard with six charts, built in **Power BI Desktop** and exported to PDF: total titles (8,807), movies (6,131) versus TV shows (2,676), titles by rating, top 10 genres, titles by release year, and top 10 countries.
>
> Everything is in the repository: https://github.com/yasserashraf797-cell/AMASA_PRO
> The dataset is under `data/`, the dashboard under `dashboard/`.
>
> Thank you.

---

## Message 2: the GitHub work

> مساء الخير م. بسنت،
>
> دي تسليم التاسك التاني: شغل الـ GitHub.
>
> عملنا ريبو **Public** باسم `AMASA_PRO` على جيت هاب: https://github.com/yasserashraf797-cell/AMASA_PRO
>
> اللي اتعمل:
> - `.gitignore` من أول يوم، بيمنع ملفات القفل بتاعة إكسل (`~$`)، وملفات النظام زي `.DS_Store` و`Thumbs.db`، وملفات `.env`، وملفات الـ Python وNode المؤقتة.
> - `README.md` كامل بالإنجليزي: شرح المشروع، ومصدر البيانات، وهيكل الريبو، وشرح كل شيت في ملف الإكسل، والداشبورد، وخطوات التشغيل المحلي، وطريقة العمل بالـ branches، وفي الآخر ملخص بالعربي.
> - `docs/git-workflow.md` فيه كل أوامر Git بالترتيب، والأخطاء اللي قابلتنا وحلولها.
> - Issues على الريبو لكل تاسك، ومربوطة بـ Project board بأعمدة To Do / In Progress / Done.
> - شغل على branches: `main` للنسخة المستقرة بس، وكل تاسك ليه `feature/...` وبيتدمج بـ Pull Request بعد مراجعة، ومفيش commit مباشر على `main`.
> - Commit messages واضحة بنظام `type: description` زي `feat: add country split sheet`.
>
> الريبو جاهز للمراجعة، وأي ملاحظات هنعدلها على branch ونعملها PR.
>
> شكراً.

---

### English version of Message 2

> Good evening Ms. Bassant,
>
> This is the submission for task two: the GitHub work.
>
> We created a **public** repository called `AMASA_PRO`: https://github.com/yasserashraf797-cell/AMASA_PRO
>
> What is in place:
> - `.gitignore` from day one, excluding Excel lock files (`~$`), system files such as `.DS_Store` and `Thumbs.db`, `.env` files, and Python and Node build output.
> - A full `README.md` in English: what the project is, the dataset and its source, the repository structure, a description of every sheet in the workbook, the dashboard, how to run everything locally, the team's branch workflow, and an Arabic summary at the end.
> - `docs/git-workflow.md` with the full Git command sequence in order, plus the errors we hit and how we fixed them.
> - GitHub Issues for each task, tracked on a Project board with To Do / In Progress / Done columns.
> - Branch work: `main` holds only the stable version, each task gets its own `feature/...` branch, and changes merge through a pull request after review. Nothing is committed straight to `main`.
> - Clear commit messages in `type: description` form, e.g. `feat: add country split sheet`.
>
> The repository is ready for review. Any notes you have, we will fix them on a branch and open a pull request.
>
> Thank you.
