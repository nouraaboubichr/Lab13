# backend-cicd-lab

    git init -b main
    git add .
    git commit -m "Init structure lab 13"
    git remote add origin git@github.com:USER/backend-cicd-lab.git
    git push -u origin main

- Pull request : les trois CI (lint, tests, MySQL).
- Push sur `main` : CI, puis publication sur GHCR si les trois réussissent, puis CD Demo.
- Smoke test : définir la variable de dépôt `DEMO_URL` (Settings > Secrets and variables > Actions).

## Attention
Laravel 10 n'est plus maintenu. `block-insecure: false` dans `laravel-api/composer.json` permet de
l'installer malgré d'éventuels avis de sécurité : acceptable pour un lab, pas pour la production.
Après un premier `composer install`, versionnez `composer.lock`.
<img width="865" height="279" alt="image" src="https://github.com/user-attachments/assets/4362be16-3e92-4e08-bf82-f3c5c776dbe1" />

<img width="595" height="346" alt="image" src="https://github.com/user-attachments/assets/e31086ed-4563-4c70-b305-00db59e9fd96" />
