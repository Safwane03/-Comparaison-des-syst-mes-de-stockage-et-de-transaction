# Analyse des bases de données classiques

## 1. Principe de fonctionnement
Une base de données classique (relationnelle comme PostgreSQL/MySQL ou NoSQL comme MongoDB) repose généralement sur une architecture **centralisée** ou répliquée sous le contrôle d'une seule organisation ou d'un administrateur.
- **Contrôle d'accès :** géré en interne via des rôles, permissions et authentifications.
- **Cycle de vie des données :** les enregistrements reflètent l'état courant et peuvent être modifiés (`UPDATE`) ou supprimés (`DELETE`) selon les besoins métier.
- **Intégrité transactionnelle :** les bases relationnelles s'appuient sur les propriétés **ACID** (Atomicité, Cohérence, Isolation, Durabilité) pour garantir la cohérence des données.

## 2. Avantages principaux
- **Performance élevée :** faible latence et forte capacité de traitement (transactions par seconde).
- **Coût et simplicité opérationnelle :** infrastructure éprouvée, requêtes SQL puissantes et absence de coût de consensus distribué.
- **Flexibilité et réversibilité :** possibilité de corriger une erreur de saisie ou de purger des données obsolètes (conformité réglementaire).

## 3. Limites face aux systèmes distribués (Blockchain / DLT)
- **Confiance centralisée :** les partenaires externes doivent faire confiance à l'administrateur pour ne pas modifier ou censurer les données.
- **Auditabilité externe limitée :** l'historique n'est pas sécurisé par un consensus cryptographique partagé entre plusieurs acteurs indépendants.
- **Partage multi-acteurs complexe :** la synchronisation entre organisations différentes nécessite des API et des réconciliations régulières.

## 4. Application au cas concret (paiements et règlements)
- **Atout :** traitement rapide des opérations quotidiennes et calcul instantané des soldes.
- **Limite :** difficulté à prouver de manière neutre et infalsifiable l'historique des transactions entre plusieurs partenaires sans tiers de confiance central.
## 5. Sécurité, coûts et performances
- **Sécurité :** protection assurée par le contrôle d'accès (RBAC), l'authentification forte, le chiffrement des données au repos (TDE) et en transit (TLS/SSL), ainsi que la journalisation d'audit (logs) et la sauvegarde/restauration. En contrepartie, une compromission de l'administrateur ou du serveur central représente un point critique à sécuriser strictement.
- **Coûts :** coûts de licence (selon le SGBD) ou d'hébergement cloud, maintenance et administration système, mais sans coût énergétique ou matériel lié à un consensus distribué multi-nœuds.
- **Performances :** très bonne réactivité et faible latence en environnement centralisé ou répliqué, avec optimisation via l'indexation, le partitionnement et le cache, mais soumise aux limites de montée en charge verticale ou à la complexité de la distribution horizontale.

## 6. Sources et références
- Documentation officielle PostgreSQL : *Transactions and Concurrency / ACID*
- Documentation officielle MySQL : *InnoDB Transaction Model and ACID Compliance*
- Kleppmann, M. (2017). *Designing Data-Intensive Applications*. O'Reilly Media.
