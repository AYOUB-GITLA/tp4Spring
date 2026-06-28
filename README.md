# TP Hibernate + MySQL — hibernate-tp

## Structure du projet

```
hibernate-tp/
├── pom.xml
├── README.md
└── src/
    ├── main/
    │   ├── java/
    │   │   ├── dao/
    │   │   │   └── IDao.java
    │   │   ├── entities/
    │   │   │   ├── Machine.java
    │   │   │   └── Salle.java
    │   │   ├── services/
    │   │   │   ├── MachineService.java
    │   │   │   └── SalleService.java
    │   │   ├── util/
    │   │   │   └── HibernateUtil.java
    │   │   └── test/
    │   │       └── Test.java
    │   └── resources/
    │       └── hibernate.cfg.xml
    └── test/
        └── java/
            ├── SalleServiceTest.java
            └── MachineServiceTest.java
```

---

##  MODIFICATIONS REQUISES AVANT D'EXÉCUTER

### 1. Configurer la base de données MySQL

Le fichier `src/main/resources/hibernate.cfg.xml` contient les paramètres de connexion.
**CREER LA BASE AUTOMATIQUEMENT SI N EXISTE PAS :

```xml
<property name="hibernate.connection.url">JDBC:mysql://localhost:3306/db_tpJee_hib?createDatabaseIfNotExist=true</property>
<property name="hibernate.connection.username">root</property>
<property name="hibernate.connection.password"></property>
```


> Hibernate créera automatiquement les tables `salles` et `machine`
> grâce à la propriété `hibernate.hbm2ddl.auto=update`.

### 3. Getters / Setters / Constructeurs ajoutés

Le TP ne fournit pas les getters, setters et constructeurs des entités
**Ces éléments ont été ajoutés manuellement** dans `Machine.java` et `Salle.java`
pour que le projet compile correctement. Aucun changement de logique n'a été effectué.

---

## Prérequis

- Java 11+
- Maven 3.6+
- MySQL 8.x en cours d'exécution sur le port 3306
- IntelliJ IDEA (recommandé)

---

## Lancer le projet dans IntelliJ IDEA

1. **Ouvrir** le projet : `File > Open` → sélectionner le dossier `hibernate-tp`
2. **Laisser Maven** télécharger les dépendances automatiquement
3. **Modifier** `hibernate.cfg.xml` avec vos identifiants MySQL
4. **Exécuter** la classe `test.Test` (clic droit → Run 'Test.main()')

---

## Lancer avec Maven en ligne de commande

```bash
# Compiler le projet
mvn compile

# Exécuter la classe de test principale
mvn exec:java -Dexec.mainClass="test.Test"

# Lancer les tests JUnit
mvn test
```

---

## Notes

- Le `&` dans l'URL JDBC du fichier XML est écrit `&amp;` .
- Le TP original écrivait `&` directement, ce qui ma causé une erreur XML.

Résultat d'exécution:
L'application a été exécutée avec succès en utilisant Hibernate ORM 5.6.9.Final et une base de données MySQL 8.
Initialisation de la base de données
Au démarrage, Hibernate a automatiquement créé les tables suivantes :

salles
Machine

La relation entre les deux tables a également été créée via une clé étrangère (salle_id).
Insertion des données:

Deux salles ont été enregistrées :

Salle
A1
B2

Deux machines ont ensuite été associées à ces salles :

Référence	Salle	Date d'achat
M123	A1	2026-06-27
M124	B2	2026-06-27
Résultat des requêtes

Affichage des salles et de leurs machines :

Salle: A1
Machine: M123

Salle: B2
Machine: M124

Recherche des machines achetées entre le 01/01/2010 et la date courante :

M123 achetée le 2026-06-27
M124 achetée le 2026-06-27
Conclusion

L'exécution confirme le bon fonctionnement de l'application :

Connexion à la base de données MySQL.
Création automatique du schéma avec Hibernate.
Persistance des entités Salle et Machine.
Gestion correcte de la relation entre les entités.
Exécution des requêtes HQL avec affichage des résultats attendus.
Fin d'exécution sans erreur (Exit code 0).