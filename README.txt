Star Exam Prep - website source

Files
  index.html     the whole site (HTML, CSS and JavaScript in one file)
  logo.jpg       main logo banner
  logo-mark.jpg  small round logo used in the header

To host: upload all three files together to any static host
(Netlify, Vercel, GitHub Pages, Cloudflare Pages, or your own web server).
Keep them in the same folder. No build step or server code is needed.

Notes
  - Progress, ticks and study plans are saved in each student's browser.
  - On claude.ai, the Practice Lab uses Claude to write questions from notes.
    On your own host that is not available, so it automatically uses "basic mode"
    (fill-in-the-blank questions built from the student's notes).
    To get AI-written questions on your own site, connect the generate() function
    in index.html to an AI API through a small backend you control.
