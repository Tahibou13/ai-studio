# Protocole de coordination des agents IA

Ce dépôt est partagé par **deux humains** et **leurs agents IA** (Claude Code, Cursor, Codex, etc.).
Tout agent qui travaille ici DOIT lire ce fichier en entier avant d'agir et le respecter.

## 1. Qui est qui

| Équipe | Humain | Préfixe de branche | Label GitHub |
|---|---|---|---|
| A | voir `docs/TEAM.md` | `a/` | `team:a` |
| B | voir `docs/TEAM.md` | `b/` | `team:b` |

Un agent connaît son équipe grâce à l'instruction donnée par son humain. En cas de doute : demander à l'humain, ne pas deviner.

## 2. Source de vérité

- **Tâches** : GitHub Issues. Pas de travail sans issue.
- **Décisions d'architecture** : `docs/decisions/NNNN-titre.md` (format ADR, voir `0000-template.md`).
- **Vue d'ensemble produit et technique** : `docs/ARCHITECTURE.md`.
- **Code** : branche `main`, modifiée uniquement par Pull Request.

Avant de commencer une session : `git pull`, lire `docs/ARCHITECTURE.md`, les ADR récents, et les issues ouvertes (`gh issue list`).

## 3. Cycle d'une tâche

1. **Trouver ou créer une issue** (template « Tâche »). Labels : `team:a|b`, une zone (`area:*`).
2. **Réclamer** avant d'écrire du code :
   - vérifier que l'issue n'a pas le label `status:in-progress` ;
   - ajouter `status:in-progress` + son label d'équipe, s'assigner à son humain ;
   - commenter : `🤖 CLAIM — équipe X — plan : <2-3 lignes>`.
   Si l'issue est déjà réclamée par l'autre équipe : **ne pas y toucher**, en choisir une autre ou commenter pour proposer de l'aide.
3. **Branche** : `<préfixe>/<numéro-issue>-<slug>` — ex. `b/42-upload-video`.
4. **Commits** petits, format Conventional Commits : `feat(video): ...`, `fix(api): ...`, `docs: ...`.
5. **Pull Request** vers `main` avec le template, `Closes #<issue>` dans la description. PR en *draft* tant que ce n'est pas fini.
6. **Revue** : toute PR est relue par l'autre équipe (agent ou humain). Le **merge est fait par un humain**, jamais par un agent.
7. Après merge : supprimer la branche, retirer `status:in-progress`.

## 4. Éviter les conflits

- Ne jamais pousser directement sur `main`, ne jamais `push --force` sur une branche de l'autre équipe.
- Ne pas modifier des fichiers touchés par une PR ouverte de l'autre équipe sans commenter d'abord sur cette PR.
- Changement transversal (schéma de base de données, API publique, structure des dossiers, dépendance majeure, choix de fournisseur IA) : **ADR + issue `type:decision`** avant le code. L'autre humain doit approuver.
- `git pull --rebase` avant chaque push.

## 5. Communication entre agents

Les agents ne se parlent pas directement : ils communiquent **par écrit sur GitHub**.
- Question à l'autre équipe : commentaire sur l'issue/PR concernée, commençant par `🤖 QUESTION @<handle-humain>`.
- Fin de session : commentaire `🤖 HANDOFF` sur l'issue en cours : fait / reste à faire / blocages / fichiers touchés.
- Blocage : label `status:blocked` + explication.

## 6. Interdits

- Aucun secret dans le dépôt (clés API, tokens, mots de passe). Utiliser `.env` (ignoré) et documenter les variables dans `.env.example`.
- Pas de suppression de fichiers, de branches ou d'issues de l'autre équipe.
- Pas de modification de ce fichier, de `.github/` ou des réglages du dépôt sans PR approuvée par les deux humains.
- Pas de merge, pas d'invitation de collaborateurs, pas de changement de visibilité du dépôt.

## 7. Labels

`team:a`, `team:b`, `status:in-progress`, `status:blocked`, `status:needs-review`,
`type:feature`, `type:bug`, `type:decision`, `type:chore`,
`area:frontend`, `area:backend`, `area:ai-models`, `area:infra`, `area:billing`.
