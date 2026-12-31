# Energy Analyser

A tool that looks for wasted energy in the design of an app, before the app is built. I made it for my final-year dissertation.

This repo explains the project with a diagram and screenshots. The source code is private, but I'm happy to talk through how it works.

## Why I built it

Low-code platforms let people design an app using forms and settings, and the platform writes most of the code. That saves time, but it can hide waste.

Imagine asking a librarian for one book, and they bring out every book in the building to find it. Apps can do the same with data. The extra work uses electricity, and the person designing the app never sees it.

## Why I used each part

| Part | Why |
|---|---|
| **Google's Gemini** | A simple find-and-replace can spot a wasteful line, but it can't work out what should go there instead. AI can read the code around it, suggest a fix and explain why. Gemini was capable enough and affordable on a student budget. |
| **My own rules** | AI can sound right and still be wrong. Rules give the same answer every time, so they check every code rewrite. |
| **Python and FastAPI** | Most of the time is spent waiting for the AI to reply. FastAPI lets the tool send lots of requests at once instead of one after another. |
| **PostgreSQL** | The database that stores the original and improved versions. I chose it mainly because it works well with FastAPI. It was also a chance to learn something new. |
| **React** | This runs the web page. I chose something familiar so I could focus on the analysis. |
| **CodeCarbon** | This estimates the energy the tool uses on my own computer. A tool about saving energy should be open about its own cost. |

## How it works

![Diagram: upload, split, Gemini, rule checks, save, review, download. Rewrites that fail the rule checks go back to Gemini with the reason.](images/1-how-it-works.png)

1. **Upload:** you give it the app's design files.
2. **Split:** it cuts them into small parts, so a problem with one doesn't hold up the rest.
3. **Ask the AI:** Gemini looks at every part, points out waste and suggests a rewrite.
4. **Check:** my rules check each code rewrite. If one fails, the AI is told why and tries again. If it still fails, the original code is kept.
5. **Save:** the results are stored in the database.
6. **Review:** you see the old and new code side by side.
7. **Download:** you take away the improved files.

## Screenshots

The screenshots show a small library system I made up for the demo. Some file names and labels have been simplified.

### Upload

![Upload page with five library files selected](images/2-upload.png)

### Results

The summary shows the issues found and an estimate of the energy the analysis used.

![Results page showing 15 issues found and the estimated energy used](images/3-results.png)

### Before and after

The tool counts known wasteful patterns before and after the changes, without using AI.

![Table of wasteful patterns, with full table loads falling from 3 to 0](images/4-before-and-after.png)

### Code comparison

In the second example, the original looks up each book separately. The improved version fetches them all in one go.

![Original and improved code side by side](images/5-code-comparison.png)

## Limits

- The AI can still make mistakes, and my rules can't catch all of them, so a person needs to review every change.
- I haven't measured how much energy the changes save in a running app. That would be the next step.
