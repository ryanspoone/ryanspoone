# Hi, I'm Ryan Spoone

**CTO @ Delivr.ai | Deterministic identity resolution & person-level intent**

I'm the CTO of [Delivr.ai](https://www.delivr.ai). We resolve B2B intent down to the person: who is researching what, deterministically, keyed on hashed emails. Most of my time still goes into the Rust and Go infrastructure underneath.

### What we run

- Rust data services (DataFusion, DuckDB) that took over from Snowflake, Spark, and Airflow. Billions of signals a day.
- An identity graph holding hundreds of millions of person profiles
- The intent API: 1.2B+ person-topic pairs, reimported into DynamoDB daily behind an atomic pointer swap
- An AI-assisted dev loop where agents write the first pass and humans own the merge

### Before Delivr

- Director of Engineering at **Mediafly**: strategic products contributing sustained $4M ARR, built the company's first nearshore engineering team
- Principal Engineer at **InsightSquared**: ETL platform behind 500% customer growth
- Performance Engineer at **Intel**: open-source benchmarking tools, 2x Division Recognition Award recipient

---

## Tech Stack

**Languages**

![Go](https://img.shields.io/badge/-Go-00ADD8?style=for-the-badge&logo=go&logoColor=white)
![Rust](https://img.shields.io/badge/-Rust-000000?style=for-the-badge&logo=rust&logoColor=white)
![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Python](https://img.shields.io/badge/-Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Bash](https://img.shields.io/badge/-Bash-4EAA25?style=for-the-badge&logo=gnu-bash&logoColor=white)

**Data & Infrastructure**

![PostgreSQL](https://img.shields.io/badge/-PostgreSQL-336791?style=for-the-badge&logo=postgresql&logoColor=white)
![DynamoDB](https://img.shields.io/badge/-DynamoDB-4053D6?style=for-the-badge&logo=amazondynamodb&logoColor=white)
![DuckDB](https://img.shields.io/badge/-DuckDB-FFF000?style=for-the-badge&logo=duckdb&logoColor=black)
![Redis](https://img.shields.io/badge/-Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![AWS](https://img.shields.io/badge/-AWS-232F3E?style=for-the-badge&logo=amazon-aws&logoColor=white)
![Kubernetes](https://img.shields.io/badge/-Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![Terraform](https://img.shields.io/badge/-Terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white)
![Docker](https://img.shields.io/badge/-Docker-46a2f1?style=for-the-badge&logo=docker&logoColor=white)

**Web**

![React](https://img.shields.io/badge/-React-45b8d8?style=for-the-badge&logo=react&logoColor=white)
![Next.js](https://img.shields.io/badge/-Next.js-000000?style=for-the-badge&logo=next.js&logoColor=white)
![Node.js](https://img.shields.io/badge/-Node.js-43853d?style=for-the-badge&logo=Node.js&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/-GitHub_Actions-2088FF?style=for-the-badge&logo=github-actions&logoColor=white)

---

## Latest Engineering Posts

<ul>
                    <li>
                        <a href="https://www.delivr.ai/engineering/2026-in-review"><b>2026 in review: we closed the loop</b></a> on December 22, 2026
                        <br /><i>We replaced the product and the cloud it runs on in the same year. What came out is one product that goes all the way around: see who is on your site, learn what they want, reach them, and see who comes back.</i>
                    </li>
                
                    <li>
                        <a href="https://www.delivr.ai/engineering/agents-implement-humans-gate"><b>Agents implement, humans gate</b></a> on August 31, 2026
                        <br /><i>Agents write most of our first-pass code. Humans review every diff and perform every merge. The interesting part is not the agents. It is the harness that makes their output safe to ship.</i>
                    </li>
                
                    <li>
                        <a href="https://www.delivr.ai/engineering/rebuilding-the-intent-graph-every-day"><b>We rebuild the intent graph from scratch every day</b></a> on August 25, 2026
                        <br /><i>Over 1.2 billion person-topic intent signals, thrown away and rebuilt whole every 24 hours. For a signal that decays in days, freshness is not a cadence choice. It is an accuracy claim.</i>
                    </li>
                
                    <li>
                        <a href="https://www.delivr.ai/engineering/view-through-is-a-join-not-a-model"><b>View-through is a join, not a model</b></a> on August 24, 2026
                        <br /><i>We put the same identity pixel inside the ad slot and on the advertiser site, then measured what display actually does. The typical payoff is a return visit three days later, which is exactly what click math cannot see.</i>
                    </li>
                </ul>

---

## Side Projects

**[Ouroborai](https://ourobor.ai)** - AI-powered B2B SaaS development platform that enables non-technical founders to deploy production-ready applications and receive ongoing AI-generated features.

**[EngineerDNA](https://engineerdna.com)** - Local-first, open-source engineering metrics platform. An alternative to SaaS tools like LinearB and Jellyfish that runs locally, targeting engineering managers of 5-50 person teams.

---

## Featured Projects

### [Server Performance Evaluation Tool (SPET)](https://github.com/ryanspoone/Server-Performance-Evaluation-Tool)
![Stars](https://img.shields.io/github/stars/ryanspoone/Server-Performance-Evaluation-Tool?style=flat-square)
![Forks](https://img.shields.io/github/forks/ryanspoone/Server-Performance-Evaluation-Tool?style=flat-square)

An open-source benchmarking suite for x86_64 Linux systems. SPET automates performance testing across compute, memory, HPC, and web workloads for system administrators and performance engineers evaluating server hardware.

**Tech:** Python, Bash, C++

### [Fullstack Template](https://github.com/ryanspoone/fullstack-template)
![Stars](https://img.shields.io/github/stars/ryanspoone/fullstack-template?style=flat-square)
![Forks](https://img.shields.io/github/forks/ryanspoone/fullstack-template?style=flat-square)

Production-ready fullstack application template with authentication, database configuration, API structure, and deployment setup.

**Tech:** React, Node.js, Express

### [Node.js Template](https://github.com/ryanspoone/nodejs-template)
![Stars](https://img.shields.io/github/stars/ryanspoone/nodejs-template?style=flat-square)
![Forks](https://img.shields.io/github/forks/ryanspoone/nodejs-template?style=flat-square)

Opinionated Node.js project template with TypeScript, testing, linting, and CI/CD configurations.

**Tech:** Node.js, TypeScript

---

## GitHub Stats

<details>
  <summary>Click to expand</summary>
  <br />
  <table>
    <tbody>
    <tr>
      <td><img src="https://github-readme-stats.vercel.app/api?username=ryanspoone&show_icons=true&line_height=27&theme=default&count_private=true&hide_border=true" alt="Ryan's Github Stats" /></td>
      <td><img src="https://github-readme-stats.vercel.app/api/top-langs/?username=ryanspoone&hide_langs_below=1&theme=default&line_height=27&layout=compact&hide_border=true" alt="Top Languages" /></td>
    </tr>
    </tbody>
  </table>
</details>

---

## Let's Connect

Always up for talking identity graphs, intent data, or DataFusion war stories.

<p align="center">
  <a href="https://www.linkedin.com/in/ryanspoone"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="https://ryanspoone.com"><img src="https://img.shields.io/badge/Website-000000?style=for-the-badge&logo=About.me&logoColor=white" alt="Website"/></a>
  <a href="https://www.delivr.ai/engineering"><img src="https://img.shields.io/badge/Delivr_Engineering-1a1a1a?style=for-the-badge&logo=rss&logoColor=white" alt="Delivr Engineering"/></a>
  <a href="mailto:ryanspoone@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
  <a href="https://managerreadme.com/readme/ryanspoone"><img src="https://img.shields.io/badge/Manager_README-FF6B6B?style=for-the-badge&logo=read-the-docs&logoColor=white" alt="Manager README"/></a>
</p>

---

<p align="center">
  <sub>This profile automatically updates every 3 hours | Last refresh: Wednesday, December 30 at 12:01 AM CST</sub>
</p>
