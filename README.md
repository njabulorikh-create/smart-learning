# Smart Learning – Grade 4 & 5

A responsive, installable web app starter for language learning in Xitsonga, Sepedi and isiZulu.

## Run it
- Upload the entire `smart_learning` folder to a GitHub repository.
- Enable GitHub Pages for the repository (Settings → Pages → deploy from branch → main / root).
- Open the published site once while connected to the internet. The service worker caches the app and learning content for offline use.
- On Android Chrome, use the browser menu → Install app / Add to Home screen when offered.

For local testing, serve this folder through a local web server (not by opening `index.html` as a file), because service workers require HTTPS or localhost.

## Included
- Grade 4 and Grade 5 selection
- Xitsonga, Sepedi and isiZulu selection
- Language learning themes, lessons, examples and short quizzes
- Local progress tracking using browser storage
- Search, responsive layout, PWA manifest and service worker

## Curriculum note
The lesson themes are designed around CAPS-style language skills: listening and speaking, reading and viewing, writing and presenting, and language structures and conventions. This is an educational starter resource, not an official DBE publication or a complete replacement for the current CAPS documents, prescribed textbooks, or teacher guidance. Please have a fluent language educator review spelling, dialect, translations and grade-level progression before formal classroom use.

## Add more lessons
Edit `content.json`. Each language has `lessons`, then grade `"4"` and `"5"`. Each lesson is:
`[title, objective, exampleText, activity, quizQuestions]`
A quiz question is `[question, optionA, optionB, optionC, correctOptionIndex]`.
