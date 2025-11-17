## **Option 1 — API TIMELINE**

### **Objectif**

Concevoir et implémenter une API backend minimale permettant d’afficher un fil d’actualités (timeline) avec système de likes et de commentaires.

### **Exigences**

- Endpoints requis :
  - Récupérer une liste paginée de posts
  - Aimer / Annuler un like sur un post
  - Ajouter un commentaire à un post
  - Récupérer la liste des commentaires d’un post
- Authentification simple (token statique, mock ou vraie auth)
- Persistance en base de données (PostgreSQL, MySQL, MongoDB, etc.)
- Schémas/migrations inclus
- Validation des données en entrée
- Gestion propre des erreurs et codes HTTP
- Bonus apprécié : cache ou optimisation des compteurs de likes

### **Livrables**

- Un repository Git
- Un README contenant :
  - Instructions d’installation
  - Documentation des endpoints (Swagger ou Markdown)
  - Description du schéma de données

<img src="./timeline.png" alt="timeline-screenshot" style="zoom:25%;" />

---

## **Option 2 — API SHOP (sans paiement)**

### **Objectif**

Créer une API backend simple permettant de gérer une boutique : produits, panier, interactions basiques.

### **Exigences**

- Endpoints requis :
  - Lister les produits
  - Récupérer les détails d’un produit
  - Ajouter un article au panier
  - Modifier les quantités ou retirer un article
  - Voir le panier de l’utilisateur
- Le panier doit être géré par utilisateur
- Persistance en base de données
- Validation des données utilisateurs
- Gestion des cas particuliers :
  - Ajouter un produit déjà présent dans le panier
  - Quantité négative
  - Suppression d’articles inexistants

### **Livrables**

- Repository Git
- README complet avec documentation des endpoints

<img src="./shop.png" alt="shop-screenshot" style="zoom:25%;" />