# devops-demo

Petite API Node.js (Express) utilisée comme support du cours d'introduction au DevOps.
L'objectif de la journée n'est pas l'application, mais le pipeline CI/CD qui la teste et la déploie sur Azure.

## Contenu

| Fichier | Rôle |
| --- | --- |
| `src/app.js` | L'application : routes `/` et `/health` |
| `src/server.js` | Démarrage du serveur sur le port `PORT` (fourni par Azure) ou 3000 |
| `test/app.test.js` | Tests avec le lanceur intégré à Node.js (`node:test`) |
| `eslint.config.js` | Configuration du linter |
| `package.json` / `package-lock.json` | Dépendances et scripts, versions verrouillées |

## Démarrer

Prérequis : Node.js 22 ou plus (déjà installé dans GitHub Codespaces).

```bash
npm ci          # installe exactement les versions du package-lock.json
npm run lint    # vérifie le style du code
npm test        # lance les tests
npm start       # démarre l'application sur http://localhost:3000
```

## Routes

| Route | Réponse |
| --- | --- |
| `GET /` | `{ "message": "Bonjour depuis Azure !", "version": "dev" }` |
| `GET /health` | `{ "status": "ok" }` |

La version affichée vient de la variable d'environnement `APP_VERSION`, que le pipeline renseigne avec le commit déployé.
