<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,100:6366f1&height=220&section=header&text=Krishna%20Srivastava&fontSize=46&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Full-Stack%20Engineer%20%7C%20Agentic%20AI%20%7C%20Web3&descAlignY=58&descSize=18" width="100%"/>

<a href="https://github.com/Krishna41357">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&pause=1000&color=818CF8&center=true&vCenter=true&width=750&lines=Computer+Science+%40+BIT+Mesra;Builds+things+that+work+in+production...mostly;Multi-Agent+Systems+%7C+RAG+Pipelines+%7C+Web3;Open+Source+Contributor" alt="Typing SVG" />
</a>

<br/>

<a href="mailto:krishnasrivastava41357@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white"/></a>
<a href="https://linkedin.com/in/krishna-srivastava-a84b65299"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/></a>
<a href="https://medium.com/@krishnasrivastava41357"><img src="https://img.shields.io/badge/Medium-12100E?style=for-the-badge&logo=medium&logoColor=white"/></a>
<a href="https://krishna-intro.vercel.app"><img src="https://img.shields.io/badge/Portfolio-6366F1?style=for-the-badge&logo=vercel&logoColor=white"/></a>

</div>

<br/>

## 🤖 What I'm Building Right Now

I'm deep into **agentic AI**: agents that plan, use tools, retrieve knowledge, and (the hard part) work together without arguing. Currently building a multi-agent commerce system, one agent at a time, with a single source of truth and shared auth coming next.

<br/>

## 🛠️ Things I Pretend To Know Deeply

<div align="center">

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)

![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![pgvector](https://img.shields.io/badge/pgvector-336791?style=for-the-badge&logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)

![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white)
![WebSockets](https://img.shields.io/badge/WebSockets-010101?style=for-the-badge&logo=socketdotio&logoColor=white)
![WebRTC](https://img.shields.io/badge/WebRTC-333333?style=for-the-badge&logo=webrtc&logoColor=white)

</div>

**AI & agents:** LangGraph · LangChain · multi-agent orchestration · RAG · structured LLM output · agent evaluation · Groq · Cohere embeddings

*The machines handle the semicolons. I handle the existential dread.*

<br/>

## 🚀 Stuff I Actually Shipped (And Didn't Break... Much)

<table>
<tr>
<td width="50%" valign="top">

### 🛒 [Agentic Commerce](https://github.com/Krishna41357/agentic-ecommerce) 🚧
**Multi-agent e-commerce system.**

Each agent owns one job and they work together on a shopper's behalf. Built one agent at a time, so each works before the next is added. The **listing agent** turns messy product info into clean, structured listings. Now building a shared single source of truth and common auth across all agents.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

[`Repo →`](https://github.com/Krishna41357/agentic-ecommerce)

</td>
<td width="50%" valign="top">

### ⚖️ [Legal Research Agent](https://github.com/Krishna41357/legal-research-agent)
**LangGraph agent that turns a legal question into a research plan.**

Analyzes the query (jurisdiction, domain, issue), plans 4 to 7 prioritized research steps, then retrieves from a working RAG pipeline (PyMuPDF → Cohere → pgvector). Evaluated against deterministic reference results instead of vibes.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/pgvector-336791?style=flat-square&logo=postgresql&logoColor=white)

[`Repo →`](https://github.com/Krishna41357/legal-research-agent)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🔍 [FixFlow](https://github.com/Krishna41357/fixflow)
**AI-powered code & data dependency failure diagnosis.**

A GitHub PR bot that maps the full dependency graph of a repo (React, NestJS, TypeORM, SQL migrations, dbt models), then catches breaking changes before merge and posts root-cause fixes straight to the PR. No OpenMetadata, no external lineage server, graph built from the repo itself.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)

[`Repo →`](https://github.com/Krishna41357/fixflow)

</td>
<td width="50%" valign="top">

### 🧠 [KS RAG](https://ks-rag.vercel.app)
**RAG chatbot with 95% retrieval accuracy.**

Built on 100-page documents, so basically a brain. It reads more than I do, remembers more than I do, and judges me silently for it.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)

[`Live demo →`](https://ks-rag.vercel.app)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 💰 [Finance Buddy](https://finance-buddy-lemon.vercel.app)
**AI fintech platform with autonomous research agents.**

Taught an AI about money and investments. It's doing better than me financially. We don't talk about it.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)

[`Live demo →`](https://finance-buddy-lemon.vercel.app)

</td>
<td width="50%" valign="top">

### 💻 [KS Code](https://ks-code.vercel.app)
**Real-time collaborative code editor.**

Sub-100ms sync across 10+ concurrent users. Built with React, WebSockets, and a concerning amount of optimism. Yes, it works. No, I'm not entirely sure how.

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![WebSockets](https://img.shields.io/badge/WebSockets-010101?style=flat-square&logo=socketdotio&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)

[`Live demo →`](https://ks-code.vercel.app)

</td>
</tr>
</table>

<br/>

## 🌍 Open Source: Fixing The World's Bugs, One PR At A Time

<div align="center">

![Stellar-AgentKit](https://img.shields.io/badge/Stellar--AgentKit-6366F1?style=flat-square&labelColor=0f172a&logo=stellar&logoColor=white)
![StellarPay](https://img.shields.io/badge/StellarPay-6366F1?style=flat-square&labelColor=0f172a&logo=stellar&logoColor=white)
![CalliopeIDE](https://img.shields.io/badge/CalliopeIDE-6366F1?style=flat-square&labelColor=0f172a&logo=visualstudiocode&logoColor=white)
![lumenlock](https://img.shields.io/badge/lumenlock-6366F1?style=flat-square&labelColor=0f172a&logo=stellar&logoColor=white)
![LuminaLearn](https://img.shields.io/badge/LuminaLearn-6366F1?style=flat-square&labelColor=0f172a&logo=googleclassroom&logoColor=white)

</div>

- **Stellar-AgentKit** ⛓️: AI agent toolkit on the Stellar blockchain
- **StellarPay** 💸: On-chain payroll platform
- **CalliopeIDE** 🖥️: Browser-based code editor. Built a structured context pipeline that injects only relevant project context into AI prompts (context sent via POST body for security, debounced on the frontend)
- **lumenlock** 🔐: Stellar wallet management
- **LuminaLearn** 🎓: Online learning platform

<br/>

## 📊 GitHub Stats

<div align="center">

<img height="165" src="https://github-readme-stats-sigma-five.vercel.app/api?username=Krishna41357&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0f172a&title_color=818CF8&icon_color=818CF8" />
<img height="165" src="https://github-readme-stats-sigma-five.vercel.app/api/top-langs/?username=Krishna41357&layout=compact&theme=tokyonight&hide_border=true&bg_color=0f172a&title_color=818CF8" />

<img src="https://github-readme-streak-stats.herokuapp.com/?user=Krishna41357&theme=tokyonight&hide_border=true&background=0f172a&ring=818CF8&fire=818CF8" />

</div>

<br/>

<div align="center">

### 🐍 Contribution Snake

<img src="https://raw.githubusercontent.com/Krishna41357/Krishna41357/output/github-contribution-grid-snake-dark.svg" width="100%"/>

</div>

<br/>

## ✍️ I Also Write Sometimes

When I'm not staring at a stack trace at midnight, I write about tech on Medium. It's mostly coherent. Occasionally even useful. The bar is on the floor and I clear it gracefully.

<div align="center">

[**Witness the coherence →**](https://medium.com/@krishnasrivastava41357)

</div>

<br/>

<div align="center">

## 📬 Let's Talk. Or Don't, I'm Just An Intro Page

*Open to opportunities, collabs, and anyone who can explain why my Docker container works locally.* 🐳

<a href="mailto:krishnasrivastava41357@gmail.com"><img src="https://img.shields.io/badge/-Email-EA4335?style=flat-square&logo=gmail&logoColor=white"/></a>
<a href="https://krishna-intro.vercel.app"><img src="https://img.shields.io/badge/-Portfolio-6366F1?style=flat-square&logo=vercel&logoColor=white"/></a>
<a href="https://linkedin.com/in/krishna-srivastava-a84b65299"><img src="https://img.shields.io/badge/-LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white"/></a>
<a href="https://medium.com/@krishnasrivastava41357"><img src="https://img.shields.io/badge/-Medium-000000?style=flat-square&logo=medium&logoColor=white"/></a>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:6366f1,100:0f172a&height=120&section=footer" width="100%"/>

</div>
