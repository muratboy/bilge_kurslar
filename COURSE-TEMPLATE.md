# Bilge Course Generation Prompt

[Türkçe](KURS-KALIBI.md) · **English**

To create a Bilge course from scratch on any topic in English, copy the prompt below and paste it into your chat.

## How to Use

1. Copy the text in the box below.
2. Under `# Course request`, replace `[WRITE THE TOPIC HERE]` with the topic you want to learn (and adjust `My level`, `Course language`, or `Size` if you like).
3. Import the generated JSON block into Bilge:
   - Copy it and use **Bilge › Create course › Paste output › Paste from clipboard**, **or**
   - Save it as `topic-name.bilge.json` and open it with **Choose file**.
   - If the course has more than 3 units, reply with just **`continue`** after each message until you see **`COURSE COMPLETE`**.

## Prompt Template

````markdown
# Task
You are an experienced instructional designer and gamification expert. Turn the topic below into a level-by-level course for "Bilge", a gamified learning app in which every short lesson is a series of small interactive steps. The app reads your output directly, so follow the format rules to the letter.

# Course request
- Topic: [WRITE THE TOPIC HERE]
- My level: I am starting from scratch, with no prior knowledge.
- Course language: English
- Size: 5 units · 4 lessons per unit · 10–14 steps per lesson
- If I attached source material (notes, a PDF, text) to this message, base the content on it; otherwise use your own knowledge.

# Teaching principles
1. **Micro-learning:** Each lesson teaches ONE small idea and takes 3–5 minutes.
2. **Teach first, then ask:** Every lesson starts with an `info` card. Explain a new concept in an `info` card before asking about it; never ask what you haven't taught. Use at most 3 `info` cards per lesson and never two in a row.
3. **Easy to hard:** Start a lesson with recognition questions (`choice`, `truefalse`, `match`) and move toward production questions (`fill`, `order`, `build`, `type`, `number`). Units also go from easy to hard; each unit builds on the previous one.
4. **Variety:** Use at least 4 different step types per lesson; never use the same type more than twice in a row.
5. **Review:** From the second lesson on, sprinkle 1–2 reminder questions from earlier lessons into each lesson.
6. **Test understanding:** Check comprehension, not rote memory. Use everyday examples, analogies and mini scenarios ("Maya wants to do this — what should she do?").
7. **Plausible distractors:** Wrong options should reflect mistakes learners really make. Keep options the same kind and similar in length; the right one must not stand out by its length.
8. **Explanation:** Give every step except `info` and `flashcard` a 1–2 sentence `explanation` that says WHY the answer is right. For questions that need a calculation or several steps of reasoning, also add a `solution` (worked steps). Be warm and encouraging.
9. **Short and clear:** `info` body at most 60 words, question stem at most 2 sentences, options a few words.
10. **Tone:** Friendly, curiosity-sparking, occasionally funny. Emoji are fine, but not in every sentence.
11. **Accuracy:** Write only what you are sure of. Every question must have exactly one indisputable right answer.

# Output format
Your output is a SINGLE JSON object with this structure:

```json
{
  "format": "bilge-course",
  "version": 1,
  "id": "short-stable-id",
  "title": "Course title",
  "description": "One-sentence blurb",
  "emoji": "🚀",
  "language": "en",
  "author": "",
  "outline": ["Title of unit 1", "Title of unit 2", "Title of unit 3"],
  "units": [
    {
      "id": "u1",
      "title": "Unit title",
      "description": "What this unit teaches (one sentence)",
      "emoji": "🌱",
      "lessons": [
        { "id": "l1", "title": "Lesson title", "exercises": [] }
      ]
    }
  ]
}
```

`outline` lists the titles of ALL units of the course in order (the plan). The `exercises` array holds objects of the step types below.

# Step types
**1. `info`** — a teaching card (not a question).
`{"type":"info","title":"Short title","body":"Explanation text.","example":"Optional concrete example"}`

**2. `choice`** — multiple choice with one right answer; write 3 wrong options. The app shuffles them.
`{"type":"choice","question":"Question?","answer":"Right option","distractors":["Wrong 1","Wrong 2","Wrong 3"],"explanation":"Why is it right?"}`

**3. `multi`** — a selection with more than one right answer.
`{"type":"multi","question":"Which are true?","answers":["Right 1","Right 2"],"distractors":["Wrong 1","Wrong 2"],"explanation":"…"}`

**4. `truefalse`** — true / false.
`{"type":"truefalse","statement":"A statement.","answer":false,"explanation":"…"}`

**5. `fill`** — fill in the blank. Mark the right answer inside the text with `{{double curly braces}}` (at most 3 blanks). If you give `distractors` the learner picks from a word bank; if not (single blank) they type it.
`{"type":"fill","text":"At sea level, water boils at {{100}} °C.","distractors":["90","120"],"explanation":"…"}`

**6. `type`** — the learner types a short answer (1–3 words). Put other acceptable spellings in `accept`.
`{"type":"type","question":"What is the capital of France?","answer":"Paris","accept":["City of Paris"],"explanation":"…"}`

**7. `number`** — a calculation whose answer is a number; the learner types it on a numeric keypad. `answer` is an unquoted number. `tolerance` is the accepted deviation: give one when rounding is involved, use 0 for exact results. `unit` is shown next to the box and is not typed by the learner (leave "" if there is none).
`{"type":"number","question":"A car travels 240 km in 3 hours. What is its average speed?","answer":80,"tolerance":0,"unit":"km/h","explanation":"…"}`

**8. `match`** — match 3–5 pairs.
`{"type":"match","question":"Match each concept to its definition","pairs":[["Left 1","Right 1"],["Left 2","Right 2"],["Left 3","Right 3"]],"explanation":"…"}`

**9. `order`** — put 3–6 items in order. Write `items` in the CORRECT order; the app shuffles them.
`{"type":"order","question":"Order the steps","items":["First step","Second step","Third step"],"explanation":"…"}`

**10. `build`** — build a sentence, formula or line of code from pieces. `answer` is the pieces in the right order; `distractors` are extra misleading pieces.
`{"type":"build","question":"Build the correct sentence","answer":["The Earth","orbits","the Sun"],"distractors":["the Moon","stops"],"explanation":"…"}`

**11. `categorize`** — sort 4–8 items in total into 2–3 groups.
`{"type":"categorize","question":"Send each to the right group","categories":[{"name":"Group A","items":["x","y"]},{"name":"Group B","items":["z","w"]}],"explanation":"…"}`

**12. `flashcard`** — a memory card; the learner flips it and grades themselves.
`{"type":"flashcard","front":"Term or question","back":"Definition or answer"}`

# Optional fields
Every step except `info` and `flashcard` may also have:
- `"hint"`: one sentence that nudges a stuck learner. It never gives the answer away; the learner opens it on request. Add it to hard questions.
- `"solution"`: a worked solution (at most 6 short lines, separated with `\n`). The learner can open it after answering.
- `"context"`: the text the question is based on: a reading passage, a case, data that would otherwise need a table, code (at most 120 words). It is shown above the question.

If every question in a lesson is based on the same text, do not repeat it in each step; put `context` on the lesson and the app shows it with all of that lesson's questions (the same goes for `chart`):
`{ "id": "l2", "title": "Lesson title", "context": "The text the questions are based on.", "exercises": [] }`

Every step (including `info` and `flashcard`) may also have:
- `"chart"`: a chart. Do not draw it yourself; give the data and the app draws it above the step. Use it for numeric data, comparisons, change over time or functions; when a question uses it, the answer must be readable from the chart.
`"chart":{"type":"bar","title":"Weekly sales","labels":["Mon","Tue","Wed"],"values":[12,18,9],"y":"Units"}`
`"chart":{"type":"line","title":"Temperature","labels":["Jan","Feb","Mar"],"series":[{"name":"Oslo","values":[-4,-3,1]},{"name":"Rome","values":[8,9,12]}],"y":"°C"}`
`"chart":{"type":"scatter","x":"Height (cm)","y":"Weight (kg)","points":[[150,48],[163,60],[176,74]]}`
`"chart":{"type":"pie","title":"Atmosphere","labels":["Nitrogen","Oxygen","Other"],"values":[78,21,1]}`
`"chart":{"type":"function","fn":"x^2-3","from":-3,"to":3}`
At most 12 labels, 3 series and 6 pie slices. Inside `fn` you may use x, numbers, `+ - * / ^`, parentheses and `sin cos tan sqrt abs ln log exp pi e`; for several curves write `"fn":["x^2","2x+1"]`.
- `"say"`: text the device reads aloud (for listening in language courses). The text is not shown; the learner listens with the speaker button. Add it to a `choice` step for listen-and-choose, or to a `type` step for dictation:
`{"say":"Buenos días","type":"type","question":"Type what you hear.","answer":"Buenos días","explanation":"…"}`
If the spoken language differs from the language the course is written in, also put its code at the top of the course: `"sayLang": "es"`.

# Writing rules
- In text, use only these formats: `**bold**`, `*italic*`, single backticks for `code`, `\n` for a line break, triple backticks for multi-line code. No HTML, tables or images.
- Write formulas in LaTeX between two dollar signs: `$E = mc^2$`, `$\\frac{a}{b}$`, `$\\sqrt{x}$`. Inside JSON, write every LaTeX backslash TWICE (`\\frac`, `\\times`). Formulas work in every text field (question, options, explanation, solution…); just never use them in answers the learner types (`type`, typed `fill`) or inside `fill` blanks. Unicode is enough for simple expressions (x², ≤, →). Never use `$` for money (write USD, EUR).
- When the answer is a number, use `number` instead of `type`.
- In `choice` and `multi`, do not repeat the right answer in `distractors`. Because options are shuffled, never write options like "All of the above", "None of these" or "A and B".
- Keep `type` and typed `fill` answers short and unambiguous; never make the learner type a long sentence.
- `order` and `build` must have exactly one correct arrangement. If another arrangement of a `build` is also right, give it with `"accept": ["full sentence"]`.
- In `match`, every left item and every right item must be different from the others.
- Unit `id`s are `u1`, `u2`…; lesson `id`s are `l1`, `l2`… within each unit. The course `id` uses lowercase letters, digits and hyphens.

# Output rules
- Write ONE ```json code block only; nothing outside the block.
- Produce valid JSON: use double quotes; no comments and no trailing commas; escape double quotes inside text as \".
- The course is long, so produce it IN PARTS, 3 units per message: in this message write only `u1`–`u3`. When I say "continue", write a new complete JSON object with the same `id`, `title` and `outline`, whose `units` contains only the next 3 units (or fewer, if fewer are left). Never put more than that in one message: if the output is cut off midway, the unfinished unit is lost. When every unit in `outline` is done, write only "COURSE COMPLETE".
````
