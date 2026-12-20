# Exercise 4 · Quality assessment and cleaning of your data

**Mandatory.**

**What it is for.** You assess the data you found and used, and you clean it without losing information.

**What you produce.** A cleaning report, as a PDF or a Markdown file, in your repository.

**Steps.**

1. **Look and plan.** Inspect your data, do random checks on entire rows, judge whether it fits your question, and write a cleaning plan before changing anything.
2. **Clean.** Follow the eight items of the cleaning checklist, in order. Remove duplicates last, after checking that each pair is really the same thing.
3. **Log.** Keep the original file untouched, and a copy before each irreversible step. Write every step in your cleaning log.
4. **Report.** Collect plan, log, before and after, and the limits of your data.

**What the cleaning report contains.**

1. The cleaning plan: problems, tasks and priorities, written before cleaning.
2. The cleaning log: every step, what changed, rows or cells affected, file versions.
3. Before and after: where the files are in your repository, and what changed in your counts or charts.
4. The limits of your data: possible biases, inaccuracies, changes of method, and what is missing. If you filled missing values with estimates (for example a mean, the last known value or an interpolation), say how many, in which column and with which method, and mark them in your dataset. If you draw them on a chart, make them look different from the observed values and say so under the chart. A value you found in the original source is not an estimate: write the source in your cleaning log.

The page «Module 5 · Templates for Exercise 4» has the tables of the plan and of the log, ready to copy.

**Link with your project work.** Your project work uses the cleaned data, and the limits you write here go into your project work. The instructor must be able to follow every number of your PDF back to the raw data. Keep your report in your repository; in the PDF of your project work you show that you have done this exercise.

**Related videos.** Module 5: M5.01 Readable is not understandable; M5.02 The cleaning checklist; M5.03 Before you start: look, note, prioritise; M5.04 Choosing your cleaning tool; M5.05 Duplicates come last; M5.06 Clean without losing information; M5.07 Fit for your question; M5.08 Missing data; M5.09 Exercise 4, explained.

**Use of AI** (Learning Agreement).

- **Encouraged:** asking AI to explain an error, or how a tool works; documenting your transformations with AI (read it again: it must describe what you really did).
- **Allowed:** asking AI to suggest cleaning steps, formulas or code (check the result on the data, before and after; the transformations must be repeatable from your repository).
- **Restricted:** letting AI clean, reclassify or recode the data directly (state the criteria, verify a sample and say how large it is; you must be able to say exactly what changed); giving your dataset to an external AI service (check the licence and terms of use first; when you can, share only the schema, a few anonymised records or synthetic examples).

**Example.** «Example: a cleaning report», invented, on the Almera data, with the two tables and the list of limits of the page «Templates for Exercise 4» filled in (PDF, section 03).
