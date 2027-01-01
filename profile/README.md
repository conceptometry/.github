# Conceptometry

**A technology-first tuition centre. This is some of the software we built for it.**

[Visit conceptometry.com](https://conceptometry.com) to see who we are and how we teach.

## Why a tuition centre has a GitHub

Conceptometry LMS began as a custom learning management system for one maths centre, run by a teacher whose son writes software. Teaching came first. The software was there to take care of everything around it: lecture timetables, assignments, submissions and feedback.

We have since made the code public, so that other teachers, students and developers can read it, learn from it or build on it.

## What the LMS does

**For teachers**

- Invite students by email and manage their profiles
- Schedule regular and extra lectures
- Create assignments, attach material and set due dates
- Review submissions, then give marks and remarks

**For students**

- See upcoming lectures and assignments
- Submit work online
- View marks and remarks

## Repositories

| Repository | What it is | Built with |
|---|---|---|
| [backend](https://github.com/conceptometry/backend) | REST API for accounts, lectures, assignments and submissions | Node.js, Express, MongoDB, Docker |
| [frontend-teachers](https://github.com/conceptometry/frontend-teachers) | Teacher dashboard | Next.js, TypeScript, Material UI |
| [frontend-students](https://github.com/conceptometry/frontend-students) | Student dashboard | Next.js, TypeScript, Material UI |
| [backend-api-docs](https://github.com/conceptometry/backend-api-docs) | API reference, [readable online](https://conceptometry-api-docs.netlify.app) | HTML |
| [teacher_class_scheduling](https://github.com/conceptometry/teacher_class_scheduling) | A newer class scheduling tool, only just started | React, Vite, Tailwind CSS |

## How it fits together

```mermaid
flowchart LR
    T[Teacher dashboard] --> A[Backend API]
    S[Student dashboard] --> A
    A --> D[(MongoDB)]
    A --> F[File storage]
    A --> E[Email]
```

## Exploring the code

1. Start with **backend**. Rename `src/config/config.env.env` to `config.env`, add your own values, then run `npm install` and `npm run dev` inside `src`.
2. In either dashboard, set `NEXT_PUBLIC_API_URI` and `API_URI` to your API address, for example `http://127.0.0.1:5000/api/v1`.
3. Run `yarn install` and `yarn dev`. The student dashboard opens on port 3000 and the teacher dashboard on port 8080.

Set `NODE_ENV=development` in the backend config, and open the dashboards at `127.0.0.1` instead of `localhost`, so that the API accepts their requests.

## Project status

The LMS was written mainly in 2020 and 2021 and is **not actively maintained**. Its dependencies are old, so update and review them before using it with real students. It is best treated as a reference or a starting point.

We are now exploring smaller, custom tools for teaching, built with the help of generative AI.

## Licence

Licences are set per repository. Please check for a `LICENSE` file in the one you want to use.

---

Built at [Conceptometry](https://conceptometry.com) by [Yashraj Pahwa](https://www.linkedin.com/in/yashrajpahwa/).
