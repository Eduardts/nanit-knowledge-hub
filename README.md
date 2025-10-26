# Nanit Knowledge Hub

A Next.js-based knowledge hub website showcasing all Nanit engineering projects with integrated documentation.

## Project Structure

```
nanit-knowledge-hub/
├── next.config.js
├── public/
│   └── favicon.ico
├── src/
│   ├── pages/
│   │   ├── index.js           # Main landing page
│   │   └── projects/[slug].js # Dynamic pages for individual projects
│   ├── components/
│   │   └── ProjectCard.js     # Reusable project card component
│   ├── styles/
│   │   └── globals.css
│   └── lib/
│       └── github_parser.js   # Script to pull READMEs/Jupyter notebooks from GitHub
├── content/
│   └── projects/              # Directory for project markdown/MDX files
│       ├── materials-science.mdx
│       ├── electrical-engineering.mdx
│       └── ...
├── .github/
│   └── workflows/
│       └── build_deploy.yml   # GitHub Action for nightly rebuild
├── README.md
└── package.json               # Next.js dependencies
```

## Overview

Central hub for all Nanit engineering projects with automatic content updates from GitHub repositories.

## License

MIT License
