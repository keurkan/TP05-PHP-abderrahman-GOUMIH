# TP 5 — Maîtriser PDO en PHP (Gestion des étudiants)

- **Auteur :** Abderrahman Goumih
- **Module :** Programmation Web 2 (2026/2027)

## Mise en place

1. Démarrer **Apache** et **MySQL** dans XAMPP.
2. Importer `sql/creation_base.sql` dans phpMyAdmin (`http://localhost/phpmyadmin`) pour créer la base `gestion_etudiants` et les 3 étudiants de test.
3. Ouvrir l'application dans le navigateur : `http://localhost/gestion_etudiants/` (ou `http://localhost/TP5_php/`).

## Fonctionnalités réalisées

- **Partie 1 :** Base MySQL `gestion_etudiants` (`sql/creation_base.sql`)
- **Partie 2 :** Connexion PDO sécurisée avec DSN, `ERRMODE_EXCEPTION`, `FETCH_ASSOC` et `ATTR_EMULATE_PREPARES => false` (`config/connexion.php`)
- **Partie 3 :** Formulaire d'ajout avec validation serveur, requête préparée `INSERT` (`prepare`, `bindValue`, `PDO::PARAM_NULL`, `execute`), gestion des doublons SQL `1062` (`PDOException::errorInfo`) et pattern Post/Redirect/Get (`ajouter.php`)
- **Partie 4 :** Liste des étudiants avec `query()`, `fetchAll()`, `columnCount()` et protection XSS via `e()` / `htmlspecialchars()` (`liste.php`)
- **Partie 5 (Bonus) :**
  - Filtrage par filière via requête préparée et `bindParam()` (`liste.php`)
  - Suppression sécurisée en POST avec `DELETE` préparé, `PDO::PARAM_INT` et `rowCount()` (`supprimer.php`)
- **Réponses écrites :** Questions 1 à 4 dans `reponses.txt`
