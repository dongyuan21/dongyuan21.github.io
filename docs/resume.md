---
layout: resume
title: Resume
permalink: /resume/
sidebar_active: resume
resume_subtitle: English CV · Beijing
---

**Dylan Li**  
[lzyzsere@gmail.com](mailto:lzyzsere@gmail.com) · [github.com/dongyuan21](https://github.com/dongyuan21) · [Blog](https://dongyuan21.github.io/) · Beijing

## Experience & Education

| | |
| --- | --- |
| **Overseas game studio** — AI Engineer, User Growth / User Acquisition | Apr. 2026 – Present |
| **Kuaishou** — Backend Engineer, Overseas User Growth | Oct. 2020 – Apr. 2026 |
| **Sohu** — Backend Engineer, Sohu Focus | Jul. 2019 – Oct. 2020 |
| **Beijing Forestry University** — Software Engineering, M.S. | Sep. 2017 – Jul. 2019 |
| **Beijing Forestry University** — Computer Science and Technology, B.S. | Sep. 2013 – Jul. 2017 |

## Projects

### Cloud UA Agent | Creative Testing and Delivery Analysis  
*Oct. 2026 – Present*

- Independently built a cloud agent for ad optimizers. It runs creative tests on Meta and TikTok, launches ads, and collects performance data.
- Orchestrate buying tasks with pi-durable, and tune prompt caching and tool calls so multi-turn retrieval and analysis reuse the same task context.
- Built a delivery-analysis knowledge base with LLM Wiki, covering 200+ ClickHouse tables and 400+ Hive tables.
- Linked dashboard definitions of metrics such as ROI and LTV to specific tables and fields. The agent looks up the definition before choosing tables and querying.
- The agent checks metrics daily, explains anomalies in the daily report, and suggests adjustments. Optimizers can trace the analysis through read-only queries.

### Melo-Studio CLI | Batch Production of Game Ad Creatives  
*Jul. 2026 – Present*

- Independently built a CLI so an agent can reuse animation and materials from design source files, or create an editable game project from a reference video.
- The technical report records the GPT-5.6 lead: model-call cost under $1 per video, with higher gameplay-rule compliance, visual structural integrity, and internal-review acceptance than the video-generation workflow of that period. It does not represent the current level. [Technical report](https://arxiv.org/abs/2612.17416)
- Store operation sequences, animation timing, and asset references separately. Texture swaps and rhythm changes reuse the original operations; after a layout change, the result is checked again against the gameplay rules.
- Gameplay rules are described with JSON Schema and rendered frame by frame in headless Chromium. Saved projects can be replayed and exported without the model.
- Supports simulated on-device rendering and a digital human explaining from a script, with constraints on composition and visual style.

### [Brazil AI Voice-Chat App](https://finance.sina.com.cn/roll/2025-09-16/doc-infqsnvn0800913.shtml)  
*Oct. 2024 – Dec. 2025*

- Led the core interaction, shipping a safety fence, persona prompts, emotion recognition, memory retrieval, and response generation as separate layers, balancing safety and character immersion.
- Used a vector store for long-term memory, recalling highly relevant history that matches the current emotion to make the conversation warmer.
- Built a character-production workflow for voice-chat bots. AIGC generates persona images, video, and copy, then reviews and filters them automatically.
- Built a conversation-quality data pipeline from scratch. Collected likes, dislikes, retries, and exits, combined them with repetition and other low-quality signals, cleaned and bucketed them, and produced traceable versioned datasets for post-training.
- Set up monitoring for quality, latency, and failure rate, with circuit breaking and rollback.

### Kuaishou Overseas Site Rebuild and SEO  
*Sep. 2023 – Dec. 2024*

- Led the upgrade of the promo site into an immersive short-video PWA, rebuilt CSR as SSR, and raised Web DAU and time spent.
- Built a tag-clustering content pipeline and SEO automation covering long-tail keywords, and closed the loop on sitemaps, dead links, and crawl budget.

### Kuaishou Overseas User-Growth Incentive Platform  
*Oct. 2020 – Dec. 2023*

- Built the overseas incentive platform from scratch and led the componentized rebuild of the task center and gameplay. Shipped a rule-engine campaign config platform so mechanics such as check-in and viral loops can go live within minutes, cutting delivery from weeks to days.
- Took part in the Brazil Copa América card-collecting campaign and prize draw (more than 10 million participants). Designed a sharded-database, precomputation, and async peak-shaving architecture, with a real-time dashboard for failure rate and payout latency, supporting peak QPS at the 10-million level when prizes were drawn.

## Skills

- Proficient in Java and its concurrency model; working knowledge of Python and TypeScript; able to do frontend development
- Proficient in MySQL, Redis, Kafka, and Elasticsearch; familiar with Hive, ClickHouse, and other big-data systems
- Took part in and led the design and implementation of high-concurrency, high-availability incentive gameplay that stays stable under heavy traffic
- Deep understanding of agent design patterns; working knowledge of context management and knowledge-base construction. Acquainted with the principles of Transformer and Diffusion models
