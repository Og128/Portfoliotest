# Portfolio — React

## Setup

```bash
npm install
npm run dev
```

Ouvre http://localhost:3000 dans ton navigateur.

---

## Structure des fichiers

```
src/
├── data/
│   ├── site.json        ← Meta, about, skills, expériences, formations
│   └── projects.json    ← Liste des projets (1 objet = 1 projet)
│
├── components/          ← Tous les blocs UI réutilisables
├── pages/               ← Pages complètes (Home, Projects, ProjectDetail)
├── hooks/               ← useLang (FR/EN), useInView (animations)
└── styles/
    └── global.css       ← Variables CSS, reset, utilitaires
```

---

## Ajouter un projet

Dans `src/data/projects.json`, ajoute un objet à la fin du tableau :

```json
{
  "id": "mon-projet",
  "slug": "mon-projet",
  "title": "Nom du projet",
  "type": "dev",             // "dev" | "pm" | "both"
  "category": {
    "fr": "Description courte FR",
    "en": "Short description EN"
  },
  "year": "2024",
  "tags": ["React", "Jira"],
  "summary": {
    "fr": "Résumé court affiché sur la card",
    "en": "Short summary shown on the card"
  },
  "cover": "",               // URL image optionnelle
  "featured": true,          // Affiché sur la home page si true
  "sections": [
    {
      "type": "text",
      "title": { "fr": "Contexte", "en": "Context" },
      "content": { "fr": "...", "en": "..." }
    },
    {
      "type": "list",
      "title": { "fr": "Ce que j'ai fait", "en": "What I did" },
      "items": {
        "fr": ["Point 1", "Point 2"],
        "en": ["Point 1", "Point 2"]
      }
    }
  ],
  "links": {
    "live": "https://...",
    "github": "https://..."
  }
}
```

Le projet aura automatiquement sa page à `/projects/mon-projet`.

---

## Types de sections disponibles

| type | description |
|------|-------------|
| `text` | Paragraphe texte |
| `list` | Liste à puces avec flèches |

---

## Variables de couleur (global.css)

| Variable | Usage |
|----------|-------|
| `--dev` | Cyan électrique — identité développeur |
| `--pm` | Orange ember — identité chef de projet |
| `--bg` / `--bg2` / `--bg3` | Fonds sombres hiérarchiques |
| `--text` / `--text2` / `--text3` | Niveaux de texte |
# Portfoliotest
