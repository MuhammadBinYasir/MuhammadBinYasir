<h1 align="center">Hi, I'm Muhammad Bin Yasir 👋</h1>

<p align="center">
  <strong>Full-stack developer · BS Artificial Intelligence student at FAST-NUCES Islamabad</strong>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/muhammadbinyasir/"><strong>LinkedIn</strong></a> &nbsp;·&nbsp;
  <a href="mailto:mbyasir5@gmail.com"><strong>Email</strong></a> &nbsp;·&nbsp;
  <a href="https://github.com/MuhammadBinYasir?tab=repositories"><strong>All repositories</strong></a>
</p>

I build web apps with TypeScript and Next.js. My recent projects explore how to count a quiz submission exactly once and how to personalize a news feed without making it repetitive.

## Featured projects

| Project | What you can do | Explore |
| :--- | :--- | :--- |
| [**Quizee**](https://github.com/MuhammadBinYasir/Quizee) | Create timed quizzes, set attempt limits and see which questions students missed. | [App](https://quizee-five.vercel.app/) · [Grading logic](https://github.com/MuhammadBinYasir/Quizee/blob/main/lib/attempts.ts) |
| [**EchoNews**](https://github.com/MuhammadBinYasir/EchoNews) | Build a daily newspaper from RSS feeds, read Gemini summaries and discover stories outside your usual topics. | [App](https://echo-news-black.vercel.app/) · [Recommendations](https://github.com/MuhammadBinYasir/EchoNews/blob/main/lib/recommendation.ts) |
| [**Portfolia**](https://github.com/MuhammadBinYasir/Portfolia) | Import public GitHub projects, choose from four templates and publish a portfolio under your username. | [App](https://portfolia-phi-ebon.vercel.app/) · [GitHub importer](https://github.com/MuhammadBinYasir/Portfolia/blob/main/src/lib/github.ts) |
| [**Talky**](https://github.com/MuhammadBinYasir/Talky) | Send friend requests, exchange messages in real time and see who's online. | [Socket.IO server](https://github.com/MuhammadBinYasir/Talky/blob/main/server/server.js) |

The **Yasir Bhutta Learning Platform** combines Markdown lessons, interactive quizzes and progress tracking. The source code is private.

## Project experience

**December 2026 · [Quizee — reliable submissions](https://github.com/MuhammadBinYasir/Quizee/pull/6)**  
I moved grading to the server and added a [database test](https://github.com/MuhammadBinYasir/Quizee/blob/main/tests/database.test.ts#L50-L60) for a tricky case. Two students submit a quiz, one request arrives twice, and the expected result is still two attempts.

**October 2026 · [EchoNews — learning from feedback](https://github.com/MuhammadBinYasir/EchoNews/commit/845c5eb3cf1d4a79c538f1cccaffb923dcb31a73)**  
I updated the recommendation logic so a like carries more weight than a click and older feedback gradually loses influence.

**July 2026 · [Portfolia — publishing by username](https://github.com/MuhammadBinYasir/Portfolia/commit/711fcb0a70421a1ac690ef7ca5277dc60c4c956a)**  
I added username-based publishing so each portfolio can have a shareable address like `/muhammad` without a custom domain.

## Tools I use

- **Web** · TypeScript, JavaScript, React, Next.js, Tailwind CSS
- **Backend & data** · Node.js, Express, Socket.IO, MongoDB, Supabase
- **AI & tooling** · Python, Gemini API, OpenAI API, Git, Docker, Vercel

## How I use AI

I used AI coding assistants to build **AI Portfolio Builder** and **AI Resume Builder**. I took responsibility for architecture, debugging, testing and deployment.

I used Codex and GPT-5.6 to help design, implement and document [Portfolia](https://github.com/MuhammadBinYasir/Portfolia#how-codex-and-gpt-56-were-used). Portfolia runs without an AI provider. [EchoNews](https://github.com/MuhammadBinYasir/EchoNews/blob/main/lib/edition.ts) uses Gemini to summarize articles and falls back to publisher excerpts when summaries are unavailable.

---

**Working on education tools or recommendation systems?** I'd love to compare approaches. [Get in touch](mailto:mbyasir5@gmail.com) or open an issue on the relevant project.
