# Instructions for AI agents

This repository is a public website of science simulations for Mrs. Myers' high school biology, physics and chemistry classes. Students use it on school Chromebooks and phones. Mrs. Myers is a teacher, not a programmer.

## Working with Mrs. Myers

- Use plain English. Explain any Git or coding term you can't avoid.
- If a request is unclear, ask one question about the teaching goal, not the implementation.
- She decides what is taught and when a page is ready. You do the code.
- When you finish, tell her what changed, what to check, and how to publish it.

## Publishing

- `main` is the live student site. Once the initial setup is done, never push to it directly.
- Make each change on a new branch and open a pull request. Keep it to one simulation or one fix.
- Don't merge unless Mrs. Myers or the repository owner tells you to merge that pull request.
- In the pull request, describe the change for a teacher, list the checks you ran with their results, and list the science she should verify.

## Layout

```
index.html                       home page, links to every simulation
biology/<simulation>/index.html
physics/<simulation>/index.html
chemistry/<simulation>/index.html
```

- Use short lowercase folder names with hyphens, such as `physics/series-parallel/`.
- Don't rename or move a published simulation. Students have the link.
- When you add a simulation, link it from `index.html` and update the table in `README.md`.
- The site is served from `/mrs.myers-simlab/`, so use relative links, never links that start with `/`.

## Technical rules

- One self-contained HTML file per simulation, with CSS and JavaScript inline. No build step.
- No external libraries, fonts, images, analytics or network requests. School filters block them.
- No logins, AI features, cookies or browser storage. Never collect or send student input. Anything a student types stays on the page and is gone on reload.
- Run smoothly on a low-end Chromebook. Work from 360 px wide, by touch and by mouse.

## Teaching design

Use predict, observe, explain unless she asks for something else:

1. **Hook:** a short real-world question.
2. **Predict:** the student commits to an answer before the controls unlock.
3. **Observe:** the student changes variables and sees the result in linked views, such as a picture beside a graph.
4. **Explain:** show the prediction next to the result and ask what accounts for any difference.
5. **Check:** about three questions, each with feedback that explains why.

Hints ask a question or point to evidence. They don't give the answer. Simulations prepare for and extend hands-on labs; they don't replace them.

## Scientific accuracy

- Use correct values, and show units everywhere.
- Before opening a pull request, test the model against at least two cases worked by hand, test every control at its minimum and maximum, and confirm that conserved quantities stay conserved.
- Put a "What this model leaves out" note on every simulation.
- Label invented data as invented. Never present it as real measurements.
- Cite a curriculum standard only after checking its current wording. Don't guess a code.
- If you aren't sure of the science, say so in the pull request.

## Accessibility

Meet WCAG 2.1 AA:

- Everything works by keyboard, with visible focus.
- Every control has a text label, and results are also available as text or a table.
- Text contrast is at least 4.5:1, and color is never the only signal.
- Animation has a pause button and respects `prefers-reduced-motion`.

## Never commit

This repository and its history are public.

- Student names, grades, work, photos or any other student information
- The school's name, class schedules or personal contact details
- Answer keys or upcoming assessment questions. Give those to Mrs. Myers in chat. Answers inside a page's code can be found by students, so use on-page questions for practice only.
- Copyrighted text, images or problems from textbooks or other sites
- Passwords, tokens or keys

## Current units

- Biology: DNA
- Physics: electric circuits
- Chemistry: the mole
