# Rapport de TP – CI/CD M1

Nom(s) : Antoine / Groupe 3 : Nicolas P. - Nicolas C. - Antoine

Dépôt : https://github.com/atu0601/vincitasks

## Jour 1 – Contrôle des changements et premier pipeline
- Règles de protection choisies et justification :
  - Application de la politique à la branche par défaut (main) en statut Active : garantit que ces protections sont immédiatement effectives sur l'ensemble de la branche de production.
  - Interdiction de suppression de `main` : couvre le risque de suppression accidentelle ou malveillante de la branche de référence.
  - Interdiction du force push (`non_fast_forward`) : couvre le risque de réécriture de l'historique partagé écrasant les commits des autres contributeurs.
  - Pull request obligatoire : couvre le risque de modification directe et non tracée de `main`.
  - Une approbation minimale : couvre le risque d'intégration d'une modification sans contrôle humain indépendant.
  - Revue des code owners obligatoire (`.github/CODEOWNERS`) : couvre le risque qu'un fichier soit modifié sans l'accord de son responsable désigné.
  - Invalidation des approbations à chaque nouveau push : couvre le risque qu'une validation donnée sur une ancienne version soit appliquée à un code différent.
  - Résolution obligatoire des commentaires de revue : couvre le risque qu'une remarque non traitée soit ignorée lors du merge.
  - Approbation supplémentaire pour les changements non attribués : couvre le risque qu'une modification dont l'auteur n'est pas identifié passe inaperçue.
  - Aucun contournement autorisé (`bypass_actors` vide) : couvre le risque qu'un compte privilégié outrepasse les contrôles de la branche.
- Preuve du refus de push direct (capture) :
  - capture d'écran du push direct refusé : preuves/step4_push_refused.png
- Durée du pipeline avant / après cache :
  - Durée avant cache : 40s 
  - Durée après cache : 35s
- Difficultés rencontrées : problème pour lancer l'application en local et trouver les 
- TP 1B étape 8: durée total du job = 12s et durée de l'étape `pip install` = 3s
- `Combien de temps s'est écoulé entre votre push et le moment où vous avez su que le test échouait ? Pourquoi cette durée est-elle 
  importante pour l'équipe ?` CI #4 (a006b09) : push à 15:35:07, échec de pytest à 15:35:29 et run passé en failure à 15:35:31, soit 22 s jusqu'à l'échec du test / 24 s jusqu'au statut visible. Ce délai est important car il mesure la boucle de retour : à moins d'une minute je corrige avec le contexte encore frais, la PR reste bloquée peu de temps et l'équipe limite conflits, attente et contournement des checks.
## Jour 2 – Build, versionnement et déploiement continu
La différence entre un tag et un digest : 
- Un tag est une référence textuelle et mutable (comme 1.0.0) servant à identifier facilement une version, mais qui peut être réassignée 
à une image différente à tout moment. 
- Un digest est une empreinte cryptographique (sha256) unique et strictement immuable calculée à partir du contenu exact de l'image, 
garantissant qu'elle ne changera jamais.

Justifiez dans le rapport pourquoi c'est un incrément mineur
- Selon la spécification du versionnement sémantique (SemVer : MAJEUR.MINEUR.CORRECTIF), l'ajout du champ « priorité » constitue une 
nouvelle fonctionnalité apportée à l'application sans casser la compatibilité ascendante (aucun breaking change pour les clients existants). Il s'agit donc typiquement d'un incrément mineur, justifiant le passage de la version 1.0.0 à 1.1.0.

TP 2C étape 10 : votre temps de restauration mesuré, et deux idées pour le réduire.
- Temps de restauration mesuré : 1 min 30 s
- Deux idées pour le réduire :
  1. Optimiser le processus de déploiement en utilisant des images Docker plus légères et en réduisant le nombre d'étapes dans le script de déploiement.
  2. Mettre en place un mécanisme de déploiement incrémental ou de rollback partiel, permettant de ne restaurer que les composants nécessaires plutôt que l'ensemble de l'application, réduisant ainsi le temps total de restauration.
## Jour 3 – Sécurité dans le pipeline (secrets, SAST, SCA)

## Jour 4 – DAST, non-régression, performance du pipeline
