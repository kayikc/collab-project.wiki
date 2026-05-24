What we're using and why. Update as decisions made.

### Decided

| Layer | Choice | Why |
|---|---|---|
| Version control | Git + GitHub | Industry standard |
| Documentation | GitHub Wiki + repo `/docs` | See [Decisions Log](./Decisions-Log) |
| Issue tracking | GitHub Issues + Projects | Same surface as code |
| Cloud | AWS | Agreed |
| CI/CD | GitHub Actions | Agreed |

### Under discussion

| Layer | Options | Leaning |
|---|---|---|
| Primary language | Python / C# / split | TBD |
| Backend framework | FastAPI / Flask / Django | TBD |
| Frontend | React / Ruby / Vue / Streamlit | TBD |
| SQL database | PostgreSQL / MySQL / SQLite | TBD |
| NoSQL (if needed) | MongoDB / Redis / not needed | TBD |
| Containerisation | Docker | Likely yes |
| AWS services | EC2 / ECS / Lambda / RDS / S3 | TBD |
| Testing framework | (depends on language) | TBD |

### Explicitly off the table

- AI-assisted coding tools (intentional for project #1, OK for debug and brainstorm)
- Paid hosted services (free tiers only)