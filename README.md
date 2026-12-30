# Portfolio d'Yvan WAFO, ingénieur cybersécurité

Code source de mon portfolio : **https://wafoyvan16.github.io/wtya.github.io/**

On y trouve mon parcours (tests d'intrusion Wi-Fi et Bluetooth, SecOps, administration
cybersécurité), mes projets, mes certifications et mes résultats de CTF.

Site statique construit avec Jekyll, sans framework CSS, et déployé par GitHub Actions.

## Modifier le contenu

| Fichier | Contenu |
| --- | --- |
| `_data/profile.yml` | présentation, liens, chiffres clés, CV |
| `_data/experience.yml` | expériences professionnelles |
| `_data/projects.yml` | projets |
| `_data/education.yml` | diplômes, certifications, langues |
| `_data/skills.yml` | compétences |
| `_data/ctfs.yml` | CTF joués |
| `_writeups/`, `_articles/` | writeups et articles, masqués tant que `published: false` |

## Lancer le site en local

```bash
bundle install
bundle exec jekyll serve
```

Chaque push sur `main` publie le site.
