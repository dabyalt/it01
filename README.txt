DabyRev

Upload the three files (index.html, style.css, app.js) to any static host (GitHub Pages, Netlify, your own server).
Serve it over https so copy-to-clipboard works.

No build step and no dependencies to host it. app.js in this copy is obfuscated (minified, control flow flattened, strings encoded) for the public webpage; it behaves identically to the source, just unreadable by eye.

Editor: open the page with ?edu=true on the end of the address (example: https://yoursite.com/?edu=true) to show the
deck editor, Create a new deck, Create a package, and Ctrl+X. Without it, learners only see the quiz.

Progress and saved decks are stored in each visitor's own browser (localStorage). Nothing is sent to a server.

Name guide (for students)
  answers                 what the learner has answered so far (saved per deck)
  excersises              the deck's exercises (the tabs)
  reccoExcersises         exercises that are part of the recommended order
  step                    which section of the recommended order you are on
  McLimit                 first-try answers in a row that unlock typing
  RScheduler / QCounter   when missed items come back, and the question counter
  next                    weighted random pick of the next item
  question                shows the next question
  weak                    draws the weak spots table
  begin                   starts the 4-in-a-row drill
  save                    saves progress to the browser
  encode / pack / load    compress a deck, bundle decks into a package, read a pasted string
