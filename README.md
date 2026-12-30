# Marc Heffner

**Marketing executive. AI product builder. Business problem solver.**

I build teams, grow businesses and put AI to work. As a fractional CMO and entrepreneur, my work spans healthcare, marketing, SaaS and business operations.

Beyond developing products like [Kaxori](https://kaxori.com) and the [NuParadym NXST LEAP ROI Calculator](https://nuparadym.com/nxst-leap-roi-calculator/), I run a private AI workspace that brings specialized agents, cloud and local language models, a RAG knowledge system and my everyday business tools together. I use AI for everything from research and analytics to creative production, software development and workflow automation.

My test is simple: Does it solve a real problem, improve the work and deliver measurable value?

## What I'm building

### [Kaxori](https://kaxori.com) | AI-powered career technology

Getting a job shouldn't require becoming an expert in applicant tracking systems. I founded Kaxori to help professionals understand how their experience aligns with an opportunity and develop stronger résumés and cover letters without inventing qualifications.

The platform brings together AI-assisted document development, ATS analysis, SignalIQ recommendations and evidence-based optimization. The person stays in control of what gets submitted.

I'm also developing Kaxori's marketing intelligence capabilities, including customer acquisition, analytics, search visibility and AI-driven discovery.

### [NuParadym NXST LEAP ROI Calculator](https://nuparadym.com/nxst-leap-roi-calculator/) | Healthcare ROI and operational intelligence

What happens to a dental practice or healthcare organization when you improve an operational workflow? What is the financial impact, and what assumptions are driving it?

The NuParadym NXST LEAP ROI Calculator helps dental and healthcare leaders explore the potential financial and operational impact of AI adoption, model different scenarios and evaluate opportunities for improvement.

**[Try the live NXST LEAP ROI Calculator](https://nuparadym.com/nxst-leap-roi-calculator/)**

## Projects in development

The following projects started as tools for my own use, research or experimentation. Several are in beta testing, and I'm considering making them publicly available once I've tested them and feel they're ready. For now, their source code remains private.

### My private AI workspace | More than one assistant

I work with a growing network of private AI agents in my own environment. Rather than asking one AI to do everything, I'm building a system where different agents focus on different parts of the work and an orchestrator helps coordinate them.

Think of it as a small digital team. Each agent has a job, and I have scoreboards and dashboards to help me keep track of projects, priorities, progress and what still needs attention.

Some of the jobs these agents support include:

- Research, source verification and business intelligence.
- Marketing performance, growth scoreboards and executive reporting.
- Content development, editorial reviews and knowledge management.
- Project tracking, workflow coordination and recurring tasks.
- File organization, storage analysis and disk space management.

The system continues to evolve as I identify new challenges, improve workflows and add specialized agents. I remain responsible for the decisions, priorities and quality of the work.

**AI orchestration architecture (public overview)**

```mermaid
flowchart TD
    A["Business objectives & requests"] --> B["Orchestrator / command center"]
    B --> C["Research & intelligence"]
    B --> D["Content & creative"]
    B --> E["Engineering & operations"]
    C --> F["Shared RAG knowledge"]
    D --> F
    E --> F
    C --> G["Cloud & local LLMs"]
    D --> G
    E --> G
    G --> H["Approved tools & integrations"]
    F --> I["Evidence & quality review"]
    H --> I
    I --> J["Human approval & scoreboards"]
    J --> K["Reports, products & actions"]
    J -. "Feedback" .-> B
```

This is the operating model I'm developing around my existing agent and knowledge-system foundations. Individual integrations and automated handoffs are at different stages of validation. Human approval is retained for important actions and releases.

### My RAG system | Making years of knowledge useful again

I have a private retrieval-augmented generation (RAG) system operating in my own environment to help me work with my accumulated research, business documents, strategies, project records and knowledge bases.

Instead of starting from scratch every time I ask an AI a question, I can draw on relevant information from my own knowledge base. That helps with research, content development, strategic planning, product development and business decisions.

I'm continuing to expand how the system organizes, indexes and retrieves information across my projects. The goal is to build a useful institutional memory that can support my work over time, with sensitive personal information excluded from retrieval and sources checked when accuracy matters.

**PhylaxRAG | Knowledge retrieval architecture (public overview)**

```mermaid
flowchart TD
    A["Approved research & business documents"] --> B["Ingestion, metadata & duplicate checks"]
    B --> C["Indexed knowledge base"]
    B --> D["Embeddings / vector index"]
    E["Question or agent request"] --> F["Hybrid keyword & semantic retrieval"]
    C --> F
    D --> F
    F --> G["Relevant evidence & source references"]
    G --> H["Local or approved cloud LLM"]
    H --> I["Grounded answer, brief or analysis"]
    I --> J["Human review & application"]
```

My local-first PhylaxRAG foundation uses document ingestion, ChromaDB vector storage and hybrid retrieval to help connect my AI workflows to relevant source material. The diagram simplifies the architecture for public viewing; internal data, access details and proprietary implementation are not included.

### AI-assisted storage and data management | Getting my digital house in order

Years of business projects, research, photographs and backups can create quite a digital mess. Why not put AI to work on that problem, too?

I'm using AI-assisted tools and developing workflows to monitor storage across multiple drives and cloud locations, identify duplicate files, understand what's consuming disk space and improve how information is organized.

The work includes mapping file inventories, reviewing backup coverage, recommending consolidation and identifying opportunities to reclaim storage. I'm working toward more continuous monitoring, with human review before important files are moved or removed.

It's another example of how AI can solve an everyday problem, not just write an email or generate a report.

### Dental CMO Co-Pilot | Applied AI for healthcare marketing

Having led marketing across multi-location healthcare organizations, I know how much time teams spend creating content, answering recurring questions and coordinating campaigns.

This exploratory project brings healthcare marketing knowledge, brand guidelines and AI-assisted workflows together, with privacy-conscious design and human review built into the approach.

### Kaxori Job Scout 2 | Finding the right opportunities

Finding opportunities is easy. Finding opportunities that actually fit is a different challenge.

Job Scout 2 is a career intelligence initiative under the Kaxori umbrella. It is designed to research employers, verify opportunities against official sources, identify relevant openings and evaluate fit against professional experience and defined criteria.

It is being developed as a research and decision-support tool, not an automated job application system.

### Hyper Drift | What happens when you build something just for fun?

I wanted to see how far AI-assisted development could take a creative idea outside my usual business work.

Hyper Drift is an original browser-based space adventure that combines arcade flight, exploration, combat, resource management and colony building. Building it has been an exercise in game design, user experience, visual storytelling, sound, software testing and iterative development.

Not every project needs a business case. Sometimes curiosity is a good enough reason to build something.

## Cloud and local LLMs | The right model for the job

I work with both cloud-based and locally hosted large language models (LLMs). I don't believe one model is the right answer for everything.

My cloud-based toolkit includes OpenAI's ChatGPT and Codex, Anthropic's Claude and Google's Gemini. I use these platforms for everything from research and complex reasoning to product development, content creation and software development.

I also run local LLMs on my own hardware using Ollama and Open WebUI, including models from the Qwen, Granite and Nemotron families.

Why run models locally?

- Reduce reliance on paid cloud inference for recurring or high-volume tasks.
- Keep appropriate internal workloads and data within my own environment.
- Experiment with different models without relying on a single provider.
- Evaluate model performance, resource requirements, response quality and speed.
- Support my AI agents, RAG knowledge system and automated workflows.

I'm continually evaluating which workloads belong in the cloud and which can be handled locally. The goal is to improve efficiency, manage operating costs and maintain the quality of the work, rather than simply use the largest or newest model available.

## My AI-powered business and marketing hub

AI is much more useful when it works with the tools I already use. I'm connecting my AI workspace to the applications that support my businesses, from marketing and creative production to analytics, research and project management.

Depending on the task, I use connectors, APIs, agent-assisted workflows or AI alongside the application's native tools. I don't need every application to have its own AI assistant. I need the tools to work together.

| Business function | Some tools I work with | How AI supports the work |
| --- | --- | --- |
| Creative and design | Adobe Photoshop, Lightroom, Canva | Image editing, creative development, graphics and brand consistency |
| Video production | Adobe Premiere Pro, Riverside.fm, OpusClip | Video recording, editing, AI-assisted short-form clips and content repurposing |
| Marketing and CRM | GoHighLevel, HubSpot | Campaign development, customer journeys, lead management and marketing operations |
| Marketing intelligence | Google Analytics 4, Semrush, SpyFu, Apify | Acquisition analysis, SEO, AEO, web research, data collection and performance reporting |
| Content and publishing | WordPress, LinkedIn, YouTube, GoHighLevel | Research, editorial development, video content, distribution and publishing preparation |
| Business operations | Airtable, Google Drive, Microsoft OneDrive | Project records, scoreboards, document organization and knowledge management |
| Communications | Gmail, Outlook, Zoom | Research intake, meeting preparation, follow-up and communication workflows |
| Product development | GitHub, Supabase, Render | Product requirements, development coordination, testing and deployment workflows |

Here's what that looks like in practice. I can take a business question, use AI to research it, retrieve relevant information from my own knowledge base, develop a recommendation, prepare the supporting graphics or video, and turn that work into an executive report or marketing campaign.

The same environment can support other parts of my business, such as reviewing product performance, tracking growth against a scoreboard or organizing the files and research behind a project.

Some of these connections are already part of my daily workflows; others are being expanded. I keep human review in place for important decisions, sensitive information and what gets published.

## How I work with AI

I use AI as a development partner, not a substitute for judgment. I define the problem, establish requirements, work through design decisions, test the results and decide what is ready to ship.

- **Start with the problem.** Don't build technology looking for a reason to exist.
- **Question the output.** Verify the sources, test assumptions and challenge the results.
- **Keep people involved.** AI can accelerate the work. People remain accountable for it.
- **Measure what matters.** A working prototype is a milestone, not proof of business value.
- **Keep learning.** Experiment, test, improve and share what works.

## Some tools I work with

| Area | Tools and technologies |
| --- | --- |
| Cloud AI and development | OpenAI (ChatGPT, Codex), Anthropic (Claude), Google (Gemini) |
| Local LLMs | Ollama, Open WebUI, Qwen, Granite, Nemotron |
| Agents and knowledge systems | Multi-agent orchestration, RAG, MCP |
| Application development | JavaScript, TypeScript, Python, Next.js |
| Cloud and data | Supabase, PostgreSQL, Render, Netlify |
| Marketing intelligence | GA4, Semrush, SpyFu, Apify, CRM, attribution, SEO and AEO |
| Content and publishing | WordPress, LinkedIn, YouTube, GoHighLevel |
| Development and testing | GitHub, AI-assisted coding, version control and quality assurance |

Most of my repositories are private because they contain proprietary products, business logic or work in development. This profile shares what I'm working on without making those assets public.

## A little more about me

I'm a fractional CMO, entrepreneur, mentor and lifelong learner. My professional experience includes Fortune 500 companies, healthcare, dental service organizations, product marketing and business growth.

I believe marketing is a team sport. Building technology is no different.

**[MarcHeffner.com](https://marcheffner.com)** · **[LinkedIn](https://www.linkedin.com/in/marcheffner/)** · **[Kaxori](https://kaxori.com)** · **[DSO Marketing X](https://dsomarketingx.com)**
