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

| Fichier et ligne | Règle gitleaks | Vrai secret ou faux positif ? | Justification |
| :--- | :---: | ---: | ---: |
| app/config.py:10 | generic-api-key | Vrai secret | Le scan gitleaks a détecté la clé `STORAGE_SECRET_ACCESS_KEY` codée en dur dans `app/config.py:10`, qui doit être révoquée puis stockée dans un secret CI. |

Les deux outils trouvent-ils les mêmes
choses ? Pourquoi ?
- Non, ils ne trouvent pas exactement les mêmes choses. 
Gitleaks n'a trouvé qu’1 seul élément (ligne 10 : STORAGE_SECRET_ACCESS_KEY). 
Bandit a trouvé 2 éléments (ligne 8 : SECRET_KEY et ligne 10 : STORAGE_SECRET_ACCESS_KEY).

Pourquoi cette différence ?
- Gitleaks (Secret Scanner) évalue le format et surtout l'entropie (le degré d'aléatoire de la chaîne). Il a ignoré la ligne 8 car 
"vinci-super-secret-key-2026" est composée de mots lisibles du dictionnaire (trop faible entropie, assimilée à du faux positif), alors qu'il a détecté la ligne 10 car la chaîne est pseudo-aléatoire (haute entropie).
- Bandit (SAST Python) analyse la structure du code (AST) sans mesurer l'entropie. Sa règle B105 se déclenche simplement dès qu'une 
  variable dont le nom contient un mot-clé comme SECRET ou KEY se voit assigner une valeur textuelle en dur, ce qui est le cas pour les deux lignes (8 et 10).

---

TP 3A étape 2 :
### 1. Ordre de traitement : quoi faire en premier ?

L'erreur la plus fréquente consiste à modifier le code ou faire un `git push` en premier. Cela laisse le secret actif pendant de longues minutes. L'équipe doit suivre cet ordre strict :

1. **Révocation immédiate (Triage d'urgence)** :
  * Désactiver ou révoquer immédiatement la clé compromise (`STORAGE_SECRET_ACCESS_KEY` / `STORAGE_ACCESS_KEY_ID`) directement dans la console d'administration du fournisseur (AWS IAM, MinIO, Scaleway, etc.).
  * Si la révocation immédiate bloque le service, lui appliquer temporairement une politique de droits restreints à zéro (*Deny All*).
2. **Génération et rotation** :
  * Générer de nouvelles paires de clés d'accès sur le service de stockage.
  * Générer une nouvelle `SECRET_KEY` applicative aléatoire et robuste (ex: via `python -c "import secrets; print(secrets.token_urlsafe(32))"`).
3. **Injection sécurisée en production** :
  * Déployer les nouveaux secrets dans les variables d'environnement de l'infrastructure de production (via un gestionnaire de secrets comme AWS Secrets Manager, HashiCorp Vault, ou les secrets chiffrés CI/CD / Docker).
  * Redémarrer les services dépendants pour restaurer la connectivité.
4. **Correction du code source applicatif** :
  * Remplacer les valeurs en dur dans `app/config.py` par des appels système `os.getenv(...)`.
  * Pousser le correctif sur une branche et fusionner.

---

### 2. Qui prévenir ?

La notification doit se faire de manière échelonnée selon la gravité et la portée du dépôt :

* **En interne (immédiatement) :**
  * **Le RSSI / Équipe Sécurité (CISO / SecOps)** : pour coordonner la réponse à incident et piloter l'investigation.
  * **Le Lead Developer / Chef de projet** : pour valider la procédure de rotation sans impacter le service métier.
  * **L'équipe DevOps / SysAdmin** : pour surveiller les logs système et assister au redéploiement des secrets.
* **En externe / Conformité (selon constat) :**
  * **Le DPO (Délégué à la Protection des Données)** : si le bucket de stockage compromis contient des données à caractère personnel (RGPD). Si une exfiltration est confirmée, une notification à la **CNIL / APD sous 72h** est obligatoire.
  * **Le support du fournisseur Cloud (AWS / Cloudflare...)** : si des ressources frauduleuses (ex. serveurs de minage de cryptomonnaie) ont été instanciées via la clé.

---

### 3. Comment vérifier qu'aucun usage frauduleux n'a eu lieu ?

Il faut auditer l'activité survenue entre la date/heure exacte du commit fautif (`2026-11-30T14:16:02Z` pour le commit `1c90248...`) et l'heure précise de révocation :

1. **Pour les identifiants de stockage (`STORAGE_ACCESS_KEY_ID`) :**
  * **Analyse des logs d'audit Cloud (ex. AWS CloudTrail, logs MinIO)** : filtrer les événements par le champ `accessKeyId` correspondant.
  * **Recherche d'anomalies :**
    * Adresses IP sources inconnues ou localisations géographiques suspectes.
    * Appels API inhabituels : énumération (`ListBuckets`, `GetAccountSummary`), exfiltration massive (`GetObject`), tentative de création de permissions (`CreateUser`, `AttachUserPolicy`).
  * **Vérification de la facturation et métriques réseau** : contrôler les métriques de trafic sortant (*egress bandwidth*) ou un pic inhabituel de coûts.
2. **Pour la `SECRET_KEY` de l'application :**
  * Examiner les logs applicatifs (Nginx/Gunicorn/FastAPI).
  * Rechercher des sessions forgées : connexions sur des comptes avec des droits administrateurs sans trace d'authentification réussie préalable par formulaire, ou requêtes envoyant des tokens JWT anormaux.

---

### 4. Faut-il réécrire l'historique Git ?

Une fois les secrets révoqués, se pose la question de nettoyer le commit avec un outil comme `git-filter-repo` ou `BFG Repo-Cleaner` suivi d'un `git push --force`.

#### • Les Avantages :
* Supprime les chaînes sensibles de l'arborescence des commits pour les futurs clones ou nouveaux arrivants dans l'équipe.
* Fait taire les alertes automatiques des scanners de sécurité (Gitleaks, GitHub Secret Scanning).
* Obligatoire si le dépôt a vocation à être rendu public ou partagé avec un tiers.

#### • Les Risques :
* **Perturbation majeure de l'équipe** : le `push --force` casse les historiques de branches de tous les développeurs. Tout `git pull` futur demandera une réconciliation manuelle, avec risque d'écraser des fonctionnalités en cours de développement.
* **Risque de corruption** : une mauvaise commande de réécriture peut supprimer des tags de version ou altérer des commits légitimes.

#### • Ce que cela NE résout PAS (point critique) :
* **Cela n'annule pas la compromission** : dès qu'un commit contenant un secret est envoyé sur un serveur distant (GitHub, GitLab), des robots automatisés scannent l'API publique en continu en quelques secondes. Réécrire l'historique a posteriori ne reprend pas le secret des mains de l'attaquant qui l'a déjà cloné ou mis en mémoire cache.
* Les plateformes Git conservent des caches et des *dangling commits* accessibles par leur hash (SHA-1) même après un `push --force`, tant que le garbage collection du serveur distant n'a pas tourné.

**Conclusion de l'équipe :**
Réécrire l'historique Git est une action d'**hygiène de code secondaire**. Elle n'apporte **aucune sécurité réelle** face à l'attaquant. La seule protection tangible et pérenne est la **rotation et la révocation immédiate du secret à sa source**.
## Jour 4 – DAST, non-régression, performance du pipeline
