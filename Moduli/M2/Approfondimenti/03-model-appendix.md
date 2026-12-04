# Module 2 · A model Generative AI Usage appendix

This is the model appendix of pill M2.06, written as a table. **Invented example, for illustration.** The town of Almera, the data, the dates, the names of the tool and of the model, the prompts and the names of the files are all invented.

## 1. What the course rules ask

From the Learning Agreement of the course, section 1:

- «A Generative AI Usage appendix is mandatory, even if you used no generative AI: in that case, state this explicitly.»
- «The appendix is about one page, with up to about eight rows: one row for each AI interaction that had consequences on your work, covering every phase in which you used AI. Each row gives: phase and date; tool, model (with version if known) and purpose; prompt and iterations; verification, outcome (accepted, modified or rejected) and reason; a link to the full conversation. For a Restricted use, the reason also says why you chose to use AI for that task.»
- «Keep the complete conversations accessible from your repository, as links or exports, and link each row of the appendix to its conversation.»

## 2. How to apply the rules

The first sentence below, on the uses that share a row, is in the Learning Agreement (section 1). The other points are added on this page: they are not in the Learning Agreement. They are ours and provisional.

- **Which uses share a row.** Uses of the same kind, with the same tool and purpose, share one row: for example, all your grammar corrections. A rejected answer has a row if you asked for it for your project work and decided against it. A question that had no consequence on your work needs no row. When in doubt, add a row. “About eight” is a guide: if you need more rows, add them.
- **Iterations.** The iterations are the prompts you sent in the conversation.
- **If you used no generative AI.** Write: «No generative AI was used in this project work.»
- **Where the appendix goes.** In the PDF of your project work.

## 3. The two model rows (invented example)

Row 1 records the example of pill M2.05: the bike trips of Almera.

| | Phase and date | Tool, model and purpose | Prompt and iterations | Verification, outcome and reason | Link to the full conversation |
|---|---|---|---|---|---|
| 1 | Analyze, 14 December 2026 | AssistantX, model ax-2: find, in my table, the district with the largest share of trips | «Which district of Almera has the largest share of bike trips in 2025?» 1 prompt | Recomputed: 40%, not 45%. Source and cause: not confirmed. Modified: South is the right district, 45% is the wrong number. I write 40%. Restricted uses: table given, number from AI. Why AI: a first answer to check against my own calculation | `ai-conversations/2026-12-14-share-of-trips.md` |
| 2 | Visualize, 11 January 2027 | AssistantX, model ax-2: write the code of a bar chart of trips by district | «Write code for a bar chart: columns district and trips.» 2 iterations | Compared the four bars with my table: 120, 70, 160, 50. Accepted: same values | `ai-conversations/2027-01-11-bar-chart.md` |

How to read the two rows:

- **Row 1.** With the prompt, you gave the tool your table. The row records two Restricted uses: you gave your table to an external AI service, and you used a number computed by AI. So the reason also says why you chose to use AI for that task. This reason belongs to the example. Write your own.
- **Row 2.** The prompt gives the AI tool only the names of the columns, not the data.
- **The links.** Here each link is an export: a file saved in your repository. The other way is a link to the conversation itself.

## 4. An empty table to copy

| | Phase and date | Tool, model and purpose | Prompt and iterations | Verification, outcome and reason | Link to the full conversation |
|---|---|---|---|---|---|
| 1 | | | | | |
| 2 | | | | | |

## 5. Before you hand in: does it match?

Compare the appendix with what you really did. The four questions are our reading of the course rules.

- [ ] Is there a row for every phase in which you used AI, for each interaction that had consequences on your work?
- [ ] Does every row link to its conversation, and does the link open from your repository?
- [ ] Is the outcome the real one: accepted, modified or rejected, with the reason?
- [ ] Can you explain it? The course rules say that you must be able to explain every part of your project work, and to discuss your AI interactions.

A practical suggestion of ours: write each row on the day of the interaction, while the prompt and the link are in front of you.
