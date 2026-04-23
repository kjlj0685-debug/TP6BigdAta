
# TP6 – Bases de données NoSQL (Cassandra)

## 📌 Description
Ce TP consiste à mettre en place une base de données NoSQL avec Apache Cassandra afin de gérer des restaurants et leurs inspections.

---

## 🎯 Objectifs
- Créer un Keyspace
- Créer des tables
- Importer des données CSV
- Exécuter des requêtes CQL
- Comprendre les limites de Cassandra

---

## ⚙️ Technologies utilisées
- Apache Cassandra
- Docker
- CQL (Cassandra Query Language)

---

## 🗄️ Création de la base de données

```sql
CREATE KEYSPACE resto_NY
WITH REPLICATION = {
  'class': 'SimpleStrategy',
  'replication_factor': 1
};

USE resto_NY;

Création des tables
      Table Restaurant
        CREATE TABLE Restaurant (
         id INT,
         name TEXT,
         borough TEXT,
         buildingnum TEXT,
         street TEXT,
         zipcode INT,
          phone TEXT,
           cuisinetype TEXT,
          PRIMARY KEY (id)
);

CREATE INDEX fk_Restaurant_cuisine ON Restaurant (cuisinetype);
## ⚙️  Table Inspection
      CREATE TABLE Inspection (
        idrestaurant INT,
        inspectiondate DATE,
          violationcode TEXT,
         violationdescription TEXT,
         criticalflag TEXT,
          score INT,
          grade TEXT,
          PRIMARY KEY (idrestaurant, inspectiondate)
);

      CREATE INDEX fk_Inspection_grade ON Inspection (grade);

📥 Importation des données
COPY Restaurant (...) FROM '/restaurants.csv';
COPY Inspection (...) FROM '/restaurants_inspections.csv';
    Résultats  
       25k restaurants
       441k inspections


🔎 Requêtes
     SELECT name FROM Restaurant;

    SELECT name FROM Restaurant 
    WHERE cuisinetype = 'French' ALLOW FILTERING;

    SELECT name FROM Restaurant 
     WHERE borough = 'BROOKLYN' ALLOW FILTERING;

    SELECT name, borough 
    FROM Restaurant 
      WHERE id = 41569764;

    SELECT inspectiondate, grade 
    FROM Inspection 
     WHERE idrestaurant = 41569764;

📈 Analyse
  - Cassandra est basée sur le Query-driven design
  -Les requêtes doivent utiliser le Primary Key
  -ALLOW FILTERING est une solution non optimale
  - Pas de support pour JOIN
  
✅ Conclusion

Ce TP a permis de comprendre le fonctionnement de Cassandra et les différences avec les bases relationnelles