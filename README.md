<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img src="assets/header-light.svg" width="100%" alt="Ng Chee Pheng, full stack developer in Johor Bahru, Malaysia: “I connect the tools your customers and teams already use.” Beside it, a switchboard of cables between systems I’ve connected: Zendesk to Intercom Fin, HubSpot and monday.com, ElevenLabs and Zendesk Talk, Telegram and Lark to support agents, and field crews to payroll.">
</picture>
</p>

I’m a full stack developer working directly with clients across Asia on CRM integrations, migrations and AI-powered support for brands including Toys“R”Us Asia, Jackery and Shokz, from discovery and statements of work to training and handover. In my own time I build AI agents and backends that have to hold up, and I publish how well they work.

My portfolio, **[cheepheng.github.io](https://cheepheng.github.io)**, lets you try every project below and see its test results. You can also [download my CV](https://portfolio.doctorwilddoctorwild.workers.dev/Ng_Chee_Pheng_CV.pdf).

## Projects you can try

Personal projects. Click a picture to open the demo.

<table>
<tr>
<td width="50%" valign="top">
<a href="https://cheepheng.github.io/#/integrations/flagdown"><img src="assets/demo-flagdown.jpg" width="100%" alt="Flagdown: a map of Johor Bahru and Singapore full of cars, beside a table comparing the average wait under each way of dispatching"></a>
<p><b><a href="https://cheepheng.github.io/#/integrations/flagdown">Flagdown</a></b>: ride-hailing dispatch in Go on the real roads of Johor Bahru and Singapore. Matching everyone waiting together cuts the average rush-hour wait by <b>27%</b> against sending the nearest car, over 40 simulated rush hours in CI. As a gRPC service in Kubernetes, it takes <b>100 ride requests a second</b> without ever sending a car to two riders.</p>
<p><sub>Go, gRPC, Docker, Kubernetes, WebAssembly, GitHub Actions. <a href="https://github.com/CheePheng/Flagdown">Code on GitHub</a></sub></p>
</td>
<td width="50%" valign="top">
<a href="https://cheepheng.github.io/#/ai/by-the-book"><img src="assets/demo-by-the-book.jpg" width="100%" alt="By the Book: 102 of 150 cases solved against 76, above a conversation in which the standard agent makes up an address and By the Book finds the real one"></a>
<p><b><a href="https://cheepheng.github.io/#/ai/by-the-book">By the Book</a></b>: a customer service agent that checks every offer and every change against the company’s written policy before it goes out. On 150 cases of Sierra’s public tau-bench 2.0 that nobody had looked at, it solves <b>102, against 76</b> for the standard agent on the same small model (95% range of the gain: 9 to 26 points). The gain comes from the phone company’s cases. The demo plays back two recorded conversations.</p>
<p><sub>Python, gpt-oss-20b, llama.cpp, pytest, React, TypeScript</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://cheepheng.github.io/#/integrations/first-byte"><img src="assets/demo-first-byte.jpg" width="100%" alt="First Byte: “What happens when you press Enter?”, a clock at 585 thousandths of a second, and a running track with one lane for each trip to a server"></a>
<p><b><a href="https://cheepheng.github.io/#/integrations/first-byte">First Byte</a></b>: what happens when you press Enter? A web address runs a relay from the root servers to the first byte of its page, with DNS, TLS 1.3 and HTTP written by hand. Three switches show how <b>992 ms</b> could become <b>36</b>. At the other end stands a small invented shop with five guards. Its web firewall sat one test on public lists: it stopped <b>99.7% of 73,924 attacks</b> and turned away 0.31% of normal requests by mistake. Try to get past it.</p>
<p><sub>TypeScript, DNS, TLS 1.3, Web Crypto, Cloudflare Workers, Durable Objects, SQLite, Terraform. <a href="https://github.com/CheePheng/FirstByte">Code on GitHub</a></sub></p>
</td>
<td width="50%" valign="top">
<a href="https://cheepheng.github.io/#/integrations/night-shift"><img src="assets/demo-night-shift.jpg" width="100%" alt="Night Shift: the terminal of a shop’s server at three in the morning, beside what a customer sees: “Your connection isn’t private”"></a>
<p><b><a href="https://cheepheng.github.io/#/integrations/night-shift">Night Shift</a></b>: a small online shop breaks <b>five times</b> in one night, and you’re on call. On every push, CI sets it up from nothing on three Ubuntu servers and breaks it while customers keep buying. Each time a phone rings, and the commands from the runbook repair it. Then the shop’s server is deleted with its disk, and a new one has to open with <b>every order</b>. The demo runs a real Linux server in your browser: repair it in the terminal, or watch how it’s done.</p>
<p><sub>Ubuntu, Ansible, Nginx, Apache, PHP, MySQL, Redis, Jenkins, Prometheus, Bash, Terraform, WebAssembly. <a href="https://github.com/CheePheng/NightShift">Code on GitHub</a></sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://cheepheng.github.io/#/ai/late-check-in"><img src="assets/demo-late-check-in.jpg" width="100%" alt="Late Check-in: a street of twelve houses at night, above a guest’s phone with the answer, a logbook of the agent’s steps, and a note for the morning"></a>
<p><b><a href="https://cheepheng.github.io/#/ai/late-check-in">Late Check-in</a></b>: an AI agent at the night desk of twelve invented holiday homes. It finds the answer in each home’s house book, keeps the door codes safe and wakes a person only when it can’t wait. On 120 new conversations, written by another AI, it gets <b>104 right, against 89</b> for a plain chatbot with the same model, books and rules. On every push, CI kills its workers at random while 120 guests write, and each guest still gets exactly one right answer. The demo runs the real Python in your browser, with recorded AI answers.</p>
<p><sub>Python, LangGraph, FastAPI, Redis, Milvus, n8n, Nginx, Vue, WebAssembly. <a href="https://github.com/CheePheng/LateCheckIn">Code on GitHub</a></sub></p>
</td>
<td width="50%" valign="top">
<a href="https://cheepheng.github.io/#/integrations/moving-day"><img src="assets/demo-moving-day.jpg" width="100%" alt="Moving Day: a berth permit in an old Lotus Notes window beside the same record in the new database, and between them a checker that has found a wrong fee"></a>
<p><b><a href="https://cheepheng.github.io/#/integrations/moving-day">Moving Day</a></b>: a data migration in C#. An invented harbour office leaves Lotus Notes for SQL Server, and nothing may get lost. CI kills workers at random and cuts off the database while <b>41,000 records</b> move, and a checker with its own code then accounts for every record and file. To test the checker, CI hides <b>440 mistakes</b>, and it has to find them all. The demo runs the real C# in your browser.</p>
<p><sub>C#, .NET 10, Blazor, SQL Server, Azurite, Terraform, Prometheus, Grafana, Elasticsearch. <a href="https://github.com/CheePheng/MovingDay">Code on GitHub</a></sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://cheepheng.github.io/#/ai/hold-the-page"><img src="assets/demo-hold-the-page.jpg" width="100%" alt="Hold the Page: a wall of 48 small web pages with photos of cats, some of them still being written, and four workers above it that you can stop"></a>
<p><b><a href="https://cheepheng.github.io/#/ai/hold-the-page">Hold the Page</a></b>: a Laravel queue with an Angular dashboard. An AI writes the web pages of 48 invented shops. Before one goes online, <b>seventeen checks</b> in plain code read it beside the shop’s fact sheet. On every push, CI kills queue workers at random while <b>1,000 pages</b> are made, and none is lost or goes online twice. The demo runs the real Laravel in your browser, with recorded AI answers.</p>
<p><sub>PHP 8.5, Laravel 13, Angular 22, MySQL, Redis, PHPUnit, WebAssembly. <a href="https://github.com/CheePheng/HoldThePage">Code on GitHub</a></sub></p>
</td>
<td width="50%" valign="top">
<a href="https://cheepheng.github.io/#/integrations/seat-rush"><img src="assets/demo-seat-rush.jpg" width="100%" alt="Seat Rush: a concert seat map with 262 seats left, and a message that the bank timed out but the seat is still held"></a>
<p><b><a href="https://cheepheng.github.io/#/integrations/seat-rush">Seat Rush</a></b>: a concert-ticket rush where you race 3,000 bots for 432 seats. The Java engine <b>never sells a seat twice or charges anyone twice</b>, even when the bank times out mid-payment. On every push, CI runs its 266 tests on PostgreSQL 18 and plays a whole show in its native image.</p>
<p><sub>Java 25, Spring Boot 4.2, PostgreSQL 18, GraalVM native image, Testcontainers. <a href="https://github.com/CheePheng/SeatRush">Code on GitHub</a></sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://cheepheng.github.io/#/ai/ask-the-shelf"><img src="assets/demo-ask-the-shelf.jpg" width="100%" alt="Ask the Shelf: “How much are eggs in JB?” answered with a typical price of RM 13.50 and a price chart"></a>
<p><b><a href="https://cheepheng.github.io/#/ai/ask-the-shelf">Ask the Shelf</a></b>: answers questions about grocery prices in Malaysia, in English or Malay, from 46.6 million government survey prices. The model only writes a checked plan and never sees a price. On 54 test questions it gets <b>49 right, against 24</b> for the same model writing SQL.</p>
<p><sub>TypeScript, Python, DuckDB, Cloudflare Workers, Workers AI. <a href="https://github.com/CheePheng/AskTheShelf">Code on GitHub</a></sub></p>
</td>
<td width="50%" valign="top">
<a href="https://cheepheng.github.io/#/integrations/bothways"><img src="assets/demo-bothways.jpg" width="100%" alt="Bothways: a sales CRM and a project board side by side, kept in sync, above a list of things that can go wrong"></a>
<p><b><a href="https://cheepheng.github.io/#/integrations/bothways">Bothways</a></b>: a two-way sync between a sales CRM and project boards that stays correct through repeated, late and lost webhooks, rate limits, outages, crashes and clashing edits. A deterministic simulator runs <b>2,000 random failure scenarios</b> with no duplicates or lost edits, and you can switch off each protection to see what breaks.</p>
<p><sub>TypeScript, React, Vitest, fast-check, Cloudflare Workers. <a href="https://github.com/CheePheng/Bothways">Code on GitHub</a></sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://cheepheng.github.io/#/ai/countercheck"><img src="assets/demo-countercheck.jpg" width="100%" alt="Countercheck: an in-tray of supplier invoices beside one invoice whose bank details have changed"></a>
<p><b><a href="https://cheepheng.github.io/#/ai/countercheck">Countercheck</a></b>: an accounts-payable assistant. A model reads each invoice and quotes the page for every field; code checks the quotes, matches invoices to purchase orders and deliveries, and posts each approval exactly once. It gets <b>28 of 28</b> test invoices right with no false approvals, where a template parser reads 7.</p>
<p><sub>Python, TypeScript, pydantic, Cloudflare Workers, Workers AI. <a href="https://github.com/CheePheng/Countercheck">Code on GitHub</a></sub></p>
</td>
<td width="50%" valign="top">
<a href="https://cheepheng.github.io/#/ai/support-desk"><img src="assets/demo-support-agent.jpg" width="100%" alt="The Obverse support agent: a customer’s return started in the chat, beside every step the agent took to answer"></a>
<p><b><a href="https://cheepheng.github.io/#/ai/support-desk">Obverse support agent</a></b>: a support chat for an invented online store that answers with sources, looks up orders, starts returns and hands over to a person when it should. The rules live in code, every reply is checked before it’s sent, and it can’t be talked into a refund. With Gemma 4 26B it passes <b>49 of 53</b> practice chats, against 36 for Mistral Small 3.1.</p>
<p><sub>TypeScript, React, Cloudflare Workers, D1, Workers AI</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://cheepheng.github.io/#/ai/incident-lens"><img src="assets/demo-incidentlens.jpg" width="100%" alt="IncidentLens: “An AI that works out why a website broke”, with a recorded investigation of a slow checkout to replay"></a>
<p><b><a href="https://cheepheng.github.io/#/ai/incident-lens">IncidentLens</a></b>: an agent that works out why a website is slow or failing through ten read-only MCP tools, then writes a root-cause report with every quote checked against the data. On seven simulated incidents it finds the cause in <b>five</b> and ignores a prompt injection planted in the logs. Every recorded run is published, right or wrong.</p>
<p><sub>TypeScript, MCP, Cloudflare Workers, Workers AI, Durable Objects. <a href="https://github.com/CheePheng/IncidentLens">Code on GitHub</a></sub></p>
</td>
<td width="50%" valign="top">
<a href="https://cheepheng.github.io/#/showcase"><img src="assets/demo-website-showcase.jpg" width="100%" alt="Nine of the twelve sites in the website showcase, as small screenshots"></a>
<p><b><a href="https://cheepheng.github.io/#/showcase">Website showcase</a></b>: twelve motion-design websites I’ve built, from three.js product scenes to shoppable lookbooks, running live inside my portfolio with desktop, tablet and phone views.</p>
<p><sub>TypeScript, React, three.js, Web Components, Tailwind CSS, Web Animations API</sub></p>
</td>
</tr>
</table>

### Also

- **[Sunvest Group website](https://sunvestgroup.my)**, client work: I expanded a trilingual site for a Malaysian solar group to 42 pre-rendered pages, with 12 automated checks in CI, including SEO and sources.<br><sub>Astro, CI/CD</sub>
- **[KinshipPro](https://kinshippro.vercel.app/)**: an installable Chinese kinship calculator with an offline database of 200+ terms, voice input and text-to-speech. [Code on GitHub](https://github.com/CheePheng/KinshipPro).<br><sub>React, TypeScript, PWA</sub>
- **[PartyAI](https://github.com/CheePheng/PartyAI)**: 10+ pass-and-play party games with AI-generated prompts, private turns, scoring and accessibility settings.<br><sub>React, TypeScript, Gemini API</sub>
- **[AdCopyGen](https://github.com/CheePheng/AdCopyGen)**: ad copy in eight formats and eight tones, with structured JSON output, retry handling and saved favourites.<br><sub>Next.js, TypeScript, Groq API</sub>
- **[Huang Furniture](https://cheepheng.github.io/huang-furniture/)**: a responsive website for a luxury furniture shop, in Chinese and English.<br><sub>HTML, CSS, JavaScript</sub>

## Client work

*Full Stack Developer (Client Facing), May 2026 to now, remote*

I’m on the team that delivers Intercom Fin, HubSpot, Docusign and Sumsub for clients across Asia. I run discovery, write statements of work and estimates, build prototypes, demos and integrations, and see them through testing, training and handover.

<img src="assets/cable-red.svg" width="12" height="12" align="center" alt="">&nbsp; **Zendesk to Intercom Fin migration for Toys“R”Us Asia.** I turned a colleague’s copy script into a full Node.js migration tool, with 20 parallel workers, customer import and a copy checker, that moved **all 407,871 tickets** since 2019 with their full history and **210,000+ customers** into the live workspace, with zero failures in the final run. I mapped 24 ticket types, 273 fields and 143 tags and verified all 73 pilot tickets. In December I took over the technical side from the project lead as Toys“R”Us Thailand went live: I built the Fin workflows that turn new chats into tickets and close resolved ones, and traced the email faults reported after go-live.

<img src="assets/cable-orange.svg" width="12" height="12" align="center" alt="">&nbsp; **Two-way HubSpot and monday.com sync, with a Deal Cockpit.** Built and deployed on Cloudflare Workers for our own sales team, it keeps **94,000+ contacts**, 28,000+ companies and 8,600+ deals in step across four boards with signed webhooks, retries and daily reconciliation, and it imported 29,000+ historical activities in one run with zero failures. The embedded React Deal Cockpit adds KPI and Kanban views, live HubSpot search, and editing for deal associations and line items. It’s backed by **4,700+ automated tests**.

<img src="assets/cable-green.svg" width="12" height="12" align="center" alt="">&nbsp; **Multilingual voice AI for Jackery.** I designed a voice AI that answers after-hours and overflow calls in Japanese, English and European languages through ElevenLabs and Zendesk Talk, with a Cloudflare Workers layer for order, shipping and return lookups, and hands calls to an agent over SIP with the Zendesk ticket’s context. Also an in-app chat that connects Jackery’s own UI to Intercom Fin’s Agent API, escalating to Zendesk.

<img src="assets/cable-blue.svg" width="12" height="12" align="center" alt="">&nbsp; **Intercom Fin on Telegram and Lark.** Built on Cloudflare Workers, with two-way handoff between the bot and support agents, plus demos of database-backed email replies and booking.

**Docusign IAM Bootcamp.** I built Course 2 of a Docusign IAM Bootcamp run with Docusign for its customers in Singapore and reviewed by Docusign’s solution engineers: the training deck and a vendor onboarding demo that follows one journey from request intake to eSignature and agreement management, across Workflow Builder, Agreement Desk and Agreement Manager. I’ve since taken over Course 1 as well, for the first run, planned for January 2027. I passed both Docusign IAM certifications within two months of starting on Docusign.

**Presales, plans and training.** I led a client’s HubSpot onboarding training (seven two-hour sessions), and wrote the technical plan and 40 person-day estimate for a robotics company’s n8n integration of HubSpot, Lark and Kingdee Cloud, which the client accepted pending its internal approval. I’ve written statements of work for Docusign IAM workflows and a HubSpot CRM integration, co-written a Singapore hotel’s statement of work and 16-week plan for Fin across web chat, WhatsApp, Facebook, Instagram and email, attended the briefing for a GenAI virtual-assistant tender and written our follow-up technical questions, answered a payments company’s questions on Intercom security and data residency, been the technical contact for a Singapore home-services platform’s Fin rebooking proof of concept, built an ElevenLabs voice demo for a Taipei hotel, and helped prepare Shokz’s business case and demo for Fin for Salesforce. I also worked our booth with Intercom Fin at TOKEN2049 Singapore.

## Before that, at PGL Vision

*Full Stack Developer, June 2025 to April 2026, Kuantan, Pahang*

<img src="assets/cable-yellow.svg" width="12" height="12" align="center" alt="">&nbsp; I built two internal React and TypeScript apps that replaced paper records with same-day production and maintenance reporting:

- **Field production and crew time log**, with offline data entry, role-based access, validation, and PDF and CSV exports for operations and payroll.
- **Equipment inspection and maintenance**, a multilingual app for pre-start checklists and photo records of defects, with downtime tracking, maintenance schedules and fleet dashboards.

## Skills

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/skills-dark.svg">
  <img src="assets/skills-light.svg" width="860" alt="Icons for TypeScript, JavaScript, Java, Go, Python, PHP, C#, Bash, React, Next.js, Angular, Vue, Astro, Tailwind CSS, Electron, Node.js, Spring, Laravel, .NET, FastAPI, GraphQL, Cloudflare, Cloudflare Workers, PostgreSQL, MySQL, Redis, MongoDB, Supabase, Elasticsearch, Docker, Kubernetes, Nginx, Terraform, Ansible, AWS, Azure, Linux, Jenkins, GitHub Actions, Prometheus, Grafana and Vitest.">
</picture>
</p>

| Area | What I use |
| --- | --- |
| Programming languages | TypeScript, JavaScript, Java, Go, Python, C#, SQL, PHP, C++, Bash |
| AI and agents | LLM agents and tool calling, LangGraph, evals, RAG, vector databases (Milvus), MCP, structured outputs, document extraction, voice agents, with Workers AI, Claude API, Gemini API, Groq, Ollama and ElevenLabs |
| Frontend | React, Next.js, Angular, Vue, Astro, Vite, Tailwind CSS, shadcn/ui, Motion, three.js, Preact, Zustand, Electron, Ionic, WebAssembly, Web Speech API, PWAs, Blazor |
| Backend and APIs | Node.js, Spring Boot, Laravel, FastAPI, ASP.NET Core MVC, EF Core, gRPC, REST, GraphQL, webhooks, OAuth 2.0, WebAuthn passkeys, SIP, microservices |
| Data | PostgreSQL, MySQL, SQL Server, Redis, Elasticsearch, DuckDB, MongoDB, Supabase, Firebase, Cloudflare D1 and KV |
| Cloud and delivery | Cloudflare Workers and Durable Objects, Docker, Kubernetes, Terraform, Ansible, AWS, Azure, Vercel, Linux, Nginx, Apache, Jenkins, GitHub Actions, CI/CD, GraalVM native image, Maven |
| Networks and security | DNS, TCP, TLS 1.3, HTTP, caching, web firewall (WAF) rules, rate limiting, bot detection, client certificates (mTLS) |
| Testing and monitoring | Vitest, pytest, JUnit, PHPUnit, Testcontainers, Playwright, test-driven development, property-based testing, fuzzing, load testing, user acceptance testing, migration validation, Prometheus, Grafana |
| Business platforms | Intercom Fin, Zendesk, HubSpot, monday.com, Docusign IAM, n8n, Salesforce, Sumsub, Asana, Telegram and Lark bots |
| Languages I speak | English (fluent), Mandarin (conversational, used daily at work), Bahasa Malaysia (basic) |

## Certifications and courses

The certificates from Docusign, Intercom and Asana are in my English name, Matthew Ng.

- **[Certified Docusign IAM Implementation Consultant](https://verify.skilljar.com/c/p5ihdid6x8p5)**, Docusign, 2026
- **[Certified Docusign IAM Integration & Extension Developer](https://verify.skilljar.com/c/f7m3cp8qw8x4)**, Docusign, 2026
- **[Building with the Claude API](https://academy.claude.com/verify/2b64cf932757282a3df16ded98efa2d9)** (course), Anthropic, 2026
- **[Deploying Claude Enterprise with confidence](https://academy.claude.com/verify/b09e2d73ddde52687771cb41ced8ec11)** (course), Anthropic, 2026
- **[Building effective human-agent teams](https://academy.claude.com/verify/56b02826d63f90ab1cd0e0c10614242d)** (course), Anthropic, 2026
- **[Design and Build Agentic Systems](https://oaiacademy.credential.net/c861667b-cf18-42de-ac1d-c27ca4031bc2)** (course), OpenAI, 2026
- **[Designing and implementing a conversational framework for support teams](https://credentials.intercom.com/841a218f-8d18-49b3-b556-cc59fc6b137b)** (course), Intercom, 2026
- **[Delivering a world-class customer support experience](https://credentials.intercom.com/3deee513-401e-4820-8824-1707aef96bd6)** (course), Intercom, 2026
- **[Asana Foundations](https://certifications.asana.com/2375d5d0-2c4f-4e54-a0e3-157abdfe011c)** (skill badge) and **Asana Partner Foundations** (9 courses), Asana, 2026
- **Make Partner Sales Training**, Make, 2026

## Education

**BSc (Honours) in Computing in Cloud Computing**, Dundalk Institute of Technology, Ireland, 2025. First-class marks in the final-year project (74%) and Cloud Architecture (70%).

**BSc in Computing (software development)**, Dundalk Institute of Technology, 2024. Pass with Merit, with first-class marks in Data Analysis for Computing (81%) and the Software Project (71%).

## Get in touch

I’m open to full stack developer, forward deployed engineer, solutions engineer, integration engineer and AI engineer roles, remote or hybrid in Malaysia or Singapore. Email me at [cheephengcheepheng@outlook.com](mailto:cheephengcheepheng@outlook.com), connect on [LinkedIn](https://www.linkedin.com/in/chee-pheng-ng-9557351ba/), or [download my CV](https://portfolio.doctorwilddoctorwild.workers.dev/Ng_Chee_Pheng_CV.pdf).
