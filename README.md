# Marco López Prieto

I build LLM applications with tool calling, test them offline in CI and document what breaks against the live API.

[LinkedIn](https://www.linkedin.com/in/marco-lopez-prieto-320810384/) · [Email](mailto:marco.lopezprieto@yahoo.com) · Madrid · Open to AI Engineer roles from September 2027, after my MSc

## Now

Project 01 of my 48-week build log, a tool-calling CLI assistant, is shipped. Next: project 02, a RAG app over PDFs, from late December 2026.

## Featured projects

[applied-ai-engineering](https://github.com/MarcoLopezP10/applied-ai-engineering) is my public, week-by-week build log toward AI Engineer, where every week ships tested code through a pull request. Project 01 is a CLI assistant that decides when to call tools, reads files inside a sandbox, streams its answers and remembers the conversation. It uses Python, Gemini through the OpenAI SDK, Typer, pytest and GitHub Actions, and the tests replace the model with a fake one, so they run offline.

[Lessons learned](https://github.com/MarcoLopezP10/applied-ai-engineering/tree/main/projects/01-cli-ai-assistant#lessons-learned) covers what broke against the live Gemini API: a `thought_signature` that has to go back with every tool call, parallel tool calls merged while streaming, a date the model misread, and streams that end early. It also shows how a file the tool read steered the model, a small case of indirect prompt injection.

In the demo it answers a normal question, summarizes a file through `read_file` and refuses to read `../../.env`.

<img src="https://raw.githubusercontent.com/MarcoLopezP10/applied-ai-engineering/main/docs/demo.gif" alt="Terminal session with the CLI assistant: it answers what tool calling is, summarizes README.md after calling read_file, and refuses to read ../../.env because it is outside the current directory" width="640">

[Swarm Engine](https://github.com/MarcoLopezP10/swarm-engine) is a Particle Swarm Optimization framework I wrote from scratch in Python and compared against `pyswarm`. It benchmarks 4 parallelism strategies (sequential, threading, multiprocessing, asyncio) on Sphere, Ackley, Rosenbrock, Rastrigin and an economic dispatch case. Asyncio gave up to a 13.9x speedup on latency-bound objectives, while threading was slower than sequential because of the GIL. The project earned a Matrícula de Honor in Parallel Programming.

[Aviso Vital](https://github.com/MarcoLopezP10/aviso-vital), my final degree project, is a medication reminder web app for elderly patients, with a monitoring dashboard for family and caregivers. I built it with Flutter, Supabase and Vercel and tested it with 5+ participants. There is a [live demo](https://aviso-vital.vercel.app).

Also: [SportMeet](https://github.com/MarcoLopezP10/SportMeet) (sports event booking, Node.js and Docker) · [FitAI](https://github.com/MarcoLopezP10/FitAI) (fitness tracker, Python, Streamlit and Supabase)

## Stack

Python with Pydantic, Typer, Rich, pytest, NumPy and Matplotlib. The Gemini API through the OpenAI SDK, with tool calling and streaming. Git, GitHub Actions, uv and Supabase.

## Background

- B.Sc. Computer Engineering, CUNEF University (June 2026): Honors in Parallel Programming, top 10%
- MSc Business Analytics & Data Science, IE University (2026-2027)
- Spanish (native) · English (C2, Cambridge) · French (B1, DELF)
- Basketball team captain for 5+ years

<details>
<summary>Certifications</summary>

- Getting Started with Generative AI (IBM)
- AWS Academy Graduate: Cloud Foundations (Amazon Web Services)
- Cloud Computing Fundamentals (IBM)
- Enterprise Design Thinking Practitioner (IBM)

</details>
