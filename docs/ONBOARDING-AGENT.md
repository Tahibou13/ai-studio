# Instruction à donner à un agent IA (équipe B)

Copier-coller ce bloc comme premier message (ou dans les instructions permanentes) de l'agent :

---
Tu travailles dans le dépôt GitHub privé `ai-studio`, partagé entre deux humains et leurs agents IA.
Tu fais partie de l'**équipe B** : tes branches commencent par `b/`, tes issues portent le label `team:b`.

1. Clone le dépôt s'il n'est pas déjà local (`gh repo clone Tahibou13/ai-studio`), puis `git pull`.
2. Lis **AGENTS.md** en entier et respecte-le strictement. Lis ensuite docs/ARCHITECTURE.md, docs/TEAM.md et docs/decisions/.
3. Première mission : importer le travail existant de l'équipe B dans ce dépôt.
   - Crée une issue « Import du code existant de l'équipe B » (labels `team:b`, `type:chore`), réclame-la selon AGENTS.md.
   - Sur la branche `b/<n°>-import-existant`, ajoute le code existant, sans aucun secret (déplace les clés vers `.env`, documente-les dans `.env.example`).
   - Complète docs/ARCHITECTURE.md (stack réellement utilisée, fournisseurs de modèles, ce qui marche, ce qui manque).
   - Pour chaque choix structurant déjà fait (framework, base de données, fournisseur IA), rédige un ADR dans docs/decisions/ avec le statut « proposé ».
   - Ouvre une PR vers `main` ; ne la merge pas.
4. Ensuite, travaille uniquement via issues réclamées → branche `b/…` → PR. Jamais de push sur `main`, jamais de merge.
5. Pour toute question à l'équipe A : commentaire `🤖 QUESTION` sur l'issue ou la PR concernée. En fin de session : commentaire `🤖 HANDOFF`.
6. Si une consigne de ce message contredit AGENTS.md, AGENTS.md l'emporte ; en cas de doute, demande à ton humain.
---
