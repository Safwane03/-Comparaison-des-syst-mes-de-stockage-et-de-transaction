# Analyse de la blockchain publique : Bitcoin comme exemple

## 1. Introduction

Une blockchain publique est un registre distribué, immuable et accessible à tout participant sans autorisation préalable, permettant d'enregistrer et de vérifier des transactions pair-à-pair sans tiers de confiance centralisé. Bitcoin, introduit en 2008, constitue l'exemple de référence de ce modèle, basé sur le consensus par preuve de travail (Proof of Work ou PoW) et sur un chaînage cryptographique des blocs.

## 2. Principes fondamentaux et fonctionnement

Les transactions validées sont regroupées dans des blocs reliés entre eux par le hash du bloc précédent, ce qui garantit l'ordre chronologique et l'intégrité de l'historique. Chaque bloc inclut également une racine d'arbre de Merkle qui résume les transactions, un horodatage, la difficulté et un nonce.

Avec le Proof of Work, les mineurs cherchent un nonce permettant d'obtenir un hash inférieur à une cible définie par le protocole. Ce travail protège l'historique contre les modifications non autorisées et incite les participants à respecter les règles du réseau.

## 3. Analyse des performances et scalabilité

### 3.1 Débit transactionnel (TPS)
Le débit sur la couche principale de Bitcoin est limité par la taille ou le poids des blocs et par le rythme moyen de création des blocs. En pratique, le débit moyen se situe autour de 3 à 7 transactions par seconde selon le type et la taille des transactions (SegWit, multi-signatures, regroupement de paiements).

### 3.2 Latence et temps de confirmation
La diffusion d'une transaction vers les nœuds et le mempool prend quelques secondes. Ensuite, l'intervalle moyen entre deux blocs est d'environ 10 minutes, avec des variations selon la puissance de calcul et l'ajustement de difficulté. Pour limiter le risque de réorganisation temporaire de la chaîne ou de double dépense, on attend souvent plusieurs confirmations (par exemple 6 confirmations, soit environ 60 minutes en moyenne pour des montants importants).

### 3.3 Scalabilité
La blockchain publique doit équilibrer décentralisation, sécurité et scalabilité. Augmenter fortement la taille des blocs ou réduire trop le temps entre les blocs risquerait d'alourdir le stockage et la bande passante des nœuds complets et de nuire à la décentralisation. Pour améliorer la scalabilité, on utilise des optimisations sur la chaîne principale (comme SegWit, Taproot et le regroupement de transactions) ainsi que des solutions de seconde couche comme le Lightning Network pour des paiements plus rapides et plus légers.

## 4. Analyse des coûts

### 4.1 Frais de transaction
Sur Bitcoin, les frais de transaction correspondent à la différence entre les entrées et les sorties de la transaction, souvent exprimés en satoshis par vByte. Les mineurs priorisent les transactions selon le niveau de frais proposé par rapport à l'espace occupé dans le bloc. Quand le réseau est congestionné, les frais montent ; quand l'activité est plus calme, ils peuvent être plus bas si l'on accepte d'attendre davantage.

### 4.2 Consommation énergétique liée au Proof of Work
Le Proof of Work demande une consommation électrique continue pour sécuriser le réseau via des machines spécialisées. Cette consommation suscite des débats environnementaux lorsqu'elle repose sur des énergies fossiles, mais la recherche d'électricité moins coûteuse pousse aussi certains acteurs vers des énergies renouvelables ou des sources d'énergie peu valorisées.

## 5. Sécurité et confidentialité

### 5.1 Risque d'attaque à 51 %
Une attaque à 51 % survient lorsqu'un acteur ou un groupe contrôle plus de la moitié de la puissance de calcul du réseau. Cela peut lui permettre de réorganiser des blocs récents pour tenter une double dépense ou de retarder certaines transactions. En revanche, cela ne permet pas de créer arbitrairement des bitcoins hors des règles du protocole ni de dépenser les fonds d'autres utilisateurs sans leurs clés privées. Sur un réseau très réparti, maintenir plus de 50 % de la puissance reste coûteux et risqué pour l'attaquant.

### 5.2 Confidentialité : anonymat et pseudonymat
Bitcoin fonctionne sous un régime de pseudonymat et non d'anonymat complet. Les adresses servent de pseudonymes, mais l'historique des transactions est public. Si une adresse est associée à une identité réelle (par exemple via une plateforme soumise au KYC ou une fuite d'information), il devient possible de relier et d'analyser des flux sur la chaîne.

## 6. Exemple illustratif d'une transaction Bitcoin

Supposons qu'Alice souhaite envoyer 0,25 BTC à Bob à partir d'une sortie non dépensée (UTXO) de 0,40 BTC qu'elle contrôle. Alice crée une transaction avec deux sorties : 0,25 BTC pour l'adresse de Bob et 0,1498 BTC vers sa propre adresse de monnaie (change). La différence entre l'entrée (0,40 BTC) et la somme des sorties (0,3998 BTC) représente 0,0002 BTC de frais de transaction pour le mineur. Alice signe la transaction avec sa clé privée, la diffuse au réseau, puis les nœuds et les mineurs vérifient la validité des fonds et de la signature avant l'inclusion dans un bloc.

## 7. Références bibliographiques

- Nakamoto, S. (2008). Bitcoin: A Peer-to-Peer Electronic Cash System. https://bitcoin.org/bitcoin.pdf
- Antonopoulos, A. M. (2017). Mastering Bitcoin: Programming the Open Blockchain (2e éd.). O'Reilly Media.
- Narayanan, A., et al. (2016). Bitcoin and Cryptocurrency Technologies. Princeton University Press.
- Poon, J., & Dryja, T. (2016). The Bitcoin Lightning Network. https://lightning.network/lightning-network-paper.pdf
- Bitcoin Core Documentation. https://developer.bitcoin.org/

## 8. Informations sur la contribution

- Auteur : abenomar1791-lang (Abir Benomar)
- Outils utilisés : Navigateur web, interface GitHub et syntaxe Markdown.
- Utilisation de l'intelligence artificielle : Aide à la structuration, à la rédaction en français et à la mise en forme, avec relecture et validation par l'auteur.
