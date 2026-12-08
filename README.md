# AI-Assisted Home Energy Advisor – Case Study

University of Auckland x AWS Challenge 2026 (COMPSCI 778 Internship), August – November 2026

This repository is a written case study. The project code is in a private university course repository, so it is not published here.

## The brief
Kea Energy, a fictionalised New Zealand electricity retailer used as the industry brief, wanted an AI-assisted tool to help customers understand and prevent unexpectedly high electricity bills ("bill shock"). All data used in the project was synthetic.

## What the team built
A web app that:
- Explains a high bill in plain language using the customer's own usage
- Warns customers partway through a billing cycle when a bill is heading too high
- Recommends a plan change only when it really saves money
- Uses an AI assistant that only quotes numbers the system has calculated

## Team and process
- Five-person team ("Lotus and Bamboo")
- Scrum: five two-week sprints, daily stand-ups, Kanban board, milestone presentations to an industry mentor and a university supervisor
- User-testing interviews with 11 participants on the Sprint 2 prototype

## Team tech stack
React 19 + Vite, Express 5, PostgreSQL 18 + Prisma, Docker, npm-workspaces monorepo. Teammates built the LightGBM forecasting service, the AI agent (Strands Agents SDK) and the AWS infrastructure (Terraform).

## My contributions
- Pricing engine: designed and built a half-hourly time-of-use pricing engine in JavaScript that matches each half-hour of energy use to each plan's rate rules, evaluating 48 start times across 7 plans to find the cheapest plan and start time
- Calculators: built an appliance running-cost calculator, an EV charging simulator and a solar payback calculator on the engine. Each ranks every plan and explains why one beats another
- Integration: added the calculators to the team's React/Vite web app through a Vite plugin, reusing the verified pricing code unchanged
- Quality: found a rate-window boundary bug by re-deriving results by hand (it had ranked the wrong plan as cheapest in the default EV scenario) and committed the fix in isolation for review
- Data and research: defined the smart-meter interval data fields that fed the team's six-entity PostgreSQL schema; built a usage-explainer prototype and a "causes of bill shock" research page
- Verification: re-ran the project's 1,170 unit tests for final verification and wrote an individual IEEE-format report

## Outcome
The final solution was presented to AWS staff at the AWS office in Auckland. Our team won 2nd prize among Master of IT teams.

## Limits
Synthetic data only; the system was not deployed to production. The forecasting model, AI agent and AWS infrastructure were built by teammates.

## Tools
JavaScript, React, Vite, Node.js, Express, PostgreSQL, Prisma, Docker, Git and GitHub (branching workflow), AI coding assistants (Claude Code, Codex)
