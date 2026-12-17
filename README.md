# Hi, I'm Darius Robinson

**Software engineer building backend services, real-time systems, and full-stack applications.**

[Portfolio](https://hiredarius.netlify.app/) · [LinkedIn](https://www.linkedin.com/in/darius-robinson-james/) · [GitHub](https://github.com/DariusR216) · [Email](mailto:dariusjamesrobinson@gmail.com)

I turn live data and complex workflows into practical software. My work spans motorsport telemetry, computer vision, music marketplaces, and tools that help people organize their work. I build primarily with **Python, TypeScript, Java, and SQL**, focusing on clear APIs, reliable data handling, and automated testing.

Previously, I was a **Software Engineer Intern at Vybe**, where I developed social features, group-management workflows, and authentication and authorization features with Next.js, React, TypeScript, Supabase, and PostgreSQL. My background also includes computer science at Eastern Michigan University.

**I'm open to early-career software engineering opportunities, especially in backend and full-stack development.**

## Featured projects

### Slipstream — Live F1 gameplay telemetry and lap analysis

A local dashboard that turns F1 25 telemetry into live race context, saved sessions, and distance-aligned lap comparisons.

- Built an asynchronous Python pipeline to parse binary UDP packets and stream timing, driver inputs, and standings over WebSockets.
- Developed FastAPI endpoints and JSON/SQLite session recording, with disk writes outside the event loop.
- Built lap comparisons and session debriefs that handle incomplete telemetry, spectator changes, and in-game flashbacks.

**Stack:** Python, asyncio, FastAPI, React, TypeScript, WebSockets, SQLite.

[Case study and video demo](https://hiredarius.netlify.app/project?project=slipstream)

### Sentinel — Computer vision monitoring

A camera-monitoring application that detects people and vehicles in configurable zones and turns activity into searchable event history.

- Built a YOLO and OpenCV pipeline for zone-entry and zone-exit detection.
- Delivered live video and event updates through FastAPI, MJPEG streaming, WebSockets, and a React dashboard.
- Added PostgreSQL/SQLAlchemy persistence, snapshot-retention cleanup, Docker Compose orchestration, and backend tests.

**Stack:** Python, FastAPI, React, TypeScript, OpenCV, YOLO, PostgreSQL, SQLAlchemy, Docker.

[Read the case study](https://hiredarius.netlify.app/project?project=sentinel)

### Tune / TuneCraft — Music marketplace

A marketplace connecting producers and artists through beat discovery, profiles, music listings, and purchasing workflows.

- Built interfaces for browsing beats, managing producer profiles, and uploading tracks.
- Developed Stripe checkout and purchase-history workflows.
- Implemented authentication and access controls across the marketplace.

**Stack:** React, JavaScript, Firebase, Stripe.

[Visit Tune](https://tuneworld.org) · [Read the case study](https://hiredarius.netlify.app/tunecraft)

### Resume Craft — Resume and application workspace

A local application that connects source accomplishments, job-specific resume drafts, exports, and application history.

- Built evidence selection and editable drafts that retain the original source material and submitted versions.
- Developed PDF and LaTeX exports, revision-checked saves, draft recovery, and validated backup/restore workflows.
- Integrated optional OpenAI rewriting with structured suggestions and a source-based fallback when AI is unavailable.

**Stack:** JavaScript, Node.js, Python, ReportLab, OpenAI API.

[Read the case study](https://hiredarius.netlify.app/project?project=resume-craft)

## Experience

**Vybe · Software Engineer Intern**

- Developed user-relationship, friend-management, notification, and profile workflows.
- Built group-management features with invite codes, membership validation, privacy controls, and role-based access.
- Implemented protected routes, ownership checks, Google OAuth integration, and token persistence.
- Extended PostgreSQL schemas and migrations for social graphs, memberships, and user activity.

## Technical skills

| Area | Technologies |
| --- | --- |
| Languages | Python, TypeScript, JavaScript, Java, SQL |
| Backend | FastAPI, Node.js, Express, Spring Boot, REST APIs, WebSockets |
| Frontend | React, Next.js |
| Data | PostgreSQL, SQLite, MySQL, Supabase, Firebase |
| Infrastructure | Docker, AWS, GitHub Actions |
| Testing and validation | Pytest, Jest, Vitest, JUnit, Zod |

## More work

- **[Loom AI](https://hiredarius.netlify.app/loomai):** Customer intelligence with account-health scoring, activity analysis, and AI-generated engagement recommendations. Built with Java, Spring Boot, React, PostgreSQL, and OpenAI APIs.
- **AeroBalance:** Aircraft weight-and-balance calculations, saved trip workflows, and server-side validation using TypeScript, Node.js, Express, PostgreSQL, and Zod.

Explore more projects in my [portfolio](https://hiredarius.netlify.app/#work).

## Let's connect

I'm interested in software that connects engineering with music, motorsport, and practical user needs. If you're hiring or would like to discuss my work, reach out on [LinkedIn](https://www.linkedin.com/in/darius-robinson-james/) or [email me](mailto:dariusjamesrobinson@gmail.com).
