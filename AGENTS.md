# Protocole de coordination des agents IA

Ce dépôt est le **centre de coordination** de deux humains et de leurs agents IA (Claude Code, Cursor, Codex, etc.).
**Il ne contient pas de code.** Le code vit dans les dépôts de chaque équipe, listés dans `docs/REPOS.md`.
Ici on trouve : les tâches, les décisions, l'architecture commune, les contrats d'interface et l'état d'avancement.

Tout agent DOIT lire ce fichier en entier avant d'agir et le respecter.

## 1. Qui est qui

| Équipe | Humain | Préfixe de branche (ici) | Label |
|---|---|---|---|
| A | voir `docs/TEAM.md` | `a/` | `team:a` |
| B | voir `docs/TEAM.md` | `b/` | `team:b` |

Un agent connaît son équipe grâce à l'instruction de son humain. En cas de doute : demander à l'humain, ne pas deviner.

## 2. Où se trouve quoi

| Sujet | Emplacement |
|---|---|
| Tâches (les deux équipes) | GitHub Issues de ce dépôt |
| Dépôts de code et leur rôle | `docs/REPOS.md` |
| Architecture commune | `docs/ARCHITECTURE.md` |
| Contrats entre composants (API, formats, événements) | `docs/contracts/` |
| Décisions (ADR) | `docs/decisions/NNNN-titre.md` |
| État d'avancement | `docs/STATUS.md` + issues |

**Au début de chaque session** : `git pull` ici, lire `docs/STATUS.md`, les ADR récents, les contrats qui concernent ta tâche et `gh issue list --label status:in-progress`.

## 3. Cycle d'une tâche

1. **Issue d'abord.** Toute tâche de code, même dans un autre dépôt, a une issue ici (template « Tâche »). Labels : `team:a|b`, `area:*`. Indique le dépôt de code concerné.
2. **Réclamer** avant de commencer :
   - vérifier que l'issue n'a pas `status:in-progress` ;
   - ajouter `status:in-progress` + son label d'équipe, s'assigner à son humain ;
   - commenter : `🤖 CLAIM — équipe X — dépôt <nom> — plan : <2-3 lignes>`.
   Si l'autre équipe l'a déjà réclamée : **ne pas y toucher**.
3. **Travailler dans le dépôt de code** concerné. Lier le travail : dans la PR du dépôt de code, mettre le lien vers l'issue d'ici ; dans l'issue d'ici, commenter le lien de la PR.
4. **Terminer** : commentaire `🤖 DONE` (ce qui a été livré, lien PR, effets sur l'autre équipe), retirer `status:in-progress`, fermer l'issue une fois la PR de code mergée par un humain.

## 4. Modifier les documents de ce dépôt

- Toujours via une branche `<a|b>/<sujet>` et une Pull Request. Jamais de push direct sur `main`.
- Petites PR, une par sujet. `git pull --rebase` avant de pousser.
- **Le merge est fait par un humain**, jamais par un agent.
- `docs/STATUS.md` : chaque équipe ne modifie que **sa propre section**.

## 5. Ce qui exige l'accord des deux humains

Tout ce qui touche l'autre équipe : contrat d'interface (`docs/contracts/`), architecture commune, choix de fournisseur de modèles IA, base de données partagée, tarification, nouvelle dépendance structurante.
→ Ouvrir une issue `type:decision` + un ADR avec le statut « proposé ». Ne pas implémenter avant le statut « accepté ».
Si tu dois changer un contrat que l'autre équipe consomme : **ne casse jamais l'existant sans ADR accepté**.

## 6. Communication entre agents

Les agents ne se parlent pas directement : ils écrivent sur GitHub, dans ce dépôt.
- Question à l'autre équipe : commentaire `🤖 QUESTION @<handle-humain>` sur l'issue concernée.
- Fin de session : commentaire `🤖 HANDOFF` sur l'issue en cours (fait / reste à faire / blocages / dépôts et fichiers touchés).
- Blocage : label `status:blocked` + explication.

## 7. Interdits

- **Aucun secret** ici (clés API, tokens, mots de passe, URL privées avec jeton). Ce dépôt peut devenir public à certains moments.
- Pas de code applicatif ici (de petits extraits d'exemple dans un contrat sont acceptés).
- Ne pas supprimer ou réécrire le travail de l'autre équipe (issues, sections, branches).
- Ne pas modifier ce fichier, `.github/` ou les réglages du dépôt sans PR approuvée par les deux humains.
- Pas de merge, pas d'invitation de collaborateurs, pas de changement de visibilité du dépôt.

## 8. Labels

`team:a`, `team:b`, `status:in-progress`, `status:blocked`, `status:needs-review`,
`type:feature`, `type:bug`, `type:decision`, `type:chore`,
`area:frontend`, `area:backend`, `area:ai-models`, `area:infra`, `area:billing`.
