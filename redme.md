# Redme du Projet Data Base sur la gestion d'une école
## Objectif du projet
Ce projet consiste à concevoir une base de données relationnelle pour une école informatique afin de centraliser, sécuriser et gérer efficacement les informations liées aux:
* étudiants,
* enseignants,
* matières,
* notes,
* promotions,
* absences.

## Structure de la base de données 
* Base: ecole_db
* Tables principales: 
    * Enseigant
    * Etudiant 
    * Promotion 
    * Matière
    * Note
    * Absence
    * Tables d'association:
        * Etudiant_promotion
        * Enseignement_Matiere
Chaque table est liée par des clés primaires (id) et des clés étrangères garantissant la cohérence des données.

## Création des tables
Les tables sont créées via le script SQL fourni dans le fichier projet_sgbd_1.sql
## 3. Insertion de données exemples
* enseignants
* étudiants
* 2 promotions
* 2 matières
* leurs relations correspondantes

### Exemples de requêtes SQL
* liste des étudiants:

SELECT nom AS last_name, prenom AS first_name FROM Etudiant;

* Retards non justifiés supérieurs à 10 minutes:

SELECT *
FROM Absence
WHERE justifie = 0 AND minutes_retard > 10
ORDER BY minutes_retard DESC;

* Notes entre 15 et 20 publiées cette année:
SELECT 
    n.valeur,
    e.nom AS etudiant_nom,
    e.prenom AS etudiant_prenom,
    ens.email AS enseignant_email
FROM Note n
JOIN Etudiant e ON n.id_etudiant = e.id
JOIN Enseignant ens ON n.id_enseignant = ens.id
WHERE n.valeur BETWEEN 15 AND 20
  AND YEAR(n.date_publication) = YEAR(CURDATE());


![alt text](data_base.png)