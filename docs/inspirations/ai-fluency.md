# AI Fluency : cadre des 4D et cours « Framework and foundations »

L'*AI Fluency Framework* est un modèle de compétences pour travailler avec une IA, écrit par deux universitaires. Le cours « AI Fluency: Framework and foundations », produit avec Anthropic, l'enseigne à un public général. Ce n'est pas un SDLC : il décrit ce qu'un humain doit savoir faire, pas un processus.

| | Cours | Fiche du cadre |
|---|---|---|
| **Source** | https://academy.claude.com/courses/ai-fluency-framework-foundations | https://www-cdn.anthropic.com/b383cf6baddbfc72fdf8b0ed533a518e2872d531.pdf (une page) ; site des auteurs : https://aifluencyframework.org/ |
| **Auteur** | Rick Dakan (Ringling College of Art and Design), Joseph Feller (University College Cork) et Anthropic. Soutien de la Higher Education Authority (Irlande) | Rick Dakan, Joseph Feller et Anthropic |
| **Version étudiée** | Aucun numéro de version ni date de mise à jour sur la page. Mention « Copyright 2025 ». 14 leçons annoncées, environ 4 heures | Aucun numéro de version. Mention « Copyright 2025 » |
| **Consulté le** | 2026-11-15 | 2026-11-15 |
| **Licence** | **CC BY-NC-SA 4.0** : *« Copyright 2025 Rick Dakan, Joseph Feller, and Anthropic. Released under the CC BY-NC-SA 4.0 license. »* (section « Acknowledgments and license » de la page du cours) | **CC BY-NC-SA 4.0** : même mention, en pied de page de la fiche |
| **Niveau de reprise possible** | **Idée uniquement** : NC (pas d'usage commercial) est incompatible avec MIT, et SA imposerait la licence ([matrice](../licences.md)) | Idée uniquement, pour la même raison |
| **Niveau actuel** | Idée | Idée |

> Le site des auteurs annonce la même licence pour ses propres pages et pour les vidéos. Aucune version du cadre sous une licence plus permissive n'a été trouvée : aucun texte, schéma, exercice ni gabarit n'est repris.

---

## Synthèse

### Le cadre

La « maîtrise de l'IA » (*AI Fluency*) désigne une façon de travailler avec une IA qui soit à la fois efficace, efficiente, éthique et sûre. Le cadre la décrit par quatre compétences liées entre elles, les **4D**, faites de savoir-faire, de connaissances et de valeurs.

| Compétence | En une phrase | Ses trois composantes |
|---|---|---|
| **Délégation** (*Delegation*) | Fixer le but, puis décider si, quand et comment faire intervenir l'IA | Connaître le problème (but et nature du travail, **avant** de faire intervenir l'IA) ; connaître l'outil (ce que les systèmes savent faire ou non) ; répartir les tâches entre l'humain et l'IA |
| **Description** (*Description*) | Dire à l'IA ce qu'on attend, assez clairement pour qu'elle puisse agir | Décrire le **produit** (livrable, format, public, style) ; décrire le **procédé** (la méthode à suivre) ; décrire la **conduite** (comment l'IA doit se comporter pendant le travail : concise ou détaillée, contradictrice ou accommodante) |
| **Discernement** (*Discernment*) | Juger ce que l'IA rend et comment elle s'y prend | Juger le **produit** (exactitude, pertinence, cohérence) ; juger le **procédé** (erreurs de raisonnement, oublis) ; juger la **conduite** (son comportement a-t-il servi le travail ?) |
| **Diligence** (*Diligence*) | Assumer ce qu'on fait avec l'IA et la façon dont on le fait | À la **création** (quel système, quelles données lui sont confiées) ; par la **transparence** (dire le rôle de l'IA à ceux qui doivent le savoir) ; au **déploiement** (vérifier ce qu'on diffuse et s'en porter garant) |

La Description et le Discernement se répondent terme à terme : les trois choses qu'on décrit sont les trois choses qu'on juge.

### Trois façons de travailler avec une IA

- **Automatisation** : l'IA exécute une tâche précise sur instruction.
- **Augmentation** : l'humain et l'IA réfléchissent et produisent ensemble.
- **Agentivité** (*Agency*) : l'humain configure l'IA pour qu'elle travaille seule en son nom. Il ne dirige plus chaque action : il règle ce qu'elle sait et la façon dont elle se comporte.

Les quatre compétences valent pour les trois modes. Le cours présente le cadre comme durable : il doit rester valable quand les modèles changent.

### Ce que le cours fait pratiquer

- **Un plan de délégation.** Sur un projet d'une heure, l'apprenant demande à l'IA de le questionner jusqu'à ce que le but soit clair. Il découpe ensuite le travail, et décide pour chaque tâche qui la fait : l'humain, l'IA, ou les deux ensemble. Le cours le dit : le but n'est pas de tout automatiser.
- **La boucle Description-Discernement.** Pour chaque tâche : décrire, juger, affiner, puis **intégrer**. À cette dernière étape, l'humain ajoute sa propre expertise, choisit ce qu'il garde, et prend la responsabilité du résultat.
- **Le discernement demande de l'expertise.** Un exercice fait juger trois explications d'un sujet que l'apprenant connaît bien, puis lui demande comment un non-expert s'en sortirait.
- **Une déclaration de diligence** (*AI diligence statement*). Un court texte joint au travail : quels systèmes d'IA ont servi, à quelles tâches, comment le résultat a été relu, et qui en répond. Les auteurs en publient une pour le cours lui-même : il a été écrit avec un modèle Claude, relu et assumé par eux.
- **Les limites des modèles**, à connaître pour bien déléguer : date de fin des connaissances, réponses fausses mais plausibles, taille de la fenêtre de contexte, raisonnements complexes.
- **Six techniques de prompt** : donner le contexte, montrer des exemples, poser les contraintes, découper en étapes, laisser réfléchir avant de répondre, fixer un rôle ou un ton.

---

## Ce que JDLC peut en retenir

### Confirmations de choix existants

| # | Idée | Ce que ça donnerait dans JDLC | Convergence |
|---|---|---|---|
| 1 | **Connaître le problème avant de déléguer** | Appuie l'ordre du cycle : le cadre et les critères d'acceptation existent avant qu'un agent réalise. | Principe 9, [ADR-0017](../adr/0017-cycle-complet.md), [synthèse](../synthese-des-sources.md) 1.1 |
| 2 | **Juger demande de l'expertise** | Appuie le principe 9 : un humain ne confie que ce qu'il sait évaluer. L'exercice du cours en donne une démonstration simple, utilisable dans la documentation. | Principe 9, manifeste AIDD, [ADR-0016](../adr/0016-comprendre-le-tronc.md) |
| 3 | **Décrire, juger, affiner, intégrer** | C'est la boucle entre l'agent réalisateur et l'agent vérificateur, fermée par un humain à la pull request. Différence : dans le cours, la même personne décrit et juge ; JDLC sépare celui qui écrit de celui qui vérifie. | Synthèse 1.3, [ADR-0017](../adr/0017-cycle-complet.md) |
| 4 | **L'humain se porte garant de ce qu'il diffuse** (diligence au déploiement) | Sens des portes « pull request » et « publication » : un humain y engage sa responsabilité, sur preuve. | Principes 6 et 8 |
| 5 | **Se faire questionner jusqu'à ce que le but soit clair** | Confirme le cadrage par entretien, mené par un agent avec un humain. | [Launch your agent](anthropic-skills.md), synthèse 2.10 |
| 6 | **Des compétences qui survivent aux modèles** | Rejoint l'idée que les composants de JDLC sont des hypothèses à réévaluer, alors que ses principes doivent tenir. | Synthèse 1.7, principe 1 |

### Idées nouvelles

| # | Idée | Ce que ça donnerait dans JDLC | Convergence |
|---|---|---|---|
| 7 | **Trois choses à décrire : produit, procédé, conduite** | Une grille pour relire le gabarit de ticket et les briefings de sous-agents. Le gabarit de l'[ADR-0019](../adr/0019-etats-et-gabarit-du-ticket.md) couvre le produit (critères d'acceptation) et une partie du procédé (profil, plan pour le tronc). La **conduite** de l'agent (quand il s'arrête, ce qu'il annonce, comment il pose ses questions) n'est écrite nulle part au niveau du ticket : elle relève du profil de travail ([ADR-0014](../adr/0014-profils-de-travail.md)) et des réglages de l'instance. À vérifier quand les profils seront conçus. | **Nouveau** comme grille ; rejoint le briefing des sous-agents ([conférences d'Erik S.](anthropic-talks-erik.md)) |
| 8 | **Trois choses à juger : produit, procédé, conduite** | Dans JDLC, l'agent vérificateur juge le **produit**, contre la spec du ticket et le cadre, sans recevoir le raisonnement de l'agent réalisateur ([ADR-0017](../adr/0017-cycle-complet.md)). Le procédé et la conduite ne peuvent donc pas être jugés par lui sans affaiblir son contexte neuf. Ils relèvent de l'évaluation de JDLC lui-même, qui regarde déjà la trajectoire d'un agent (synthèse 2.5). Le cours y ajoute la conduite : l'agent a-t-il respecté ses arrêts, dit ce qu'il faisait, signalé ses doutes ? C'est « dire ce qu'on fait, faire ce qu'on dit » appliqué aux agents. | **Nouveau** pour la conduite ; complète la synthèse 2.5 (noter le résultat ou le chemin) et l'[ADR-0021](../adr/0021-accompagner-l-humain.md) |
| 9 | **Trois modes : automatisation, augmentation, agentivité** | Un vocabulaire pour expliquer à un humain la posture attendue à chaque étape du cycle. Cadrer et concevoir, c'est de l'augmentation : un humain et un agent construisent ensemble. Réaliser les tickets, c'est de l'agentivité : un humain a réglé le cadre et les règles, des agents travaillent seuls. Utile pour la documentation de l'utilisateur, sans devenir un mot du glossaire à ce stade. | **Nouveau** ; rejoint le principe 6 et l'[ADR-0012](../adr/0012-autonomie-gagnee.md) |
| 10 | **Une déclaration de diligence** | Un artefact court, au niveau du **projet** : quels agents interviennent, sur quelles étapes, comment leur travail est vérifié, quels humains en répondent. JDLC pourrait la proposer à l'initialisation, à partir du cadre validé, et un humain la validerait. Le dépôt de JDLC pourrait en porter une : sa documentation est écrite avec un agent et relue par son auteur. | **Nouveau** ; rejoint [DORA](dora-2025.md) #9 (position claire sur l'IA) |
| 11 | **Diligence à la création : quel système, quelles données** | Le cadre d'un projet pourrait dire quelles données un agent a le droit de lire ou d'envoyer à l'extérieur. Aujourd'hui, l'[ADR-0018](../adr/0018-exigences-de-qualite.md) sur les exigences de qualité ne cite que la détection de secrets, laissée aux outils du projet cible. | **Nouveau** comme rubrique ; rejoint les permissions par paliers ([Anthropic](anthropic.md)) |
| 12 | **« Qui fait quoi » est une décision explicite, tâche par tâche** | Le découpage d'un lot décide déjà du profil de chaque ticket. Le cours ajoute un cas que JDLC ne nomme pas : la tâche qu'un humain garde pour lui. Question ouverte : un ticket peut-il être réalisé par un humain, et que devient alors le rôle de vérificateur ? | **Nouveau** comme question ; touche l'[ADR-0008](../adr/0008-ticket-unite-de-travail.md) et l'[ADR-0017](../adr/0017-cycle-complet.md) |
| 13 | **Un cours public comme prérequis** | La documentation de l'utilisateur, encore à écrire ([ADR-0021](../adr/0021-accompagner-l-humain.md)), pourrait renvoyer vers ce cours pour les bases, par un simple lien. JDLC n'a pas à réenseigner ce qu'est un modèle de langage. | **Nouveau** ; sert le principe 13 |

Aucune de ces idées n'est décidée. Les idées 10, 11 et 12 demanderaient un ADR si l'auteur les retient.

## Ce qu'on écarte ou relativise

- **Le contexte d'écriture.** Le cours s'adresse à une personne seule, non développeuse, qui converse avec un assistant. Il ne traite ni le travail en équipe, ni plusieurs instances, ni des agents qui tiennent plusieurs tickets à la fois. Le mode « agentivité » y est défini, pas outillé. Les idées ci-dessus sont des transpositions, à relire dans ce sens.
- **Un cadre normatif, sans mesure.** Le cours dit ce qu'il faut savoir faire. Dans ce qui a été lu, il ne s'appuie sur aucune donnée d'usage, contrairement à [DORA](dora-2025.md). Un accord entre ce cours et les publications d'Anthropic ne vaut pas convergence : Anthropic est coauteur.
- **Les bases de l'IA générative et les six techniques de prompt.** Elles sont justes et connues. La [documentation de Claude Code](claude-code-docs.md) et les notes sur les skills couvrent mieux l'écriture de consignes pour des agents.
- **Le badge, le quiz et les exercices.** Hors sujet pour JDLC.
- **La licence.** CC BY-NC-SA 4.0 : idées uniquement. Les définitions de cette note sont reformulées ; les trois noms de modes et les quatre noms de compétences sont cités comme termes du cadre.

## Limites de cette analyse

- **Lu** : la page du cours, les leçons 2, 3, 5, 6, 7, 8, 9, 10, 11, 12 et la conclusion, la fiche du cadre, la page d'accueil du site des auteurs.
- **Non lu** : les transcriptions des vidéos (seuls les résumés écrits des leçons ont été lus), les leçons 1 et 4, le quiz, les activités complémentaires, et les trois PDF d'accompagnement de la page du cours. Le document de synthèse détaillé du cadre, publié par Ringling College, n'a pas été lu non plus.
- **Méthode** : les pages ont été lues par un outil qui en rend un résumé. Seule la fiche du cadre a été lue directement : les définitions des 4D, des trois modes et la mention de licence y ont été contrôlées. Les composantes de chaque compétence et le contenu des exercices viennent des résumés.
- **Un indice de remaniement** : la leçon 11 renvoie au plan « de la leçon 5 », alors que ce plan se construit à la leçon 7, et le site des auteurs annonce 12 leçons là où la page en annonce 14. Le cours a sans doute été renuméroté ; la version lue n'est pas datée.

## Sources secondaires

- [Synthèse pratique du cadre](https://ringling.libguides.com/ai/framework) (Ringling College) : le document de référence, plus détaillé que la fiche. Non étudié.
- Trois autres cours des mêmes auteurs, cités par leur site : *Teaching AI Fluency*, *AI Fluency for Educators*, *AI Fluency for Students*. Non étudiés, et tournés vers l'enseignement.
