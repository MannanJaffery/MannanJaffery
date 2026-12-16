<img src="https://github.com/MannanJaffery.png?size=300" align="right" width="150" alt="Syed Muhammad Abdul Mannan">

# Syed Muhammad Abdul Mannan

### AI & Full-Stack Engineer

I build LLM-powered products, retrieval systems and the web apps around them, from the React frontend to the FastAPI backend, and I deploy them with Docker and Kubernetes. Currently shipping AI features at **OrbitLabX** (remote). Based in Islamabad, Pakistan, and open to remote roles.

[![Portfolio](https://img.shields.io/badge/Portfolio-mannan.is--a.dev-0E374E?style=flat-square&logo=googlechrome&logoColor=white)](https://mannan.is-a.dev)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-mannan--jaffery-0E374E?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/mannan-jaffery)
[![Email](https://img.shields.io/badge/Email-abdulmannan5497@gmail.com-0E374E?style=flat-square&logo=gmail&logoColor=white)](mailto:abdulmannan5497@gmail.com)
[![Resume](https://img.shields.io/badge/Resume-PDF-C28D2C?style=flat-square&logo=readthedocs&logoColor=white)](https://mannan.is-a.dev/resume.pdf)
[![Fiverr](https://img.shields.io/badge/Freelance-Fiverr-0E374E?style=flat-square&logo=fiverr&logoColor=white)](https://www.fiverr.com/gamingguy932)

<br clear="right">

---

## About me

I am an engineer who likes taking an AI idea all the way to something people can use. That means the model and retrieval work, but also the API, the interface, the evaluation, the deployment and the documentation. I care most about the parts that make AI features dependable: measuring quality, tracing what an agent did, and shipping safely.

| | |
| --- | --- |
| **Focus** | LLM applications, RAG, agentic workflows, voice agents, computer vision |
| **Day-to-day stack** | TypeScript, React, Next.js, Python, FastAPI, PostgreSQL, Docker, Kubernetes |
| **Based in** | Islamabad, Pakistan (working remotely) |
| **Education** | BS Software Engineering, FAST-NUCES, Islamabad (2024 – 2028) |
| **Languages** | English, Urdu |

## What I'm working on

- **OrbitLabX:** AI features and the frontend of a mobility platform for digital nomads and expats.
- **Ideon:** a multi-agent decision-support platform with retrieval, evaluation gates and a Kubernetes deployment.
- **Exploring:** agent evaluation and observability, and better retrieval (real embeddings and reranking).

## Experience

| Role | Company | Period |
| --- | --- | --- |
| **Full Stack & AI Engineer** (Remote) | OrbitLabX, Miami, Florida | Feb 2026 – Present |
| **AI Engineer Intern** (Onsite) | Vantage Plus, Islamabad | Jun 2026 – Aug 2026 |
| **Full-Stack Developer Intern** (Remote) | Lokal, Malaysia | Dec 2025 – Feb 2026 |

<details>
<summary><b>What I did in each role</b></summary>

**OrbitLabX**
- Led the end-to-end frontend architecture of the MVP for a global mobility platform using Next.js, React and Tailwind CSS.
- Built agentic AI workflows with LangChain that power a conversational UI with real-time, context-aware travel and relocation insights.
- Designed dashboards for proprietary metrics and shipped community features (reviews, ratings, discussions).
- Integrated external APIs with FastAPI and Supabase, optimising data fetching and state management for low latency.

**Vantage Plus**
- Built bilingual (English and Urdu) AI voice agents with Python and LiveKit, including noise reduction and speech optimisation.
- Implemented role-based access control across several admin panels of a hierarchical healthcare platform.
- Integrated the AI agent backend with the frontend for voice, text and flashcard responses, and built Power BI visualisations.
- Wrote and refined system prompts, applying agent orchestration and Mixture of Experts concepts.

**Lokal**
- Developed and scaled cross-platform React Native features for a large-scale data codebase.
- Built Django backend APIs handling high-concurrency data on AWS DynamoDB, and improved web admin dashboards.

</details>

## Featured projects

<table>
<tr>
<td width="50%" valign="top">

<a href="https://github.com/MannanJaffery/Ideon"><img src="https://raw.githubusercontent.com/MannanJaffery/Portfolio/main/public/projects/ideon.jpg" alt="Ideon" width="100%"></a>

### [Ideon](https://github.com/MannanJaffery/Ideon)
Multi-agent decision-support platform. Models only produce evidence-cited scores; a deterministic, unit-tested engine turns them into a GO, PIVOT or NO-GO verdict, so the same input always gives the same output.

- Hybrid retrieval (BM25 + vectors) with **Recall@5 0.90** and **MRR@5 0.81** on a 30-query evaluation, enforced as a regression gate
- Nine FastAPI services and a React app on Kubernetes: autoscaling, default-deny network policies (10 of 10 checks passing), non-root images
- GitHub Actions with Trivy image scanning and a Jenkins pipeline with automatic rollback
- Run tracing with cost and latency budgets

`Python` `FastAPI` `React` `Qdrant` `Docker` `Kubernetes` `Jenkins`

</td>
<td width="50%" valign="top">

<a href="https://github.com/MannanJaffery/Guitar-Chord-Recognition"><img src="https://raw.githubusercontent.com/MannanJaffery/Portfolio/main/public/projects/guitar-chord-recognition.jpg" alt="Guitar Chord Recognition" width="100%"></a>

### [Guitar Chord Recognition](https://github.com/MannanJaffery/Guitar-Chord-Recognition)
Recognises guitar chords from webcam video and from audio. An image CNN scored 93.7% on a public test set but failed on real webcam video, so the vision side was rebuilt geometry-first.

- Fretboard detector, homography and fingertip-to-fret mapping: **79.1%** on unseen takes
- Audio chromagram model: **86.3%** on own recordings and **85.9%** across seven guitarists
- Live app on Streamlit Cloud: [open the demo](https://guitar-chord-recognition-wh6zytee5xy6j6pqgneznb.streamlit.app/)
- Solo project, with tests and documented evaluation

`Python` `PyTorch` `OpenCV` `MediaPipe` `scikit-learn` `Streamlit`

</td>
</tr>
<tr>
<td width="50%" valign="top">

<a href="https://github.com/MannanJaffery/BloomQueue"><img src="https://raw.githubusercontent.com/MannanJaffery/Portfolio/main/public/projects/bloomqueue.jpg" alt="BloomQueue" width="100%"></a>

### [BloomQueue](https://github.com/MannanJaffery/BloomQueue)
AI-powered idea validation platform. Generate a landing page for an idea, collect a waitlist, and read the market with AI tools before spending money on building. [Live at bloomqueue.com](https://bloomqueue.com).

- Landing page generation with a preview-and-edit flow, and a waitlist dashboard with sign-up analytics
- Gemini-powered idea scoring, competitor finder and market size estimator
- Stripe subscriptions and one-time payments, confirmed by a signed webhook in Cloud Functions
- Firebase authentication, rolling usage limits for the free tier

`React` `Firebase` `Gemini` `Stripe` `Tailwind CSS`

</td>
<td width="50%" valign="top">

<a href="https://github.com/MannanJaffery/Portfolio"><img src="assets/portfolio.png" alt="Portfolio" width="100%"></a>

### [Portfolio](https://github.com/MannanJaffery/Portfolio)
My personal site at [mannan.is-a.dev](https://mannan.is-a.dev): a data-driven React and TypeScript portfolio with project pages, deep dives, screenshots and a downloadable resume.

- Projects, experience and tech stack are driven from typed data files
- Per-project pages with feature lists, galleries and architecture tabs
- Responsive layout with light and dark themes, deployed on Vercel

`React` `TypeScript` `Vite` `Tailwind CSS`

</td>
</tr>
</table>

### More work

- **[CivicPulse](https://github.com/MannanJaffery/civicpulse-platform):** municipal complaint intake and AI triage with swappable providers (hosted LLM, local Ollama, rule-based fallback), Kubernetes autoscaling and CI/CD.
- **[SPRAT](https://github.com/MannanJaffery/sprat):** workspace for mining security and privacy goals from policy documents, with role-based access, an append-only audit log and AI-assisted analysis.
- **[Halal Restaurant Finder](https://github.com/MannanJaffery/Halal-Restaurant-Finder):** mobile-first map app for halal restaurants in Finland ([live](https://halal-restaurant-finder-rho.vercel.app)).
- **[Social Blog Platform](https://github.com/MannanJaffery/social-blog-platform):** Next.js, MongoDB and NextAuth blog with an author dashboard.

## How I work

- **Measure quality:** retrieval and decision behaviour are scored against stored baselines, and the build fails on a regression.
- **Make agents observable:** every step is traced with tokens, latency and cost, with budgets that stop a run and ask a person.
- **Ship safely:** small non-root container images, health probes, scanned images, and rollbacks that I have watched work.
- **Write it down:** architecture decision records, honest limitations and READMEs that explain why, not only how.

## Focus areas

| Area | What I build | See it in |
| --- | --- | --- |
| **RAG and retrieval** | Hybrid search (BM25 plus vectors, rank fusion, reranking) measured with Recall@5 and MRR@5 | [Ideon](https://github.com/MannanJaffery/Ideon) |
| **Agentic AI** | Multi-agent workflows, tool calling, run tracing, cost budgets, deterministic decision layers | [Ideon](https://github.com/MannanJaffery/Ideon), [Restaurant Command Center](https://github.com/MannanJaffery/Automated-Restaurant-Management-AI-Powered), OrbitLabX (LangChain) |
| **LLM-powered products** | Generated landing pages, idea scoring, competitor and market tools, triage with swappable model providers | [BloomQueue](https://github.com/MannanJaffery/BloomQueue), [CivicPulse](https://github.com/MannanJaffery/civicpulse-platform) |
| **Voice AI** | Bilingual (English and Urdu) voice agents with LiveKit | Vantage Plus |
| **Computer vision and audio ML** | PyTorch, OpenCV and MediaPipe pipelines, evaluated on real-world data | [Guitar Chord Recognition](https://github.com/MannanJaffery/Guitar-Chord-Recognition) |
| **Full-stack engineering** | React and Next.js frontends with FastAPI, Node and Firebase backends, auth and payments | [Portfolio](https://github.com/MannanJaffery/Portfolio), [BloomQueue](https://github.com/MannanJaffery/BloomQueue), [Disaster Response MIS](https://github.com/MannanJaffery/AI-Powered-Disaster-Response-MIS) |
| **DevOps and delivery** | Docker, Kubernetes, GitHub Actions, Jenkins, image scanning, rollbacks | [Ideon](https://github.com/MannanJaffery/Ideon), [CivicPulse](https://github.com/MannanJaffery/civicpulse-platform) |

## Tech stack

| | |
| --- | --- |
| **Languages** | ![Python](https://img.shields.io/badge/Python-0E374E?style=flat-square&logo=python&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-0E374E?style=flat-square&logo=typescript&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-0E374E?style=flat-square&logo=javascript&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-0E374E?style=flat-square&logo=postgresql&logoColor=white) |
| **Frontend** | ![React](https://img.shields.io/badge/React-0E374E?style=flat-square&logo=react&logoColor=white) ![Next.js](https://img.shields.io/badge/Next.js-0E374E?style=flat-square&logo=nextdotjs&logoColor=white) ![React Native](https://img.shields.io/badge/React_Native-0E374E?style=flat-square&logo=react&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-0E374E?style=flat-square&logo=tailwindcss&logoColor=white) |
| **Backend** | ![FastAPI](https://img.shields.io/badge/FastAPI-0E374E?style=flat-square&logo=fastapi&logoColor=white) ![Django](https://img.shields.io/badge/Django-0E374E?style=flat-square&logo=django&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-0E374E?style=flat-square&logo=nodedotjs&logoColor=white) ![REST APIs](https://img.shields.io/badge/REST_APIs-0E374E?style=flat-square) |
| **AI & ML** | ![LangChain](https://img.shields.io/badge/LangChain-0E374E?style=flat-square&logo=langchain&logoColor=white) ![RAG](https://img.shields.io/badge/RAG-0E374E?style=flat-square) ![LiveKit](https://img.shields.io/badge/LiveKit-0E374E?style=flat-square) ![PyTorch](https://img.shields.io/badge/PyTorch-0E374E?style=flat-square&logo=pytorch&logoColor=white) ![OpenCV](https://img.shields.io/badge/OpenCV-0E374E?style=flat-square&logo=opencv&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-0E374E?style=flat-square&logo=scikitlearn&logoColor=white) |
| **Data & Cloud** | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-0E374E?style=flat-square&logo=postgresql&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-0E374E?style=flat-square&logo=redis&logoColor=white) ![Supabase](https://img.shields.io/badge/Supabase-0E374E?style=flat-square&logo=supabase&logoColor=white) ![Firebase](https://img.shields.io/badge/Firebase-0E374E?style=flat-square&logo=firebase&logoColor=white) ![AWS](https://img.shields.io/badge/AWS-0E374E?style=flat-square&logo=amazonwebservices&logoColor=white) ![Qdrant](https://img.shields.io/badge/Qdrant-0E374E?style=flat-square) |
| **DevOps** | ![Docker](https://img.shields.io/badge/Docker-0E374E?style=flat-square&logo=docker&logoColor=white) ![Kubernetes](https://img.shields.io/badge/Kubernetes-0E374E?style=flat-square&logo=kubernetes&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-0E374E?style=flat-square&logo=githubactions&logoColor=white) ![Jenkins](https://img.shields.io/badge/Jenkins-0E374E?style=flat-square&logo=jenkins&logoColor=white) ![Git](https://img.shields.io/badge/Git-0E374E?style=flat-square&logo=git&logoColor=white) |

## GitHub stats

<p>
  <img height="160" alt="GitHub stats" src="https://github-readme-stats.vercel.app/api?username=MannanJaffery&show_icons=true&hide_border=true&bg_color=00000000&title_color=C28D2C&icon_color=C28D2C&text_color=7d8590&count_private=true">
  <img height="160" alt="Most used languages" src="https://github-readme-stats.vercel.app/api/top-langs/?username=MannanJaffery&layout=compact&hide_border=true&bg_color=00000000&title_color=C28D2C&text_color=7d8590&langs_count=4&exclude_repo=social-blog-platform&hide=c%2B%2B,c,jupyter%20notebook,html,css,plpgsql,tsql,dockerfile,shell,powershell">
</p>

<sub>Language bytes only show the code I write by volume. The areas I work in are listed above under **Focus areas**.</sub>

## Education and certifications

- **BS in Software Engineering**, FAST-NUCES, Islamabad (2024 – 2028)
- Meta Front-End Developer Professional Certificate (React), Coursera
- 100 Days of Code: The Complete Python Pro Bootcamp, Udemy
- Best Organizer & Event Lead, Soventure Web Hackathon, FAST-NUCES

## Freelance

I take on a small number of projects through [Fiverr](https://www.fiverr.com/gamingguy932): full-stack web apps, and adding AI features and chatbots to existing web apps and SaaS products.

## Get in touch

I'm open to remote AI and full-stack engineering roles and to freelance projects. The quickest way to reach me is by email: **[abdulmannan5497@gmail.com](mailto:abdulmannan5497@gmail.com)**, or on [LinkedIn](https://www.linkedin.com/in/mannan-jaffery). More work and my resume are on my [portfolio](https://mannan.is-a.dev).
