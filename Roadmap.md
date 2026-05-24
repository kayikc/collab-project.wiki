### Current phase
Dates aspirational. Somewhere after July 2026.

Not a stressful project. If we miss deadlines, just shift the rest. Main point is following the structure through and create a product end to end.
#### Phase 0 - Setup and Alignment (week 1)
- Agree on project idea
- set up GitHub org, repo, wiki, project board
- agree on tech stack
- agree on proposal's direction

#### Phase 1 - Design and Planning (week 2)
- draft architecture diagram
- define data sources and pipeline shape
- define API contract between backend and frontend
- break work into issues on the project board
- set up local dev env

#### Phase 2 - MVP (week 3 - 6, Mid August)
* build data pipeline (ingestion > processing > storage)
* build minimal backend API
* build minimal frontend that displays one meaningful view
* write tests as we go
* target is to get the app working on localhost by end of phase

#### Phase 3 - Infra & deployments (Week 7 - 8 )
- containerise with Docker
- set up AWS resource
- Set up CI/CD pipeline (github ations: lint > test > build> deploy)
- set up live app on a public URL

#### Phase 4 - Polish and doco
- frontend UX
- final READMEs and architecture doco
- add basic monitoring and logging
- write a retrospective (what we've achieved, the rationales, and what we can do better next time)


