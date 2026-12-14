<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img src="assets/header-light.svg" width="100%" alt="Ng Chee Pheng, full stack developer in Johor Bahru, Malaysia: “I connect the tools your customers and teams already use.” Beside it, a switchboard of cables between systems I’ve connected: Zendesk to Intercom Fin, HubSpot and monday.com, ElevenLabs and Zendesk Talk, Telegram and Lark to support agents, and field crews to payroll.">
</picture>
</p>

I’m a full stack developer at **DKMECO Malaysia**, working directly with clients on CRM, help desk, e-signature and voice AI projects. I run discovery and demos, build the integrations, internal apps and tests, then train teams and hand the work over.

My portfolio is at **[cheepheng.github.io](https://cheepheng.github.io)**. It includes a [website showcase](https://cheepheng.github.io/#/showcase): a library of sites I’ve built that you can open and use live.

## Client work at DKMECO Malaysia

*Full Stack Developer (Client Facing), May 2026 to now, remote*

<img src="assets/cable-red.svg" width="12" height="12" align="center" alt="">&nbsp; **Zendesk to Intercom Fin migration for Toys“R”Us Asia.** I own the migration end to end, from the Node.js migration tool I built on the Zendesk API with OAuth to the progress meetings with the client. I moved customer records, ticket history and tags into Intercom Fin, mapped ticket fields and forms, and rebuilt Zendesk triggers and automations as Fin workflows. I verified the message text on all 73 pilot tickets, plus timestamps and attachments, and tested the Messenger and customer satisfaction (CSAT) workflows.

<img src="assets/cable-orange.svg" width="12" height="12" align="center" alt="">&nbsp; **Two-way HubSpot and monday.com sync, with a Deal Cockpit.** Deals, contacts and companies stay in sync across three monday.com boards through Cloudflare Workers, with duplicate prevention, retries and daily reconciliation, all covered by 500+ automated tests. The embedded React Deal Cockpit adds KPI and Kanban views, live HubSpot search, and editing for deal associations and line items.

<img src="assets/cable-green.svg" width="12" height="12" align="center" alt="">&nbsp; **Japanese-language voice AI for Jackery.** A proof of concept with ElevenLabs and Zendesk Talk that answers from the knowledge base, looks up orders and returns, and transfers calls to an agent over SIP with the Zendesk ticket’s context.

<img src="assets/cable-blue.svg" width="12" height="12" align="center" alt="">&nbsp; **Intercom Fin on Telegram and Lark.** Two-way handoff between the bot and support agents, plus demos of database-backed email replies and booking.

**DocuSign IAM Bootcamp, course 2.** I created the training deck and built the vendor onboarding demo with Workflow Builder, Agreement Desk and Agreement Manager, following one workflow from request intake to eSignature and agreement management.

## Before that, at PGL Vision

*Full Stack Developer, June 2025 to April 2026, Kuantan, Pahang*

<img src="assets/cable-yellow.svg" width="12" height="12" align="center" alt="">&nbsp; I built two internal React and TypeScript apps that replaced paper records with same-day production and maintenance reporting:

- **Field production and crew time log**, with offline data entry, role-based access, validation, and PDF and CSV exports for operations and payroll.
- **Equipment inspection and maintenance**, a multilingual app for pre-start checklists and photo records of defects, with downtime tracking, maintenance schedules and fleet dashboards.

## Things I build in my own time

- **[Flagdown](https://cheepheng.github.io/#/integrations/flagdown)**: a ride-hailing dispatcher on the real roads of Johor Bahru and Singapore that runs two ways of dispatching side by side: the nearest free car, or matching everyone waiting together. Over 40 simulated rush hours in CI, matching together cuts the average wait by 27%. It also runs as a gRPC service that CI load-tests in Kubernetes on every push, at 100 ride requests a second, without ever sending a car to two riders. [Code on GitHub](https://github.com/CheePheng/Flagdown).<br><sub>Go, gRPC, Docker, Kubernetes, WebAssembly, TypeScript, GitHub Actions</sub>
- **[Seat Rush](https://cheepheng.github.io/#/integrations/seat-rush)**: a concert-ticket rush where you race 3,000 bots for 432 seats. The Java engine never sells a seat twice or charges anyone twice, even when the bank times out mid-payment. You play it in the browser on a model of its rules; the engine itself runs its tests on PostgreSQL 18 and plays a whole show in its native image on every push. [Code on GitHub](https://github.com/CheePheng/SeatRush).<br><sub>Java 25, Spring Boot 4.2, PostgreSQL 18, GraalVM native image, Testcontainers, TypeScript, Preact, GitHub Actions</sub>
- **[AI Interview Copilot](https://github.com/CheePheng/CoPilot)**: a desktop app that transcribes speech, spots interview questions and suggests answers in an overlay, using local or cloud AI.<br><sub>Electron, React, TypeScript, Ollama, Claude API</sub>
- **[KinshipPro](https://kinshippro.vercel.app/)**: an installable Chinese kinship calculator with an offline database of 200+ terms, voice input and text-to-speech. [Code on GitHub](https://github.com/CheePheng/KinshipPro).<br><sub>React, TypeScript, PWA</sub>
- **[PartyAI](https://github.com/CheePheng/PartyAI)**: 10+ pass-and-play party games with AI-generated prompts, private turns, scoring and accessibility settings.<br><sub>React, TypeScript, Gemini API</sub>
- **[AdCopyGen](https://github.com/CheePheng/AdCopyGen)**: ad copy in eight formats and eight tones, with structured JSON output, retry handling and saved favourites.<br><sub>Next.js, TypeScript, Groq API</sub>
- **[Huang Furniture](https://cheepheng.github.io/huang-furniture/)**: a responsive website for a luxury furniture shop, in Chinese and English.<br><sub>HTML, CSS, JavaScript</sub>
- **[Website showcase](https://cheepheng.github.io/#/showcase)**: motion-design websites I’ve built, from three.js product scenes to shoppable lookbooks, running live inside my portfolio with desktop, tablet and phone views.<br><sub>TypeScript, React, three.js, Web Components, Tailwind CSS, Web Animations API</sub>

## Skills

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/skills-dark.svg">
  <img src="assets/skills-light.svg" width="620" alt="Icons for TypeScript, JavaScript, Java, Python, C#, React, Next.js, Astro, Tailwind CSS, Electron, Node.js, Spring, .NET, GraphQL, Cloudflare, Cloudflare Workers, PostgreSQL, MySQL, MongoDB, Supabase, Docker, AWS, Azure, Linux, GitHub Actions and Vitest.">
</picture>
</p>

| Area | What I use |
| --- | --- |
| Programming languages | TypeScript, JavaScript, Java, Go, Python, C#, SQL, PHP, C++, Bash |
| Frontend | React, Next.js, Astro, Vite, Tailwind CSS, shadcn/ui, Motion, Zustand, Electron, Ionic, PWAs |
| Backend and APIs | Node.js, Spring Boot, .NET MVC, Java RMI, REST, GraphQL, webhooks, OAuth 2.0, WebAuthn passkeys, microservices |
| Data | PostgreSQL, MySQL, MongoDB, Supabase, Cloudflare D1 and KV |
| Cloud and delivery | Cloudflare Workers, AWS, Azure, Docker, Linux, GitHub Actions, CI/CD, Vercel, Maven |
| AI and voice | Claude API, Gemini API, Groq, Ollama, Workers AI, ElevenLabs, SIP, Web Speech API |
| Business platforms | Intercom Fin, Zendesk, HubSpot, monday.com, Salesforce, DocuSign IAM, Telegram and Lark bots |
| Testing | Vitest, JUnit, user acceptance testing, migration validation |
| Languages I speak | English (fluent), Mandarin (lower intermediate), Bahasa Malaysia (basic) |

## Education

**BSc (Honours) in Computing in Cloud Computing**, Dundalk Institute of Technology, Ireland, 2025. First-class marks in the final-year project (74%) and Cloud Architecture (70%).

**BSc in Computing (software development)**, Dundalk Institute of Technology, 2024. Pass with Merit, with first-class marks in Data Analysis for Computing (81%) and the Software Project (71%).

## Get in touch

I’m open to full stack developer, forward deployed engineer, solutions engineer, integration engineer and AI engineer roles, whether remote, hybrid or on-site. Email me at [cheephengcheepheng@outlook.com](mailto:cheephengcheepheng@outlook.com) or connect on [LinkedIn](https://www.linkedin.com/in/chee-pheng-ng-9557351ba/).
