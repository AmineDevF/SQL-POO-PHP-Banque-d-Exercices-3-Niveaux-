# SQL — Base de données + Exercices (10 par niveau)

## 0) Base de données fournie (MySQL)

### Script (DDL + INSERT)

> Exécute ce script une seule fois pour créer la base et les données de test.

```sql
DROP TABLE IF EXISTS paiement;
DROP TABLE IF EXISTS ligne_commande;
DROP TABLE IF EXISTS commande;
DROP TABLE IF EXISTS produit;
DROP TABLE IF EXISTS categorie;
DROP TABLE IF EXISTS client;

CREATE TABLE client (
  id INT PRIMARY KEY AUTO_INCREMENT,
  nom VARCHAR(100) NOT NULL,
  email VARCHAR(150) NOT NULL UNIQUE,
  ville VARCHAR(80) NOT NULL,
  date_inscription DATE NOT NULL,
  actif TINYINT(1) NOT NULL DEFAULT 1
);

CREATE TABLE categorie (
  id INT PRIMARY KEY AUTO_INCREMENT,
  nom VARCHAR(80) NOT NULL UNIQUE
);

CREATE TABLE produit (
  id INT PRIMARY KEY AUTO_INCREMENT,
  nom VARCHAR(120) NOT NULL,
  prix DECIMAL(10,2) NOT NULL,
  stock INT NOT NULL,
  id_categorie INT NOT NULL,
  actif TINYINT(1) NOT NULL DEFAULT 1,
  FOREIGN KEY (id_categorie) REFERENCES categorie(id)
);

CREATE TABLE commande (
  id INT PRIMARY KEY AUTO_INCREMENT,
  id_client INT NOT NULL,
  date_commande DATETIME NOT NULL,
  statut ENUM('EN_ATTENTE','PAYEE','ANNULEE','LIVREE') NOT NULL,
  FOREIGN KEY (id_client) REFERENCES client(id)
);

CREATE TABLE ligne_commande (
  id_commande INT NOT NULL,
  id_produit INT NOT NULL,
  qte INT NOT NULL,
  prix_unitaire DECIMAL(10,2) NOT NULL,
  PRIMARY KEY (id_commande, id_produit),
  FOREIGN KEY (id_commande) REFERENCES commande(id),
  FOREIGN KEY (id_produit) REFERENCES produit(id)
);

CREATE TABLE paiement (
  id INT PRIMARY KEY AUTO_INCREMENT,
  id_commande INT NOT NULL,
  date_paiement DATETIME NOT NULL,
  montant DECIMAL(10,2) NOT NULL,
  mode ENUM('CARTE','CASH','VIREMENT') NOT NULL,
  FOREIGN KEY (id_commande) REFERENCES commande(id)
);

INSERT INTO categorie (nom) VALUES
('Informatique'), ('Livres'), ('Maison');

INSERT INTO client (nom,email,ville,date_inscription,actif) VALUES
('Amine','amine@mail.com','Rabat','2025-01-15',1),
('Sara','sara@mail.com','Casablanca','2025-03-02',1),
('Youssef','youssef@mail.com','Rabat','2024-12-20',0),
('Khadija','khadija@mail.com','Fes','2025-06-01',1),
('Omar','omar@mail.com','Tanger','2026-02-10',1),
('Nadia','nadia@mail.com','Casablanca','2026-03-05',1);

INSERT INTO produit (nom,prix,stock,id_categorie,actif) VALUES
('Laptop Pro 14',12000.00,5,1,1),
('Souris USB',120.00,40,1,1),
('Clavier Meca',650.00,12,1,1),
('Roman XYZ',90.00,100,2,1),
('SQL Facile',180.00,30,2,1),
('Aspirateur',1500.00,0,3,1),
('Lampe LED',250.00,25,3,0),
('Clean Code',220.00,18,2,1);

INSERT INTO commande (id_client,date_commande,statut) VALUES
(1,'2026-03-01 10:15:00','PAYEE'),
(1,'2026-03-20 18:40:00','LIVREE'),
(2,'2026-03-05 09:05:00','ANNULEE'),
(2,'2026-04-02 14:00:00','EN_ATTENTE'),
(4,'2026-03-11 11:11:00','PAYEE'),
(5,'2026-02-25 16:30:00','PAYEE'),
(6,'2026-03-28 08:00:00','PAYEE');

INSERT INTO ligne_commande (id_commande,id_produit,qte,prix_unitaire) VALUES
(1,1,1,12000.00),
(1,2,2,120.00),
(2,5,1,180.00),
(2,8,2,220.00),
(3,4,3,90.00),
(4,3,1,650.00),
(5,2,1,120.00),
(5,6,1,1500.00),
(6,4,1,90.00),
(6,2,1,120.00),
(7,1,1,12000.00),
(7,3,1,650.00);

INSERT INTO paiement (id_commande,date_paiement,montant,mode) VALUES
(1,'2026-03-01 10:20:00',12240.00,'CARTE'),
(2,'2026-03-20 18:45:00',620.00,'CARTE'),
(5,'2026-03-11 11:12:00',1620.00,'CASH'),
(6,'2026-02-25 16:40:00',210.00,'VIREMENT'),
(7,'2026-03-28 08:10:00',12650.00,'CARTE');
```

---

## Série 1 — Niveau Facile (10 questions)

1) Affiche tous les clients **actifs** (`id`, `nom`, `ville`).  
2) Affiche les produits **actifs** avec `stock > 0` (`nom`, `prix`, `stock`) triés par prix décroissant.  
3) Affiche les produits dont le nom contient le mot **"SQL"**.  
4) Affiche les commandes **PAYEE** (`id`, `id_client`, `date_commande`).  
5) Affiche le nombre total de clients.  
6) Affiche le prix **max**, **min** et **moyen** des produits.  
7) Affiche les produits **en rupture** (`stock = 0`).  
8) Affiche les clients inscrits en **2026**.  
9) Affiche les 3 produits les plus chers (`nom`, `prix`).  
10) Affiche les commandes entre `2026-03-01` et `2026-03-31` (inclus).

---

## Série 2 — Niveau Moyen (10 questions)

1) Affiche chaque produit avec sa **catégorie** (`nom_produit`, `nom_categorie`).  
2) Calcule le **montant total** de chaque commande (`id_commande`, `total`) à partir de `ligne_commande`.  
3) Affiche les commandes avec le nom du client (`id_commande`, `nom_client`, `statut`, `date_commande`).  
4) Affiche les clients qui **n’ont aucune commande**.  
5) Pour chaque client, affiche le nombre de commandes (`nom_client`, `nb_commandes`).  
6) Affiche le total des ventes (somme des lignes) par **catégorie**.  
7) Affiche les commandes dont le total est **> 1000**.  
8) Affiche les produits **jamais commandés**.  
9) Pour mars 2026, affiche le nombre de commandes par **statut**.  
10) Affiche les commandes **PAYEE** qui n’ont **pas de paiement** enregistré.

---

## Série 3 — Niveau Difficile (10 questions)

1) Affiche le **top 2 clients** par montant total acheté (`nom`, `total_achete`).  
2) Affiche, pour chaque client, la date de sa **dernière commande** (même s’il n’a aucune commande).  
3) Affiche les produits dont le chiffre d’affaires total (somme des lignes) est **supérieur à la moyenne** du CA des produits.  
4) Affiche les commandes **ANNULEE** avec leur total calculé.  
5) Affiche les clients qui ont acheté au moins **2 catégories différentes**.  
6) Pour mars 2026, affiche la catégorie la plus vendue (en quantité).  
7) Affiche les produits vendus **uniquement** en mars 2026 (pas en février/avril 2026).  
8) Affiche les commandes **PAYEE** où le montant payé (`paiement`) est **différent** du total calculé (lignes).  
9) Affiche les clients actifs dont le panier moyen (moyenne du total par commande) est **> 500**.  
10) Affiche les commandes contenant au moins un produit **inactif** (`produit.actif = 0`).  

