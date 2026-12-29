# Dmytro Baltak: CV

Senior Software Engineer · Product, LLMs & AI Agents · Netherlands (Amsterdam area)

Dutch national · no visa sponsorship needed

Senior software engineer (full-stack, product-minded) with 15+ years of shipping web products, now building LLM agents end to end: the agent’s tools, prompts, guardrails and evals, the product UI around it, and the cloud it runs on. At VEED (generative-AI video) I shipped ten product launches, including two MCP integrations that bring the product into AI assistants, and features built on video, image and audio generation models. On my own I designed and run a multi-tenant multi-agent assistant with evals and prompt-injection defences, in daily use. Before that, at Mediahuis, I led development of telegraaf.nl (~40M monthly visits) and led the migration of the group’s video platform for 30+ news brands to AWS serverless. I use AI coding agents every day and build the guardrails around them: context, specs, tests and reviewer agents.

## Experience

### Senior Software Engineer, VEED

Amsterdam (hybrid) · Sep 2025 – present

generative-AI video platform

- Shipped ten product launches, owning most end to end, from scope and UX decisions to release, as technical lead on the larger ones. I split the work, built across frontend and backend on a multi-model generation platform, and shipped with product analytics and cost tracking.
- MCP and AI-assistant integrations: built and led two MCP integrations that bring the product into AI assistants such as ChatGPT apps; both passed the platforms’ app reviews, and the first reached thousands of monthly users.
- Generative AI: integrated video, image, audio and music generation models into customer-facing features: each model’s capabilities and settings, long-running generation workflows, and the UX around them.
- Growth, SEO and web performance: built and co-led SEO landing pages with free AI tools and the micro-app rollout, from CMS content modelling to launch; these pages reached #1 on Google for core AI-video searches while the site’s weekly new visitors grew ~45% in about two months. I improved page speed and Core Web Vitals, made the site readable by AI search and agents, and made a CMS major-version migration about 8× faster with an upstream open-source fix.
- Won the company hackathon (Jul 2026) with an agentic video editor.
- Author and maintainer of open-source integrations that connect the product to workflow-automation tools and AI agents. Built my own AI coding-agent workflow (skills, specs, parallel reviewer agents) that takes a ticket from brief to reviewed pull request.

Stack: TypeScript, Node.js, MCP, generative AI models, AI coding agents, technical SEO

### Lead Software Engineer, Mediahuis

Amsterdam / Antwerp · May 2016 – Sep 2025

publisher of De Telegraaf, one of the largest Dutch news sites

- Led development, maintenance and web performance of the new telegraaf.nl web application (React, Next.js, GraphQL), ~40M monthly visits.
- Led and completed the migration of the group’s video platform (live streaming and player configuration for 30+ news brands in five countries) from Python/Django to AWS serverless in TypeScript/Node.js (Lambda, SQS, DynamoDB, Cognito; Terraform, CDK), improving scalability and cutting running costs.
- Led and mentored the full-stack team, onboarded junior and medior engineers, and turned stakeholder needs into clear requirements.

Stack: React, Next.js, GraphQL, TypeScript, Node.js, AWS serverless, Terraform, CDK

### Senior Frontend Developer, DEGIRO

Amsterdam · Jul 2015 – May 2016

online brokerage platform

- Modernised a legacy online-broker front end (Angular, ES6, Webpack) and built its unit and end-to-end test suites.

Stack: Angular, ES6, Webpack, Karma, Mocha, Protractor

### Full Stack / Frontend Developer and Mentor, software outsourcing companies

Ukraine · Jan 2010 – Jul 2015

web applications for international clients

- Front-end and full-stack roles for international clients, from jQuery and Backbone.js to Angular.
- Mentored developers at GoIT, a Ukrainian IT school.

## Projects

### Personal multi-agent assistant system (own design, in daily use)

personal · private repository · since Mar 2026 · private: no public source

- 27 AI agent sessions behind 13 channels: Telegram, WhatsApp, voice satellites, a wearable pendant, Home Assistant. Multi-tenant: each person gets their own private agents and data. It handles calendar, mail, finance, research and home control.
- Agent swarm: a dispatcher, workers, reviewers that never share the author’s context, a stronger-model check and a landing lane. 8,800+ reviewed changes have landed since Jun 2026.
- Spec-first and eval-driven: event storming leads to executable Given-When-Then specs (69 spec projects, 1,500+ test files). Retrieval quality is measured daily (recall@5), and memory extraction is evaluated against hand-marked sets.
- Security by design: untrusted web pages and mail are read only by isolated reader agents (prompt-injection defence), and a passkey vault means agents never hold passwords.

Stack: multi-agent orchestration, evals, Given-When-Then specs, prompt-injection defence, git

## Skills

- AI & agents: LLM agents and tool calling, multi-agent orchestration, evals (golden sets, LLM-as-judge, tool-call accuracy), MCP servers, prompt and context engineering, structured outputs, guardrails and prompt-injection defence, hybrid retrieval, generative video, image and audio models, Anthropic and OpenAI APIs, AI coding agents and agent skills
- Product engineering: TypeScript, JavaScript, React, Next.js, Node.js, GraphQL (Apollo, Relay), Python, Django, Strapi, design systems, Storybook, technical SEO and Core Web Vitals, Amplitude, Sentry
- Cloud & quality: AWS serverless (Lambda, DynamoDB, SQS, Cognito, SAM, CDK), Terraform, Docker, Temporal, GitLab CI/CD, Jest, end-to-end testing, BDD / Gherkin

## Languages

- English (fluent)
- Russian (fluent)
- Dutch (basic)

## Education

- Computer Science programme, Computer Academy “Step”, Odesa, 2007–2011
- Bachelor of Marketing, VMURoL “Ukraine”, Odesa, 2007–2011

PDF: [dmytro-baltak-cv.pdf](https://baltak.dev/dmytro-baltak-cv.pdf)

---
Sources for every claim: https://baltak.dev/run.md · https://baltak.dev/claims.json
Canonical: https://baltak.dev/cv/ · Updated: 2026-12-13
