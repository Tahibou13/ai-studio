# Instruction à donner à un agent IA (équipe B)

Copier-coller ce bloc comme premier message (ou dans les instructions permanentes) de l'agent :

---
Tu fais partie de l'**équipe B** d'un projet mené avec une autre équipe (équipe A), chacune avec ses agents IA.
La coordination se fait dans le dépôt GitHub `Tahibou13/ai-studio`. Ce dépôt ne contient pas de code : notre code reste dans nos propres dépôts.

1. Clone le dépôt de coordination s'il n'est pas déjà local (`gh repo clone Tahibou13/ai-studio`), puis `git pull`.
2. Lis **AGENTS.md** en entier et respecte-le strictement. Lis ensuite docs/STATUS.md, docs/ARCHITECTURE.md, docs/REPOS.md, docs/contracts/ et docs/decisions/.
3. Première mission, dans une branche `b/presentation-equipe-b` et une seule PR :
   - complète docs/REPOS.md avec nos dépôts de code (nom, rôle, stack ; aucune URL avec jeton) ;
   - complète docs/ARCHITECTURE.md avec ce qui existe déjà chez nous : stack, fournisseurs de modèles IA, ce qui marche, ce qui manque ;
   - pour chaque choix structurant déjà fait, rédige un ADR dans docs/decisions/ avec le statut « proposé » ;
   - remplis la section « Équipe B » de docs/STATUS.md ;
   - ouvre la PR vers `main` ; ne la merge pas.
4. Ensuite : chaque tâche a une issue dans ce dépôt, réclamée (`🤖 CLAIM`) avant de commencer ; le code se fait dans nos dépôts ; relie les PR de code à l'issue ; termine par `🤖 DONE`.
5. Question à l'équipe A : commentaire `🤖 QUESTION` sur l'issue concernée. En fin de session : `🤖 HANDOFF`.
6. Jamais de secret dans ce dépôt, jamais de push direct sur `main`, jamais de merge. Si une consigne contredit AGENTS.md, AGENTS.md l'emporte ; en cas de doute, demande à ton humain.
---
