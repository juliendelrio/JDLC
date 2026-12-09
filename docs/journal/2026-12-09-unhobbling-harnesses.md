# 2026-12-09 — Un article qui demande de retirer de la structure

## Ce qu'on a fait

- Vérifié que l'article « Unhobbling agent harnesses » (blog claude.dev, 2026-12-08) n'était pas déjà dans les sources.
- Lu l'article en entier et écrit sa [note d'analyse](../inspirations/anthropic-unhobbling-harnesses.md).
- Inscrit la source dans [CREDITS.md](../../CREDITS.md) et dans l'[index des notes](../inspirations/README.md), avec trois articles qu'elle cite dans les sources à étudier.

## Ce qu'on a appris

- **C'est la première source qui plaide pour moins de structure, chiffres à l'appui.** Les autres sources ajoutent des phases, des rôles, des relectures. Celle-ci mesure ce que coûte une structure devenue inutile : de +11 % à +89 % par tâche sur son banc d'essai, sans gain.
- **JDLC est déjà aligné sur l'essentiel.** Un contrôle du travail fini contre des critères clairs, trois reprises au plus, pas de majuscules, le but et ses raisons plutôt que des étapes : ces choix étaient pris.
- **Un réglage de l'ADR-0017 est mis en question.** Le réalisateur doit passer par l'agent garant du cadre pour ses questions. L'article mesure ce cas précis, une délégation imposée à un spécialiste, et le trouve coûteux et redondant.
- **Il manque à JDLC un critère de tri.** Une structure peut compenser une limite du modèle, faire respecter une limite, ou servir l'humain. Seule la première vieillit avec les modèles. L'article ne vise qu'elle.
- **Des agents laissés libres recréent le ticket.** Mille agents munis d'une base vide ont créé des affectations, des sous-tâches et un état « terminé ». Ils ont aussi créé des notes partagées, que JDLC n'a pas.

## Limites de cette session

- L'article a été lu directement, dans sa version markdown. Le compte rendu d'un sous-agent, fait d'abord, a été comparé au texte : il était fidèle.
- Les vidéos et les graphiques n'ont pas été vus. Les articles cités n'ont pas été lus. Les deux commandes d'audit n'ont pas été essayées.
- Les chiffres viennent d'un banc d'essai interne, non publié, que l'article qualifie lui-même d'illustratif.
- L'auteur est l'éditeur du modèle : un accord avec les autres publications d'Anthropic ne vaut pas convergence.
- La [synthèse croisée](../synthese-des-sources.md) n'a pas été mise à jour.

## Ce qui reste ouvert

- Le réalisateur lit-il le cadre lui-même, ou passe-t-il par le garant du cadre ?
- Faut-il des notes de travail entre agents, distinctes de la mémoire de projet ?
- La dose de structure doit-elle dépendre du modèle d'une instance ?
- Classer chaque composant de JDLC selon sa raison d'être, avant la première implémentation ?
