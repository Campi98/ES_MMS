# Meteorological Moved Sports (MMS)

[Versão PT](README.md)

> Academic Software Engineering (SE) project focused on analysis, modeling, and prototyping of a sports recommendation system based on weather data.

The assignment was, from an allocated project — in my case *Meteorological Moved Sports (MMS)* — to **develop a complete systems analysis and software engineering report**.

## Overview

*Meteorological Moved Sports (MMS)* is a conceptual application to support occasional practitioners and athletes, suggesting **activities suitable to current meteorological conditions** (IPMA data) and promoting **social interaction, gamification, and assisted rehabilitation**.

### Main Objectives

- Recommend safe activities (outdoor vs. indoor) according to weather parameters.
- Foster social interaction: match, chat, communities and events.
- Support users in physical rehabilitation (low intensity / specific filters).
- Introduce challenges, rankings and motivational badges.
- Enable a freemium model + premium subscription and anonymous data collection for aggregated analysis.

## Produced Deliverables

- Requirements elicitation and analysis (actors: Anonymous, Registered, Administrator, IPMA).
- Detailed use cases (Register, Login, Recommendations, Match, Communities, Rankings, Challenges, Admin Management).
- Domain model + persistent data model (users, physical profiles, meteorological conditions, activities, communities, messages, events, challenges, metrics).
- Prototypes (mockups) of key screens: onboarding, register, login, password recovery, recommendations feed, ranking, match, communities.
- Prioritization and phased implementation plan (MVP → social expansions → monetization / analytics / future IoT).
- Logical architecture and infrastructure proposal (preference AWS: EC2 / RDS / CloudWatch; on‑premises alternative analysed).
- Initial security considerations (password hashing, role-based access control, rate limiting to external APIs) and privacy (anonymization of aggregated usage data).

## Repository Structure

| Item                      | Description                                                                                                                                           |
| ------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| `a25269_Relatorio_ES.pdf` | Complete report (analysis and models).                                                                                                               |
| `Protótipos/`             | Two prototype PDFs: version WITH hints (annotations/guides) and version WITHOUT hints; both support internal navigation via embedded buttons/shortcuts. |
| `imgReadMe/`              | Images used (diagrams, data model, partial prototypes).                                                                                               |

> The prototype PDFs include clickable buttons that work as “shortcuts” to navigate between screens (flow simulation). The version with hints shows contextual instructions; the version without hints is intended for more realistic usability tests.

## Prints

| Image | Description |
|--------|-----------|
| ![General Use Case Diagram](imgReadMe/diagrama_geral_useCase.png) | Use Case Diagram - Aggregated view of some system use cases. |
| ![Use Case Description](imgReadMe/descrição_useCase.png) | Textual description of a representative use case. |
| ![Activity Diagram](imgReadMe/diagrama_atividades.png) | Activity diagram of the above use case |
| ![Domain Model](imgReadMe/modelo_dominio.png) | Domain model - Domain entities and main relations without persistence details. |
| ![Persistent Data Model](imgReadMe/modelo_dados_persistente.png) | Persistent data model (tables and relationships). |
| ![Deployment Diagram](imgReadMe/diagrama_instalacao.png) | Deployment diagram - Draft of deployment / infrastructure (e.g., layers and services). |
| ![Prototype Welcome](imgReadMe/protótipo_boasVindas.png) | Initial / onboarding screen of the prototype. |
| ![Prototype Password Recovery](imgReadMe/protótipo_reporPassword.png) | Password recovery screen in the prototype. |
