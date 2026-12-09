# Anthropic : « Unhobbling agent harnesses »

Un article du blog claude.dev sur les **harnais** d'agents : tout ce qui entoure le modèle (consignes, outils, sous-agents, limites). Sa thèse : une structure ajoutée pour compenser une faiblesse d'un ancien modèle devient une entrave quand le modèle progresse. Il liste neuf anti-motifs et donne une conduite à tenir.

| | |
|---|---|
| **Source** | https://claude.dev/blog/unhobbling-agent-harnesses/ (version markdown : https://claude.dev/blog/unhobbling-agent-harnesses.md) |
| **Auteur** | Lance Martin (Anthropic) |
| **Version étudiée** | Publié le 2026-12-08. Aucune date de mise à jour |
| **Consulté le** | 2026-12-09 |
| **Licence** | Aucune mention de licence ni de droit de réutilisation, dans la page comme dans sa version markdown. Tous droits réservés par défaut |
| **Niveau de reprise possible** | **Idée uniquement** ([matrice](../licences.md)) |
| **Niveau actuel** | Idée |

> L'article renvoie à deux commandes d'audit rangées dans le skill `claude-api` du dépôt [anthropics/skills](https://github.com/anthropics/skills/tree/main/skills/claude-api). La licence de ce dossier n'a pas été vérifiée ici : elle devra l'être, au commit exact, avant toute reprise.

---

## Synthèse

### La thèse

Construire un harnais consiste souvent à **ajouter de la structure** : des consignes prescriptives, des étapes, des relectures. Cette structure corrige une limite du modèle ou un échec observé. Quand le modèle devient plus capable, il faut aussi savoir **s'effacer** et retirer ce qui ne sert plus. Une figure résume l'idée : pour chaque modèle, la performance passe par un maximum à un certain niveau de structure, et ce maximum se déplace vers moins de structure d'un modèle au suivant. Le harnais bien réglé pour l'ancien modèle bride le nouveau.

### Neuf anti-motifs, en trois familles

**1. Compenser une faiblesse que le modèle n'a plus**

| Anti-motif | Ce que c'est | Ce que l'article observe |
|---|---|---|
| **Rituels de vérification** | Des consignes du type « revérifie ton travail » | Les modèles récents se vérifient sans qu'on le leur demande. Sur le banc d'essai : coût par ticket +23 %, sans gain |
| **Relectures redondantes** | Un relecteur placé sur chaque étape intermédiaire, ou sur chaque appel d'outil | L'équipe a déplacé son évaluateur des étapes intermédiaires vers un **seul contrôle du travail fini**. Sur le banc d'essai : coût +89 %, exactitude inchangée |
| **Échafaudages de raisonnement** | Demander au modèle de réfléchir à voix haute, ou lui donner un outil pour « penser » | Le raisonnement est maintenant intégré. Sur un modèle récent, demander d'écrire son raisonnement peut même faire refuser la requête |

**2. Dire au modèle comment résoudre le problème**

| Anti-motif | Ce que c'est | Ce que l'article observe |
|---|---|---|
| **Procédé figé** | Un ordre d'étapes imposé, ou des règles décidées d'avance | Claude Code a retiré plus de 80 % de son prompt système, dont beaucoup de règles fixes, sans perte mesurable sur ses évaluations de code. Exemple : la règle « pas de commentaires par défaut » est devenue « suis la densité de commentaires, le nommage et le style du code voisin » |
| **Outils étroits** | Un outil qui ne fait qu'une chose, prévue par son auteur | Un outil étroit aide un modèle faible et plafonne un modèle fort. Des outils généraux à interface simple (shell, SQL) servent mieux |
| **Sous-agents mal réglés** | Des rôles de sous-agents fixés d'avance, et une délégation obligatoire | Un agent seul qui gère son contexte avec des skills fait souvent mieux qu'une équipe de spécialistes prédéfinie. Sur le banc d'essai, **obliger** l'agent à confier la recherche d'informations à un spécialiste, au lieu de le lui proposer : coût +55 %. Le spécialiste cherchait, puis l'agent cherchait à nouveau la même chose |

**3. Cacher ou fausser les signaux de ressources**

| Anti-motif | Ce que c'est | Ce que l'article observe |
|---|---|---|
| **Budgets de tokens trop petits** | Un budget fixe, dimensionné pour un autre modèle | Avec un budget visible et trop court, l'agent s'arrête avant la fin et écrit des notes de passation que personne ne lit. Sur le banc d'essai : 41 % des derniers tickets résolus, contre 100 % avec un budget adapté. Rien n'imposait pourtant la limite |
| **Pas de notion du temps** | Un délai maximal, sans horloge visible | L'agent juge mal le temps écoulé : il lance un travail qu'il ne finira pas, ou s'arrête alors qu'il lui restait de quoi vérifier |
| **Amplificateurs** (*boosters*) | Des mots comme IMPORTANT, MUST, CRITICAL | Ils agissent comme un réglage d'effort secondaire et non calibré. Sur le banc d'essai, « sois très prudent sur chaque ticket » : coût +11 % |

### L'exemple de la preuve formelle

Pour formaliser le dernier théorème de Fermat, une première équipe d'agents perdait le fil du projet. Une plateforme qui organisait le partage et le suivi du travail a permis de finir. Lors d'un essai ultérieur, avec un modèle plus récent, cette plateforme a été remplacée par des outils généraux : git et une base SQL, **sans dire aux agents comment s'en servir**. L'agent chef a créé lui-même des tables pour les annonces, les affectations, les notes, les sous-tâches et le travail terminé. Une équipe de mille agents y a fait environ 36 600 écritures et 311 700 lectures en trente heures. La table des notes était de loin la plus utilisée. Partie de morceaux de la preuve précédente, l'équipe a fini plus vite, avec un tiers des tokens de sortie.

### La conduite à tenir

- **Vérification.** Contrôler le travail fini contre des critères d'achèvement clairs. Renvoyer à l'agent les échecs précis, et limiter le nombre de reprises. Pas de consignes de vérification redondantes ni de relecture intermédiaire.
- **Effort.** Le régler par le paramètre d'effort, pas par des majuscules ni par un raisonnement scénarisé. Si le travail paraît superficiel, monter l'effort avant d'ajouter des consignes.
- **Procédé.** Donner le but, ses raisons et les critères d'achèvement. Ne prescrire des étapes que si leur ordre ou leur exhaustivité compte. Retirer les règles périmées. Pour celles qu'on garde, dire quand elles s'appliquent et pourquoi.
- **Outils.** Des outils généraux à interface simple. Garder un outil étroit quand il **fait respecter une limite**, ou quand un test montre qu'il sert.
- **Plusieurs agents.** Dire à l'agent quand déléguer vaut la peine, sans l'y obliger. Le laisser découper le travail selon le contexte dont chaque partie a besoin. Pas de rôles fixes calqués sur un organigramme.
- **Ressources.** Montrer les vraies limites de temps et de tokens. Dire s'il faut finir vite ou utiliser ce qui est disponible. Garder les approbations obligatoires, et garder des limites dures comme filet de sécurité.

### Deux commandes d'audit, et un outil de signalement

- `/doctor prompt-audit` relit les consignes de Claude Code d'un projet (`CLAUDE.md`, skills). `/claude-api prompt-audit` et `/claude-api harness-audit` font de même pour un harnais sur mesure et pour son code.
- L'équipe a planté huit anti-motifs, un par un, dans son banc d'essai, puis lancé l'audit correspondant : coût par ticket −23 % en moyenne, exactitude de 99,1 % à 99,9 %. L'article prévient : *« We planted these patterns ourselves, so treat this as illustrative. »*
- Il recommande de mesurer sur son propre harnais, avant et après, le score et le coût.
- Pour les exécutions sans surveillance : donner à l'agent **un outil pour signaler un problème** de sa tâche ou de son environnement (fichier manquant, identifiant qui ne marche pas, outil qui échoue sans erreur). Ces signalements révèlent des défauts du harnais qu'on ne verrait pas autrement.

---

## Ce que JDLC peut en retenir

### Le critère que l'article apporte

L'article ne parle que de la structure posée **pour le modèle**. JDLC en pose aussi **pour l'humain** (les portes, la trace des décisions, l'explication de ce qui se passe) et **comme garantie** (ce qu'un agent ne doit jamais pouvoir faire). Les trois ne vieillissent pas de la même façon :

| Raison d'être d'un composant | Exemples dans JDLC | Ce que l'article en dit |
|---|---|---|
| Compenser une limite du modèle | Étapes imposées à un agent, relectures intermédiaires, consignes insistantes | À retirer quand la limite disparaît |
| Faire respecter une limite | Portes humaines, verrou d'un ticket, actions irréversibles, tests d'acceptation que le réalisateur ne peut pas modifier | À garder : approbations obligatoires, limites dures, outils étroits qui posent une limite |
| Servir l'humain | Trace, explications aux portes, glossaire | Hors du champ de l'article |

Dire, pour chaque composant, à laquelle de ces trois raisons il répond, donnerait à JDLC un moyen de savoir quoi rejouer à chaque nouveau modèle.

### Confirmations de choix existants

| # | Idée | Ce que ça donnerait dans JDLC | Convergence |
|---|---|---|---|
| 1 | **La structure se retire quand le modèle progresse** | Appuie « JDLC doit savoir maigrir » et le test avec et sans, rejoué à chaque modèle. L'article y ajoute le coût : une structure inutile n'est pas neutre, elle se paie à chaque exécution. | [Synthèse](../synthese-des-sources.md) 1.7, [ADR-0015](../adr/0015-mesure-minimale.md) |
| 2 | **Un contrôle du travail fini, contre des critères clairs** | C'est le rôle de l'agent vérificateur : un contrôle par ticket, contre les critères d'acceptation et leur méthode de vérification. Pas de relecteur sur chaque étape. | [ADR-0017](../adr/0017-cycle-complet.md), [ADR-0019](../adr/0019-etats-et-gabarit-du-ticket.md), synthèse 1.1 |
| 3 | **Renvoyer des échecs précis, limiter les reprises** | Les trois renvois de suite du vérificateur, après quoi le ticket passe à « bloqué ». | [ADR-0012](../adr/0012-autonomie-gagnee.md), [ADR-0017](../adr/0017-cycle-complet.md) |
| 4 | **Le but, ses raisons, les critères d'achèvement** | Le gabarit de ticket porte déjà l'intention (« pourquoi »), les critères d'acceptation et ce qui ne doit pas changer. Il ne prescrit pas d'étapes. | [ADR-0019](../adr/0019-etats-et-gabarit-du-ticket.md) |
| 5 | **Pas d'amplificateurs** | Déjà décidé : ni majuscules ni menaces, sauf après un test qui montre l'échec. L'article ajoute une marche à suivre : monter l'effort avant d'ajouter une consigne. | Synthèse 2.12, [ADR-0015](../adr/0015-mesure-minimale.md) |
| 6 | **Garder les approbations et les limites dures** | Les portes humaines et les garanties (hooks, permissions) ne sont pas visées par l'allègement. | Synthèse 1.10, principe 6, [ADR-0018](../adr/0018-exigences-de-qualite.md) |
| 7 | **Un sous-agent se justifie par le contexte, pas par un rôle** | Le vérificateur est légitime parce qu'il lui faut un contexte indépendant. Les personas nommées étaient déjà écartées. | Synthèse 2.8, [single agent loop kit](single-agent-loop-kit.md) |
| 8 | **Demander la preuve, pas le raisonnement** | Le principe 8 demande une sortie réelle, et le vérificateur ne reçoit pas le raisonnement du réalisateur. L'article donne une raison de plus : exiger d'un modèle récent qu'il écrive son raisonnement peut faire refuser la requête. Les skills de JDLC ne doivent donc pas le demander. | Principe 8, [ADR-0017](../adr/0017-cycle-complet.md) |
| 9 | **Partir de ce que l'outil fait déjà** | L'article cite `/goal` pour le contrôle d'achèvement. Rejoint la règle « ne coder que l'écart ». | Synthèse 1.7, [ADR-0006](../adr/0006-claude-code-uniquement.md) |

### Idées nouvelles, et points où l'article met JDLC en question

| # | Idée | Ce que ça donnerait dans JDLC | Convergence |
|---|---|---|---|
| 10 | **La délégation obligatoire coûte cher** | Dans l'[ADR-0017](../adr/0017-cycle-complet.md), le réalisateur pose ses questions sur le cadre à l'agent garant du cadre. C'est le cas mesuré par l'article : un spécialiste imposé pour la recherche d'informations, que l'agent refait ensuite lui-même. **Question à tester** : le réalisateur doit-il lire le cadre lui-même, le garant ne gardant que le découpage et le passage à « bloqué » quand le cadre est muet ? L'ADR notait déjà ce dialogue comme « à vérifier au moment de construire ». | **Met en question** un réglage de l'ADR-0017 ; rejoint le [single agent loop kit](single-agent-loop-kit.md) |
| 11 | **Ne prescrire des étapes que si leur ordre compte** | Le réalisateur « planifie, code et teste ». Un seul ordre compte et il est déjà justifié : les tests d'acceptation existent avant le code, et le réalisateur ne peut pas les modifier. Le reste peut rester libre. Le départ supervisé, où le réalisateur s'arrête « à chaque étape », suppose des étapes : il faudra dire lesquelles, et pourquoi. | **Nouveau** comme critère ; complète la synthèse 2.15 |
| 12 | **Chaque règle dit quand elle s'applique et pourquoi** | Un format pour les règles de projet et la mémoire ([ADR-0013](../adr/0013-validation-humaine-regles-memoire.md)) : la règle, sa condition, sa raison. Une règle qui porte sa raison peut être retirée quand la raison disparaît, et laisse l'agent juger les cas que son auteur n'avait pas prévus. | **Nouveau** comme format ; rejoint [ADLC](adlc.md) (chaque composant rattaché à une défaillance) |
| 13 | **Montrer les limites, et les dimensionner** | L'[ADR-0012](../adr/0012-autonomie-gagnee.md) demande de borner une exécution autonome. L'article précise comment : la limite est **visible** de l'agent, **mesurée** sur le modèle utilisé, et doublée d'une limite dure qui sert de filet. Un budget visible et trop court est pire que pas de budget : l'agent abandonne. Ce réglage relève de l'**instance**, puisqu'il dépend du modèle. | **Nouveau** ; rejoint le coût en tokens de l'[ADR-0021](../adr/0021-accompagner-l-humain.md) |
| 14 | **Une note de passation doit avoir un lecteur** | Sur le banc d'essai, l'agent à court de budget écrivait des notes que rien ne reprenait. Dans JDLC, l'état vit sur le ticket : il faut vérifier qu'un agent qui s'arrête y écrit, et qu'un ticket laissé ainsi est bien repris. | **Nouveau** comme contrôle ; rejoint la synthèse 1.5 |
| 15 | **Un canal pour signaler un défaut du harnais** | Le ticket « bloqué » couvre une question que le cadre ne tranche pas. Il ne couvre pas « mon environnement est cassé » : fichier absent, accès refusé, outil muet. Ces signalements pourraient alimenter la rétrospective du lot et les issues pour JDLC. | **Nouveau** ; prolonge le bilan de ticket de l'[ADR-0019](../adr/0019-etats-et-gabarit-du-ticket.md) |
| 16 | **Un audit des consignes avant chaque version** | Lancer `/doctor prompt-audit` sur les skills de JDLC, et sur son propre `CLAUDE.md`, avant une version et à chaque nouveau modèle. C'est un complément bon marché du test avec et sans. Les commandes n'ont pas été essayées ici : à vérifier dans la documentation au moment de construire. | **Nouveau** ; complète l'[ADR-0015](../adr/0015-mesure-minimale.md) |
| 17 | **Outil général ou connecteur dédié ?** | JDLC prévoit un skill par outil de tickets. L'article invite à se demander ce que ce skill ajoute à la ligne de commande que l'agent sait déjà utiliser. Il garde sa place là où il **pose une limite** : le verrou du preneur, les transitions d'état permises. | **Nouveau** comme question ; touche l'[ADR-0005](../adr/0005-mecanisme-installation.md) et l'[ADR-0008](../adr/0008-ticket-unite-de-travail.md) |
| 18 | **Ce que des agents libres ont inventé pour se coordonner** | Affectations, sous-tâches, travail terminé : des agents laissés libres ont recréé ce que le ticket de JDLC porte déjà. Ils ont ajouté des **annonces** et surtout des **notes partagées**, de loin les plus lues. JDLC n'a pas de notes entre instances : la mémoire de projet passe par une validation humaine. Question ouverte : faut-il un espace de notes de travail entre agents, distinct de la mémoire de projet ? | **Nouveau** ; touche l'[ADR-0010](../adr/0010-deux-memoires.md) et l'[ADR-0013](../adr/0013-validation-humaine-regles-memoire.md) |
| 19 | **La bonne dose de structure dépend du modèle** | Une instance qui fait tourner un modèle moins capable peut avoir besoin de plus de structure qu'une autre. Question ouverte : JDLC doit-il prévoir des composants activables selon le modèle, comme réglage d'instance ? | **Nouveau** ; touche l'[ADR-0007](../adr/0007-concu-pour-l-equipe.md) et l'[ADR-0014](../adr/0014-profils-de-travail.md) |

Aucune de ces idées n'est décidée. Les idées 10, 18 et 19 demanderaient un ADR si l'auteur les retient.

## Ce qu'on écarte ou relativise

- **L'auteur est l'éditeur du modèle.** « Faites confiance au modèle, retirez la structure » est aussi un message commercial. L'article reste prudent sur ses propres chiffres, mais ses sources sont presque toutes internes.
- **Le banc d'essai est un jouet.** Un guichet de support, 44 tickets, des anti-motifs plantés par l'équipe elle-même, aucun écart-type. L'exactitude y est déjà à 99 % : la tâche est à la portée du modèle. Un précédent article d'Anthropic le disait : un évaluateur ne paie qu'aux limites de ce que le modèle sait faire ([note](anthropic.md), A3). « La relecture ne sert à rien » ne se transpose donc pas tel quel à un ticket difficile sur le tronc.
- **Ce n'est pas du développement en équipe.** L'article mesure un coût et une exactitude. Il ne dit rien de ce qu'un humain comprend, ni de la confiance d'une équipe dans ce qui est fusionné. Les portes humaines de JDLC ne répondent pas à une faiblesse du modèle : elles ne sont pas concernées.
- **Les modèles visés sont les plus capables du moment.** Les conclusions valent pour eux.
- **La preuve formelle avec mille agents** est un cas de recherche, avec un oracle parfait : une preuve se vérifie mécaniquement. Un produit logiciel n'a pas cet oracle, et JDLC le remplace par des critères d'acceptation validés par un humain.
- **La licence.** Aucune licence : idées uniquement. Les tableaux de cette note reformulent l'article ; la seule phrase citée l'est entre guillemets.

## Limites de cette analyse

- **Lu** : l'article entier, dans sa version markdown, lue directement. Un sous-agent avait d'abord lu la page et rendu un compte rendu : il a été comparé au texte et il était fidèle.
- **Non vu** : les quatre vidéos et les six graphiques. Leurs chiffres viennent des légendes et des textes de remplacement.
- **Non lu** : les articles cités par l'article, sa documentation liée et le skill `claude-api`. Les deux commandes d'audit n'ont pas été essayées.
- **Non vérifié** : les chiffres de l'article ne peuvent pas être recoupés, le banc d'essai n'étant pas publié.

## Sources secondaires

Citées par l'article, non étudiées :

- [The new rules of context engineering for Claude 5 generation models](https://claude.dev/blog/the-new-rules-of-context-engineering-for-claude-5-generation-models/) : le retrait de 80 % du prompt système de Claude Code.
- [How the Claude Code team thinks about verification](https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/) : les contrôles sur le travail fini.
- [Safely scaling multi-agent teams with Claude Fable 5.2](https://claude.dev/blog/safely-scaling-multi-agent-teams-with-fable-5-2/) : la coordination de mille agents par une base SQL.
- *Building agents: When to fold subagents into your main agent loop* et *Effective Harnesses for Long-Running Agents* : déjà inscrits dans les sources à étudier de [CREDITS.md](../../CREDITS.md).
