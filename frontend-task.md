## **Option 1 — INTERFACE TIMELINE**

### **Objectif**

Développer une interface web permettant d’afficher un fil de posts, de les liker, et d’interagir avec les commentaires.

### **Exigences**

- Page affichant une liste de posts (via API réelle ou mockée)
- Bouton "like" avec mise à jour immédiate (optimistic update conseillé)
- Page de détails d’un post affichant les commentaires
- Ajout d’un commentaire depuis l’interface
- Gestion d’état propre (libre choix : Redux, Zustand, Context, etc.)
- Interface responsive
- Bonus : scroll infini (infinite scroll)

### **Livrables**

- Repository Git
- README indiquant :
  - Installation
  - Organisation de l’état
  - Décisions techniques

<img src="./timeline.png" alt="timeline-screenshot" style="zoom:25%;" />

------

## **Option 2 — INTERFACE SHOP**

### **Objectif**

Développer l’interface d’une boutique web incluant un panier, sans module de paiement.

### **Exigences**

- Page listant les produits
- Page de détails d’un produit
- Ajout au panier
- Page panier permettant :
  - Consultation des articles
  - Modification de la quantité
  - Suppression d’un article
- Persistance locale du panier (localStorage)
- Gestion d’état propre et composantisation claire

### **Livrables**

- Repository Git
- README explicatif

<img src="./shop.png" alt="shop-screenshot" style="zoom:25%;" />