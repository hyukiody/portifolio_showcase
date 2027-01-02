# Henrique Yukio — Systems Engineering Notebook

**Live Portal:** https://hyukiody.github.io/portifolio_showcase/

Static, bilingual (`PT-BR` / `EN`) engineering notebook with zero build step, zero tracking, and portable static assets.

## Tracks at a Glance

| Track | Status | Scope | Route |
| :--- | :--- | :--- | :--- |
| **Local Agent Operations** | Verified | 1 GPU (8–12 GB VRAM) · Linux · time-multiplexed agents | `#/tracks/operacoes-agentes-locais` |
| **Passive Local Processing in Rust** | In validation | Linux host · strict CPU/RAM caps · bursty disk I/O | `#/tracks/processamento-local-passivo` |
| **Reactive Hooks & Checkpointing in Go** | Conceptual | Spot instances · 30–120 s eviction · batch workloads | `#/tracks/servicos-web-hooks-inteligentes` |

## Foundations

| Note | Stage | Scope | Route |
| :--- | :--- | :--- | :--- |
| **Boundary Values** | Conceptual | No heap · fixed width · copy by value | `#/foundations/value-partition` |

## Notes

- **Evidence Split:** Home filters match stage (`All` / `Verified` / `In validation` / `Conceptual`); each note separates **Intuition**, **Measured**, **Failures**, and **Assumptions**.
- **Language:** `?lang=pt|en` → `localStorage` (`showcase_lang`) → browser locale → `pt-BR`.
- **Privacy:** Zero first-party analytics or cookies; `<meta name="referrer" content="no-referrer" />`; `rel="noopener noreferrer"` on external links; fonts load from Google Fonts (`OFL-1.1`).
- **Hosting:** Static HTML, pre-compiled `assets/styles.css`, `1200×896` covers, `1200×630` social preview, and subpath-safe `404.html` redirect.

## License & Authorship

- **Code** (`index.html` markup/scripts, `404.html`): [`MIT`](LICENSE) — Copyright © 2026–2027 Henrique Yukio (`assets/styles.css` bundles Tailwind CSS v3.4.17 under MIT).
- **Prose:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/legalcode) (`CC-BY-4.0`) — attribute *Henrique Yukio, Systems Engineering Notebook*.
- **Images & External Works:** Cover illustrations (`assets/images/*.jpg`) are AI-generated assets retaining embedded C2PA metadata (excluded from the prose license); `og-thumbnail.jpg` composites previews of those covers. Linked external works keep their original licenses.

## Structure

```text
.
├── .gitignore
├── .nojekyll
├── 404.html
├── LICENSE
├── README.md
├── index.html
├── examples/
│   └── value_partition_lite.h
└── assets/
    ├── styles.css
    └── images/
        ├── carbon-compute-scheduler.jpg
        ├── edge-storage-tiering.jpg
        ├── local-agent-orchestrator.jpg
        └── og-thumbnail.jpg
```

## Contact

- **Email:** hyukio.yama@gmail.com
- **GitHub:** https://github.com/hyukiody
