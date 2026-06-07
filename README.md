# RetailPulse Analytics Platform - NordRetail

## 📋 1. Description du Projet
RetailPulse est une plateforme d'analyse décisionnelle de niveau *Enterprise* conçue pour la chaîne de grands magasins **NordRetail** (22,84 M€ de Chiffre d'Affaires global). 

L'objectif de ce projet est de s'écarter des rapports d'analyse artisanaux pour implémenter une solution BI industrielle. Le projet adresse l'intégralité du cycle de valorisation des données au sein de Power BI : modélisation sémantique en étoile, développement d'indicateurs DAX avancés, assurance qualité, gouvernance des accès via la sécurité dynamique au niveau des lignes (RLS), et gestion du cycle de vie logiciel (DevOps / CI/CD) via le format Power BI Project (`.pbip`).

---

## 🎯 2. Objectifs Métier & Cas d'Usage
La plateforme est articulée autour de quatre axes analytiques majeurs :
1. **Piloter la Performance Commerciale (Vue Executive) :** Suivi macroscopique du Chiffre d'Affaires, du volume des ventes et du taux de marge, avec une décomposition temporelle fine pour identifier les tendances de croissance.
2. **Optimiser la Gestion des Stocks (Vue Logistique) :** Analyse croisée entre les volumes physiques immobilisés (`Current Stock Level`) et la vitesse de rotation des stocks (`Average Days of Stock`) afin de minimiser les coûts d'entreposage et d'éviter les ruptures de stock.
3. **Segmentation du Catalogue (Vue Produits) :** Identification des catégories motrices (Périphériques, Écrans, Informatique, Stockage) pour adapter les stratégies d'approvisionnement et de marketing.
4. **Performance du Réseau (Vue Magasins) :** Analyse comparative de l'efficacité de chaque point de vente et de chaque région.

---

## 🏗️ 3. Architecture du Modèle Sémantique
Le modèle sémantique a été entièrement modélisé selon une architecture en **Modèle en Étoile** (*Star Schema*) afin de garantir des performances d'analyse optimales sous le moteur en mémoire **VertiPaq**.



### 3.1 Choix d'Architecture : Mode Import vs DirectQuery
Le choix s'est porté exclusivement sur le **Mode Import**. Ce choix technique est motivé par :
* Une vitesse d'exécution maximale grâce à la compression colonnaire du moteur VertiPaq.
* L'utilisation sans restriction des fonctions de Time Intelligence en DAX.
* Une déconnexion totale de la charge de requêtage sur la base de données source lors de la consultation des rapports.

### 3.2 Structure des Tables du Modèle
* **Tables de Faits (Fact Tables) :**
  * `FactSales` : Enregistre l'historique des transactions de ventes (Quantités, Montants, Coûts).
  * `FactInventory` : Enregistre l'état quotidien et mensuel des stocks physiques et des indicateurs de rotation.
* **Tables de Dimensions (Dimension Tables) :**
  * `DimProduct` : Attributs du catalogue (SKU, Nom, Catégorie, Sous-catégorie).
  * `DimStore` : Réseau physique (Nom du magasin, Ville, Région).
  * `DimDate` : Table de temps d'entreprise permettant d'aligner les axes temporels des ventes et des stocks.
  * `DimUser` : Table technique de sécurité listant les utilisateurs et leurs périmètres géographiques d'habilitation.

### 3.3 Configuration des Relations
Les relations ont été configurées de manière stricte :
* Cardinalités de type **1 à Plusieurs ($1\rightarrow*$)** depuis les dimensions vers les tables de faits.
* Direction de filtrage croisé configurée en **Unique** pour éviter les ambiguïtés de parcours et les baisses de performances induites par les filtres bidirectionnels.

---

## 📊 4. Visuels Principaux du Rapport
Le rapport est structuré en 4 pages thématiques respectant une charte graphique épurée et professionnelle :

### 4.1 Page Executive & Performance Commerciale
Destinée à la direction générale, elle met en avant les KPI cardinaux (CA, Marge) et l'évolution mensuelle des ventes.
![Dashboard Executive](./images/executive_dash.png)

### 4.2 Page Analyse des Stocks et Rotation
Mise en évidence de la corrélation entre les volumes de stockage et la rotation moyenne en jours à l'aide d'un graphique combiné double axe Y (Axe des colonnes : niveaux de stock ; Axe des lignes : jours de rotation).
![Dashboard Magasin par région](./images/Magasin_dash.png)

### 4.3 Page Analyse Produit & Catégories
Analyse de la contribution de chaque segment du catalogue au résultat global.
![Dashboard Executive](./images/produit_dash.png)

---

## 🧪 5. Couche de Calcul DAX (Data Analysis Expressions)
Les indicateurs clés ont été isolés dans un dossier de mesures dédié. Voici les formules maîtresses implémentées :

### 5.1 Chiffre d'Affaires Global
```dax
Total Sales = SUM(FactSales[SalesAmount])
```
### 5.2 Niveau de Stock Actuel
```dax
Total Sales = SUM(FactSales[SalesAmount])
```

### 5.3 Rotation Moyenne des Stocks (en jours)
```dax
Average Days of Stock = AVERAGE(FactInventory[DaysOfStock])
```

### 5.4 Taux de Marge (%)
```dax
Margin Rate = 
DIVIDE(
    SUM(FactSales[SalesAmount]) - SUM(FactSales[TotalProductCost]),
    SUM(FactSales[SalesAmount]),
    0
)
```

## 🔐 6. Stratégie de Sécurité : Row-Level Security (RLS) Dynamique
Pour répondre aux exigences de gouvernance des données de NordRetail, un mécanisme de RLS Dynamique a été mis en œuvre.

### 6.1 Principe Technique
Plutôt que de multiplier les rôles statiques par région (ce qui pose des problèmes majeurs de maintenance), un rôle unique nommé Manager Regional a été créé. La formule s'appuie sur la fonction native USERPRINCIPALNAME() pour capturer l'adresse email de l'utilisateur connecté au service Power BI et interroger la table de correspondance DimUser.

### 6.2 Expression DAX de Filtrage sur la table DimStore
```dax
DimStore[Region] = 
LOOKUPVALUE(
    DimUser[Region],
    DimUser[Email],
    USERPRINCIPALNAME()
)
```

### 6.3 Validation du Fonctionnement
Lors des phases de tests à l'aide de l'outil "Afficher comme" (View as), la simulation de connexion pour l'utilisateur manager.idf@nordretail.fr démontre que le rapport s'adapte instantanément :

Le segment de filtre se restreint obligatoirement à la valeur Île-de-France.

Les visuels consolident uniquement les données de cette zone, réduisant dynamiquement le chiffre d'affaires affiché à 3,86 M€ au lieu des 22,84 M€ initiaux.

## Stratégie DevOps & Cycle de Vie du Rapport (CI/CD)
L'implémentation de ce projet applique les standards de l'ingénierie logicielle au monde de la Business Intelligence.

### 7.1 Le Format Projet (.pbip)
Le rapport a été migré du format binaire classique .pbix vers le format Power BI Project (.pbip). Ce format sépare les métadonnées de la couche visuelle et du modèle sémantique sous forme de fichiers texte brut (JSON / TMSL). Il permet :

La lecture et la révision de code (Code Review) lors des fusions.

Le suivi précis des modifications ligne par ligne.

### 7.2 Stratégie de Branches Git
Un dépôt Git local a été initialisé à la racine du projet avec un fichier .gitignore natif Power BI. La gestion du code s'appuie sur deux branches clés :

develop : Branche d'isolation des développements, des corrections graphiques et de l'écriture des mesures.

main : Branche de production, hébergeant uniquement les versions stables et validées.

### 7.3 Pipeline de Déploiement Cible (Service Power BI)
L'architecture cible s'appuie sur les Deployment Pipelines de Power BI pour faire transiter les livrables de manière étanche :
$$\text{NordRetail - DEV (Branche develop)} \longrightarrow \text{NordRetail - TEST (Recette métier)} \longrightarrow \text{NordRetail - PROD (Branche main)}$$
Des règles de déploiement (Deployment Rules) sont configurées pour remplacer dynamiquement les paramètres de connexion afin que l'environnement de DEV pointe sur des données de test légères, tandis que les environnements de TEST et PROD pointent vers l'entrepôt de production.

## 🔮 8. Limites du Projet & Améliorations Futures
Bien que robuste et prêt pour la production, la plateforme RetailPulse présente des axes d'évolution technique identifiés pour sa future feuille de route :
Introduction des Calculation Groups : Centraliser et factoriser les fonctions de Time Intelligence (YTD, MoM, YoY) à l'aide de Tabular Editor pour éviter la duplication de mesures DAX similaires.

Automatisation CI/CD complète : Connecter le dépôt Git à une plateforme DevOps (GitHub Actions ou Azure DevOps) afin de déclencher une publication automatique vers le Workspace de DEV dès qu'un git push est détecté sur la branche develop.

Optimisation fine BPA (Best Practice Analyzer) : Exécuter de manière systématique les règles du BPA de Tabular Editor pour nettoyer le modèle sémantique (suppression des colonnes de clés de jointure non masquées, optimisation des types de données pour réduire l'empreinte mémoire).