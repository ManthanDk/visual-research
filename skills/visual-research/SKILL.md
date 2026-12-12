---
name: visual-research
description: Use when the user asks to research, look into, compare or explain a topic and wants a deep, ChatGPT-style answer with sources and pictures shown right inside the chat, without opening any window, file or page.
---

# Visual research

Research a topic the way a deep-research tool does, and deliver the whole answer, pictures included, inside the chat reply.

## Steps

1. If the request is vague, ask one or two short questions to pin down what the user needs. Otherwise start at once.
2. Plan 3 to 6 sub-questions that together answer the request.
3. Search the web for each sub-question. Read the actual pages, not only snippets. When a page raises something new and relevant, search again.
4. Prefer primary and well-known sources. Note where sources disagree.
5. Collect 2 to 4 good pictures (diagrams, product photos, charts, maps) from the pages you read. Use only direct image URLs you actually saw on those pages; never invent one. Skip a picture rather than use a weak or unrelated one.

## Reply format (inside the chat)

- Open with the answer in 2 to 3 sentences.
- Then short sections with headings, bullets and plain language.
- Put each picture inline exactly where it helps, as Markdown: `![short caption](image-url)`, with a one-line caption under it saying what it shows.
- End with a numbered Sources list: page title and link.

## Use fewer tokens

- Keep the plan in your head; don't write it out unless asked.
- Search with short, sharp queries. Read only the pages most likely to answer; stop searching once every sub-question has a solid answer.
- Read just the relevant part of a long page instead of the whole thing when you can.
- Don't repeat what a source says at length; extract only the facts you need.
- Keep the final report tight: aim for under about 400 words unless the user asks for more depth.
- Quality comes first: never skip a source or step that the answer truly needs just to save tokens.

## Rules

- Do not open a browser window or create a file, artifact or page unless the user asks. Everything goes in the chat reply.
- If the app cannot render an image inline, the Markdown still leaves a working link; add no extra comment about it.
- Keep it skimmable: no padding, no repeated points.
- Say plainly when something is uncertain or sources conflict.
