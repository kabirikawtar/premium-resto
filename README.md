# 🍽️ PremiumResto — Système de Gestion des Pourboires

Une application web front-end permettant la gestion et la répartition automatisée des pourboires dans un restaurant. Le système distingue deux rôles : **Administrateur** (Directeur) et **Serveur**, avec un calcul intelligent des parts basé sur la performance.

---

## 📋 Description du Projet

**PremiumResto** est une application de gestion des pourboires développée en HTML/CSS/JS vanilla. Elle permet aux serveurs de saisir leurs services quotidiens (tables servies et plaintes éventuelles), tandis que l'administrateur consulte un tableau de bord récapitulatif avec calcul automatique de la répartition du pot commun selon des règles métier prédéfinies.

---

## ✨ Fonctionnalités

### Authentification
- Page de connexion sécurisée avec vérification des identifiants
- Redirection automatique selon le rôle (`admin` ou `serveur`)
- Gestion de session via `localStorage`
- Déconnexion sécurisée

### Espace Serveur
- Visualisation de l'historique personnel des services
- Ajout d'un nouveau service (date, nombre de tables, plaintes)
- Modification et suppression des services existants
- Panneau latéral (side panel) pour le formulaire de saisie

### Espace Administrateur
- Tableau de bord avec statistiques globales :
  - Nombre de serveurs actifs
  - Total des parts attribuées
  - Valeur d'une part (en DH)
- Filtrage par mois de calcul
- Saisie du **Pot Commun Collecté** (montant total à répartir)
- Tableau récapitulatif par serveur avec :
  - Tables servies
  - Nombre de plaintes
  - Grade / Statut (Standard ou Efficace)
  - Parts attribuées
  - **Pourboire final calculé**

### Règles de Calcul Automatique
| Règle | Détail |
|-------|--------|
| **Parts de base** | ≤ 50 tables = **1 part** \| > 50 tables = **2 parts** |
| **Pénalité plaintes** | Si plaintes ≥ 1 : **-20%** sur les parts |
| **Valeur d'une part** | `Pot Commun ÷ Total des Parts` (règle de trois) |
| **Pourboire final** | `Parts Attribuées × Valeur d'une Part` |

---

## 🛠️ Technologies Utilisées

- **HTML5** — Structure sémantique
- **CSS3** — Mise en page et design responsive (via `style.css`)
- **JavaScript (Vanilla)** — Logique métier, DOM manipulation, gestion de données
- **LocalStorage** — Persistance des données côté client (utilisateurs, services, session)

---

## 📁 Structure du Projet

```
├── index.html      # Page d'authentification (login)
├── serveur.html    # Espace serveur (CRUD des services)
├── admin.html      # Espace administrateur (rapport & calculs)
├── style.css       # Feuille de styles commune
└── README.md       # Documentation du projet
```

---

## 🔐 Identifiants de Connexion

| Rôle | Identifiant | Mot de passe |
|------|-------------|--------------|
| **Administrateur** | `Directeur` | `admin2024` |
| **Serveur 1** | `Alice` | `alice123` |
| **Serveur 2** | `Bob` | `bob123` |

> ⚠️ Les utilisateurs et les données de démonstration sont initialisés automatiquement dans le `localStorage` au premier chargement de `index.html`.

---

## 🚀 Comment Utiliser

1. **Cloner ou télécharger** les fichiers du projet
2. **Ouvrir** `index.html` dans un navigateur web moderne
3. **Se connecter** avec l'un des identifiants ci-dessus
4. **En tant que Serveur** : saisir vos services quotidiens via le bouton "+ Nouveau Service"
5. **En tant qu'Administrateur** : sélectionner un mois, renseigner le pot commun, et consulter le calcul automatique de répartition

---

## 📊 Règles Métier Détaillées

### Attribution des Parts
- Un serveur est considéré **actif** s'il a servi au moins une table dans le mois sélectionné.
- **Grade "Standard"** : 1 part pour ≤ 50 tables servies.
- **Grade "Efficace"** : 2 parts pour > 50 tables servies.

### Pénalités
- Chaque serveur ayant au moins une plainte subit une pénalité de **20%** sur ses parts.
- Exemple : 2 parts → 1.6 parts après pénalité.

### Répartition du Pot Commun
- Le pot commun est divisé par le **total des parts** de tous les serveurs actifs.
- La valeur d'une part est ensuite multipliée par les parts individuelles de chaque serveur.

---

## 📝 Notes Techniques

- **Persistance** : Toutes les données sont stockées dans le `localStorage` du navigateur. Aucun backend ni base de données externe n'est requis.
- **Sécurité** : La vérification des rôles est effectuée côté client via JavaScript. L'application est conçue pour un usage local/pédagogique.
- **Responsive** : Le design s'adapte grâce à la feuille de style `style.css`.

---

## 👨‍🏫 Contexte Scolaire

Projet réalisé dans le cadre d'un cours de développement web, visant à démontrer la maîtrise de :
- La structure HTML et la sémantique
- La stylisation CSS
- La logique algorithmique en JavaScript (conditions, boucles, calculs)
- La manipulation du DOM et du `localStorage`
- La gestion d'authentification simple et de rôles utilisateurs

---

## 📌 Auteur

Projet développé par Kabiri Kawtar dans le cadre de la formation en développement web.

> *Système de gestion des pourboires — PremiumResto*
