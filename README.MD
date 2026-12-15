# Apprentissage CI/CD

Dépôt dédié à l'apprentissage et à la mise en pratique de l'intégration continue (CI) et du déploiement continu (CD).

## Objectifs

- Comprendre le cycle de vie d'un pipeline automatisé.
- Configurer des vérifications automatiques (lint, tests unitaires, build).
- Automatiser le déploiement vers un environnement de test ou de production.
- Gérer les variables d'environnement et les secrets de manière sécurisée.

## Structure du projet

```text
.
├── .github/
│   └── workflows/
│       └── ci.yml          # Définition du pipeline
├── src/                    # Code source de l'application de démonstration
├── tests/                  # Tests automatisés
├── Dockerfile              # Image conteneurisée de l'application
└── README.md
