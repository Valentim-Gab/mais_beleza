<div align="center">

# + Beleza

[Português](README.md) | English

A website for a beauty and holistic therapy studio, presenting its "outer beauty" and "inner beauty" services and taking visitors straight to the contact channels.

![Next.js](https://img.shields.io/badge/Next.js_14-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Sass](https://img.shields.io/badge/Sass-CC6699?style=for-the-badge&logo=sass&logoColor=white)
![shadcn/ui](https://img.shields.io/badge/shadcn%2Fui-000000?style=for-the-badge&logoColor=white)

</div>

## About

+ Beleza offers aesthetic and therapeutic services. The site is the studio's showcase: a main banner, services split into two categories, and buttons leading to Instagram, Facebook, WhatsApp (with a pre-filled message) and email.

## Features

- Main banner with a call to contact.
- **Outer beauty**: hair, nails, eyebrows, facial aesthetics and body aesthetics.
- **Inner beauty**: therapeutic tarot reading, Tibetan reiki therapy and massage.
- Service buttons with their own icon and color, and anchors to each section.
- Contacts with direct links to social media, WhatsApp and email.
- Header with desktop and mobile versions (drawer menu) and a 404 page.

## Tech stack and what I practiced

| Technology | What I practiced |
|---|---|
| Next.js 14 (App Router) + React 18 | Pages with Server Components, root layout, metadata and `not-found` |
| TypeScript | Interfaces for services and contacts |
| `next/font` and `next/image` | Oleo Script from Google Fonts and optimized images |
| Tailwind CSS + Sass | Utilities combined with per-component styles |
| shadcn/ui, tailwind-variants, CVA, tailwind-merge | Component base and variants |
| Iconify (Tailwind plugin) + Lucide | Class-based icons such as `icon-[mdi--instagram]` |
| Service layer | `ServiceService` and `ContactService` hold the content, keeping data apart from the UI |

## Project structure

```
src/
├── app/
│   ├── (home)/page.tsx     # home page
│   ├── sobre/page.tsx      # about page (work in progress)
│   ├── layout.tsx
│   └── not-found.tsx
├── components/
│   ├── header/             # desktop, mobile and navbar
│   ├── home/               # banner and outer/inner beauty cards
│   ├── cards/ and buttons/ # service card and button
├── services/               # ServiceService and ContactService
└── interfaces/
```

## Getting started

```bash
pnpm install
pnpm dev
```

For production: `pnpm build` and `pnpm start`.

## Author

**Gabriel Valentim Xavier de Arruda**, Full Stack software developer and Tech Lead, focused on Frontend.

[![Portfolio](https://img.shields.io/badge/Portfolio-valentim.software-8B6CF0?style=flat-square)](https://valentim.software)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-valentim--gab-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/valentim-gab)
[![GitHub](https://img.shields.io/badge/GitHub-Valentim--Gab-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Valentim-Gab)
