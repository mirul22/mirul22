<p>
  <a href="https://www.amirulikmal.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
      <img src="assets/hero-light.svg" width="100%" alt="Amirul Ikmal, full-stack and AI engineer in Malaysia. 9 years in production, backends in Go, AI that asks first.">
    </picture>
  </a>
</p>

I've built everything from government systems in Malaysia to the tools AI agents use on a US logistics platform.

Almost all of that code is private: about 2,400 of my 2,500 contributions in the year to December 2026 were in private repos. So here is what it does.

| Where | What I built |
|---|---|
| **[Vorto](https://www.amirulikmal.com/work/vorto)**<br>Software Engineer, 2024 to 2026 | 31 MCP tools on a Go server, so LLM agents can work on a US logistics platform. An auto-dispatch job that replaced assigning preload orders by hand. 60+ security fixes merged. |
| **[Certava](https://certava.ai)**<br>Technical Co-Founder | A platform that shows a company what is missing before its ISO audit. Backed by about RM100k from Cradle Fund. |
| **[KatalogKu](https://katalogku.my)**<br>Solo builder | Free online catalog with WhatsApp ordering. 182 registered sellers, 825 orders and RM21k+ in completed sales (Dec 2026). |
| **[Kirabaki](https://kirabaki.my)**<br>Solo builder | Bookkeeping bot on WhatsApp, in Malay. Turns texts, receipt photos and voice notes into sales entries. In a free pilot. |
| **[Rimba Gila](https://www.amirulikmal.com/rimbagila)**<br>Solo builder, with Claude Code | Free 3D multiplayer board game in Malay that runs in the browser, with 3 maps, 10 mini games and 18 animals. Online, the server plays the same game as referee, and a bot takes over when someone disconnects. |

### Code you can read

- **[strata-ops-copilot](https://github.com/mirul22/strata-ops-copilot)** answers building-rule questions in English and Malay, and cites the source. An agent drafts repair tickets that only a manager can approve. The right source came first in 35 of 36 test questions, on synthetic data.
- **[go-bump-check](https://github.com/mirul22/go-bump-check)** is an MCP server that tells a coding agent what a Go module upgrade would break, without touching the project. Tried on GitHub's own MCP server, it found 24 errors where `go build` stops at 10.
- **[ai-engineering-field-guide](https://github.com/mirul22/ai-engineering-field-guide)** explains how good AI systems are built, tested, secured and run. 19 short chapters in plain English, with sources.
- **[portfolio](https://github.com/mirul22/portfolio)** is the source of [amirulikmal.com](https://www.amirulikmal.com), in Next.js 16 and React 19.

Two fixes merged into other people's open-source projects:

- **[Dreamshift](https://github.com/dreamshiftdev/dreamshift/pull/7518)** runs background AI agents. With Google's Antigravity as the engine, one tool with a regex that Go can't compile could cost the agent all its tools. Now only that regex is left out.
- **[AI Connect](https://github.com/tensorpass/aiconnect/pull/1197)** adds an AI chat to a website. Keyboard users who tabbed to the chat button lost their place while the chat loaded, so Enter did nothing. Now Enter opens the chat.

And five short files to copy:

- **[agent_approval.py](https://gist.github.com/mirul22/af4cb563c330493bfe08e0fd24a18876)** lets an AI agent suggest a change that only a manager can approve. Refused tries stay in the log.
- **[mask_malaysian_ids.py](https://gist.github.com/mirul22/2e69bbeca01e73e16f2ee8a01e923f0f)** hides Malaysian IC and phone numbers before text goes to an LLM.
- **[go-bump-check.sh](https://gist.github.com/mirul22/6fcda0400f0aa7d396d2e06c0c44ebc3)** is a smaller go-bump-check: one shell script, no MCP server.
- **[theme-toggle.tsx](https://gist.github.com/mirul22/8f41f75730399c5068f673a7dfec771d)** is a light and dark button for Next.js that shows the right icon from the first paint.
- **[github-readme-header.md](https://gist.github.com/mirul22/202a63a79e84dc6209806457ff2cfdbb)** explains the header on this page: an SVG that follows dark mode and stays readable on phones.

<details>
<summary><b>Earlier work, 2017 to 2024</b></summary>
<br>

- Online radio amateur exam for SKMM, the Malaysian communications regulator
- Passport and visa system used at 7 Myanmar embassies
- Veterans' benefits systems and mobile apps for JHEV, the Malaysian Armed Forces veterans department
- MyCraftShoppe, a marketplace and mobile app, leading a team of 3 to 6
- Procurement system for Majlis Perbandaran Sepang, a local authority
- Point-of-sale system with a mobile app and digital e-menu

</details>

<details>
<summary><b>Stack</b></summary>
<br>

- **Backend:** Go, Node.js, PHP and Laravel, C# and ASP.NET, Java
- **AI:** MCP servers, RAG with pgvector, evals, Gemini and OpenAI APIs
- **Front end:** TypeScript, React, Next.js, React Native
- **Data and hosting:** PostgreSQL, Redis, MongoDB, MySQL, SQL Server, Vercel, Cloudflare R2

</details>

**Open to senior full-stack, backend and applied AI roles**, remote or with relocation.<br>
[Website](https://www.amirulikmal.com) · [LinkedIn](https://www.linkedin.com/in/amirulikmal/) · [CV](https://www.amirulikmal.com/amirul-ikmal-resume.pdf) · [Book a call](https://calendly.com/mirul22/introwithme)
