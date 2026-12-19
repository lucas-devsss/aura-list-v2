<a id="readme-top"></a>

<div align="center">
  <h1 align="center">Aura-List v2</h1>

  <p align="center">
    A minimalist, dark-themed task manager with difficulty levels and filters.
  </p>

  <p align="center">
    <a href="https://aura-list-v2.vercel.app/">
      <img src="https://img.shields.io/badge/deploy-live-blue?style=for-the-badge&logo=vercel&logoColor=white" alt="Live site" />
    </a>
  </p>

  <h3>Built with</h3>

  <p>
    <img src="https://img.shields.io/badge/react-%2320232a.svg?style=for-the-badge&logo=react&logoColor=%2361DAFB" alt="React" />
    <img src="https://img.shields.io/badge/typescript-%23007ACC.svg?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
    <img src="https://img.shields.io/badge/vite-%23646CFF.svg?style=for-the-badge&logo=vite&logoColor=white" alt="Vite" />
    <img src="https://img.shields.io/badge/css3-%231572B6.svg?style=for-the-badge&logo=css3&logoColor=white" alt="CSS Modules" />
    <img src="https://img.shields.io/badge/eslint-%234B32C3.svg?style=for-the-badge&logo=eslint&logoColor=white" alt="ESLint" />
  </p>
</div>

<br />

## Table of Contents

- [About the Project](#about-the-project)
- [Preview](#preview)
- [Features](#features)
- [Project Goals](#project-goals)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
- [Lessons Learned](#lessons-learned)
- [Author](#author)

---

## About the Project

**Aura-List v2** is a web app for managing daily tasks. You can add, edit, delete and complete tasks, classify them by difficulty ("Difícil" as Hard, "Médio" as Medium, "Fácil" as Easy) and filter the list by difficulty or status. Everything is saved in the browser with `localStorage`.

It is the evolution of [Aura-List v1](https://github.com/Caio-Dev0/aura-list), originally built with Vanilla JavaScript. Version 2 was rebuilt from scratch with React and TypeScript, with a new architecture and a redesigned interface.

🔗 **[View the live project](https://aura-list-v2.vercel.app/)**

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Preview

| Desktop | Mobile |
| ------- | ------ |
| ![Desktop preview](./screenshots/desktop%20preview.webp) | ![Mobile preview](./screenshots/mobile%20preview.webp) |

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Features

- Add, edit, delete and complete tasks
- Classify tasks by difficulty and sort them automatically ("Difícil" as Hard > "Médio" as Medium > "Fácil" as Easy)
- Filter by difficulty and status (all, pending, completed)
- Toast notifications for validation errors
- Automatic persistence with `localStorage`
- Responsive, minimalist dark interface

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Project Goals

- Practice React and TypeScript fundamentals
- Improve on v1 by separating logic into custom hooks and styles into CSS Modules
- Redesign the interface with UI/UX concepts such as visual hierarchy and responsiveness

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Tech Stack

| Technology | Purpose |
| ---------- | ------- |
| React 19.2 | UI library |
| TypeScript 5.9 | Type safety |
| Vite 7.3 | Build tool and dev server |
| CSS Modules | Scoped component styles |
| ESLint | Code linting |
| Vercel | Deployment |

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Getting Started

```sh
# Clone the repository
git clone https://github.com/lucas-devsss/aura-list-v2.git
cd aura-list-v2

# Install dependencies
npm install

# Start the development server
npm run dev
```

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Lessons Learned

- Organizing a React project and separating responsibilities with custom hooks
- Typing props, state and functions with TypeScript
- Thinking in state and components instead of DOM manipulation
- Using derived state instead of storing values that can be calculated

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Author

**Caio Lucas**

- LinkedIn: [linkedin.com/in/lucas-devsss](https://www.linkedin.com/in/lucas-devsss/)
- GitHub: [@lucas-devsss](https://github.com/lucas-devsss)
- Instagram: [@lucas.devss](https://www.instagram.com/lucas.devss/)
- Portfolio: [lucas-devsss.vercel.app](https://lucas-devsss.vercel.app/)

<p align="right">(<a href="#readme-top">back to top</a>)</p>
