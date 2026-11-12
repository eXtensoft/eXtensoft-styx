# How C-REXX Was Built

C-REXX went from first message to finished, tested and published in about 50 minutes, on the morning of October 30, 2026. It took 11 short messages to Claude. I don't write COBOL or REXX, and I didn't write any of the code.

C-REXX is a single web page that helps you understand a mainframe program. You pick the checks you care about, copy a prompt into your work AI, paste its answer back, and get a readable report. It has 39 checks, six one-click presets, and a download button for the report.

This guide has two parts. Part 1 is how to work with Claude. Part 2 is what I actually typed, word for word, and what came back each time.

## Part 1: How to work with Claude

Talk to it like a capable colleague who has never seen your shop. Short, plain messages work. Typos don't matter.

1. **Use Claude Code, not just the chat window.** Claude Code reads and writes files on your computer, runs tests, and can check its own work in a browser. The chat window can only talk.
2. **Start with an example or a clear job.** My first message was just "check the inload folder for an example." Showing it something you like saves a lot of explaining.
3. **Ask for its proposal, and ask for the non-obvious.** I asked for checks "not only the heuristics that would commonly be thought of." That one phrase got the best finds, like REXX treating two different 12-digit account numbers as equal.
4. **Have it write the plan to a file before any code.** A short design document lets you react to the shape before anything is built. It also gives the next session something to read.
5. **Answer its questions with facts only you know.** It will ask things like how big the programs are or whether the code is confidential. Numbered answers on one line are fine: "1) C-REXX 2) a few are thousands of lines 3) one 4) later."
6. **Add your own ideas as you go.** The checklist of checks was my idea. I said "thoughts?" and it improved on it.
7. **Say "go" when the plan looks right.** A one-word message is a complete instruction.
8. **Keep typing while it works.** You can add a note mid-build ("no phone layout needed") and it will adjust.
9. **Make it prove it's done.** Ask what it tested and what it didn't. A good answer names the tests, what was checked in a browser, and what still needs you.
10. **Try it on real work, then paste back exactly what went wrong.** The error message or the odd output is better than a description of it.
11. **Say "commit and push" to save to GitHub, and "end session" to wrap up.** Next time, start with "where were we?"

One more habit worth copying: if a second opinion worries you, paste it in and ask "do we have a problem here?" I did that once, and it found and fixed a real wording problem.

## Part 2: How C-REXX was actually built

These are my messages from October 30, word for word with the typos kept. Rows marked "mid-build" were typed while Claude was still working. The same list is in C-REXX itself, behind the "How this was built" link in the footer.

| Time | What I typed | What came back |
| --- | --- | --- |
| 11:09 | check the inload folder for an example of the type of AI jigs we want this project to hold | It read an example page I'd built before and described the pattern: copy a prompt, run it in your AI, paste the reply back, read a report. |
| 11:13 | so i need a jib to examine REXX and Cobol programs that run on a mainframe. so essentially i want you to come up with a useful set of heuristics that will make sense of a program, examining flow, purpose, code quality, all aspects of the code, not only the heuristics that would commonly be thought of, but some high value heuristics that might not come to mind at first. i'd like you to prepare a .md file of the heuristics you would propose | A design file with about 40 checks in eight groups, including non-obvious ones: REXX number comparison, EBCDIC sort order, PERFORM THRU ranges, rerun safety. Plus four questions for me. |
| 11:29 | if the code is small, i can paste it into our html page. however, i AM able to upload files to my ai prompt and then paste in a textual prompt | Two modes: paste for small programs, upload for large ones, plus a check that the AI really read the whole file. |
| mid-build | the work ai is private to the organization, so there is no problem with proprietary info | It dropped a planned redaction feature and noted the decision. |
| 11:34 | 1) C-REXX 2) a few programs are several thousand lines long, most are much shorter; 3) one; 4) later; now let's discuss the jig. it seems to me that the number of heuristics could become very large. maybe we should have the html spa display a checklist of heuristics that can be selected to be included. grouped, categorized, or something like that. this way the user can focus attention on what is important to them. thoughts? | Four questions settled in one line. Then the checklist design: a locked core, one-click presets like "3 a.m. abend" and "Before I change it," and a gauge that warns when a selection is too big. |
| 11:35 | go ahead with the module list and schema | A catalog of the 39 checks and the exact reply format the AI must follow. |
| 11:38 | go | The page itself, its tests, and a check in a real browser. |
| mid-build | do we have a problem here? (pasting a note from a second AI) | The note said the word "verified" overclaimed. Claude agreed, changed the labels to "quote found," and added a warning to every report. |
| mid-build | no phone needed. only desktop | It stopped the phone layout work. |
| 11:56 | one more thing. i want a discreet button that when clicked, displays my prompts to you. (essentially, i am trying to teach a mainframer HOW to interact with YOU to build things) | The "How this was built" link and this list of prompts. |
| mid-build | i need an explanation on HOW to build stuff like this | A short how-to at the top of that panel. |
| 11:59 | and the last thing: after the user views the report, we need a [download] button that will download an html doc that IS THE ACTUAL REPORT, so they can save it somewhere | A Download button that saves the report as one standalone HTML file. |
| 12:01 | push this to a repo on github | Saved and published to GitHub. |

What stands out looking back:

- **Most messages are one or two lines.** The longest one is the job description at 11:13.
- **Two messages were single words or close to it** ("go", "go ahead with…"). By then the plan was agreed, so nothing more was needed.
- **The best features came late.** The prompts panel and the download button were added after I saw the page working.
- **Four days later I came back** and asked whether complexity measures or flow diagrams made sense for mainframe code. Claude said honestly that they would add less than other ideas, and wrote up questions for a real mainframer instead.

## Getting started

1. Sign up for Claude Pro ($20 a month) at claude.ai. It includes Claude Code.
2. Install Claude Code. You can use the desktop app or the terminal version; the setup page at claude.ai walks you through it.
3. Make a folder for your project and open Claude Code in it.
4. Save the file below as `CLAUDE.md` in that folder. Claude reads it at the start of every session.
5. Start with a real job you repeat, and follow Part 1.

Much of what made my sessions go smoothly comes from instructions I've built up over months. A new account starts with none of them. This starter file covers the habits that mattered most for C-REXX. Edit it to suit you.

```markdown
# How I want to work

## Plan before code
- For anything beyond a small fix, write the plan to a .md file first,
  with an "open questions" list at the end. Build only after I agree.
- Ask your questions together, numbered, so I can answer in one line.
- When I say "go", that is the go-ahead for the whole step.

## Recommend, don't list options
- Give me your recommendation and the reason, not a menu.
- For small choices, decide yourself and write down what you chose
  and why in .docs/calls-made-for-you.md so I can change it later.

## Prove it's done
- Run the tests and check the result in a real browser before saying
  something is finished.
- Tell me plainly what you checked and what you did not.

## Keep it plain
- Short sentences, plain English, no jargon.
- Do only what I asked. Mention other improvements; don't make them.

## Saving work
- Commit and push to GitHub only when I say so.
- At the end of a session, list: what's done, what's saved,
  and anything that needs me.
```

If you get stuck, tell Claude exactly that: "I don't understand, say it simpler." It will.
