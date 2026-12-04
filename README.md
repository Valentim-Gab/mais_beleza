<div align="center">

# + Beleza

Português | [English](README.en.md)

Site institucional de um espaço de beleza e terapias holísticas, que apresenta os serviços de "beleza externa" e "beleza interna" e leva o visitante direto aos canais de contato.

![Next.js](https://img.shields.io/badge/Next.js_14-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Sass](https://img.shields.io/badge/Sass-CC6699?style=for-the-badge&logo=sass&logoColor=white)
![shadcn/ui](https://img.shields.io/badge/shadcn%2Fui-000000?style=for-the-badge&logoColor=white)

</div>

## Sobre o projeto

O + Beleza reúne serviços estéticos e terapêuticos. O site foi pensado para ser a vitrine do espaço: um banner principal, os serviços separados em duas categorias e botões que levam ao Instagram, Facebook, WhatsApp (com mensagem pronta) e e-mail.

## Funcionalidades

- Banner principal com chamada para contato.
- **Beleza externa**: cabelo, unhas, sobrancelha, estética facial e estética corporal.
- **Beleza interna**: consulta de tarot terapêutico, terapia de reiki tibetano e massagem.
- Botões de serviço com ícone e cor próprios e âncoras para cada seção.
- Contatos com links diretos para redes sociais, WhatsApp e e-mail.
- Header com versões desktop e mobile (menu em drawer) e página 404.

## Tecnologias e o que pratiquei

| Tecnologia | O que pratiquei |
|---|---|
| Next.js 14 (App Router) + React 18 | Páginas com Server Components, layout raiz, metadados e `not-found` |
| TypeScript | Interfaces para serviços e contatos |
| `next/font` e `next/image` | Fonte Oleo Script do Google Fonts e imagens otimizadas |
| Tailwind CSS + Sass | Utilitários combinados com estilos por componente |
| shadcn/ui, tailwind-variants, CVA, tailwind-merge | Base de componentes e variantes |
| Iconify (plugin Tailwind) + Lucide | Ícones por classe, como `icon-[mdi--instagram]` |
| Camada de serviços | `ServiceService` e `ContactService` concentram o conteúdo, separando dados da interface |

## Estrutura do projeto

```
src/
├── app/
│   ├── (home)/page.tsx     # página inicial
│   ├── sobre/page.tsx      # página "sobre" (em construção)
│   ├── layout.tsx
│   └── not-found.tsx
├── components/
│   ├── header/             # desktop, mobile e navbar
│   ├── home/               # banner e cards de beleza externa e interna
│   ├── cards/ e buttons/   # cartão e botão de serviço
├── services/               # ServiceService e ContactService
└── interfaces/
```

## Como executar

```bash
pnpm install
pnpm dev
```

Para produção: `pnpm build` e `pnpm start`.

## Autor

**Gabriel Valentim Xavier de Arruda**, desenvolvedor de software Full Stack e Tech Lead, com foco em Frontend.

[![Portfólio](https://img.shields.io/badge/Portfólio-valentim.software-8B6CF0?style=flat-square)](https://valentim.software)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-valentim--gab-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/valentim-gab)
[![GitHub](https://img.shields.io/badge/GitHub-Valentim--Gab-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Valentim-Gab)
