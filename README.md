# Backwords

A reverse-audio party game. Say a secret word, hear it played backward, copy that backward sound, then your team plays your copy in reverse and guesses the word.

- One static file: `index.html`. No build step.
- Records from the microphone and reverses the audio sample by sample in the browser.
- The mic needs https, so open it from a deployed link such as Vercel, not from a local file on a phone.

## Deploy on Vercel

Import this repo in Vercel. Pick **Other** as the framework preset and leave the build command and output directory empty.
