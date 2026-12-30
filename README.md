Suivi de l'effectivité des enseignements

Prototype d'application de bureau qui exploite les cahiers de texte pour vérifier que les cours prévus ont réellement eu lieu. Projet académique réalisé en équipe.

Fonctionnalités
Affichage du cahier de texte : date, jour, matière, contenu et tenue du cours
Décompte des cours non tenus par rapport au total
Connexion avec quatre rôles : responsable pédagogique, coordinateur pédagogique, membre de la commission et chef de département
Technologies

Python, PyQt5, MySQL, UML

Conception

La modélisation UML est disponible en PDF dans le dépôt : cas d'utilisation (DiagCasD1, DiagCasD2), classes (DiagDeClasse) et séquences (DiagSequence).

Lancement

Prérequis : Python 3 et un serveur MySQL démarré en local.

Récupérer le projet et installer les dépendances :
bash
git clone https://github.com/CookieKOD/projetSGBD.git
cd projetSGBD
pip install PyQt5 mysql-connector-python
Créer la base avec ce schéma minimal, déduit des requêtes de l'application :
sql
CREATE DATABASE ecole CHARACTER SET utf8mb4;
USE ecole;

CREATE TABLE Utilisateurs (
  id INT AUTO_INCREMENT PRIMARY KEY,
  nom_utilisateur VARCHAR(100) NOT NULL UNIQUE,
  mot_de_passe VARCHAR(255) NOT NULL,
  role VARCHAR(50) NOT NULL
);

CREATE TABLE Matiere (
  id INT AUTO_INCREMENT PRIMARY KEY,
  nom VARCHAR(100) NOT NULL
);

CREATE TABLE CahierDeTexte (
  id INT AUTO_INCREMENT PRIMARY KEY,
  date DATE NOT NULL,
  jour VARCHAR(10) NOT NULL,
  matiere_id INT NOT NULL,
  contenu TEXT,
  cours_a_eu_lieu BOOLEAN NOT NULL DEFAULT FALSE,
  FOREIGN KEY (matiere_id) REFERENCES Matiere(id)
);

Sous Linux, démarrer MySQL avec lower_case_table_names=1, car le code mélange majuscules et minuscules dans les noms de base et de tables.

Adapter si besoin les identifiants MySQL dans les fichiers Python, puis lancer :
bash
python affichageCahierdeTexte.py   # cahier de texte et cours non tenus
python pagelogin1.py               # connexion selon le rôle
État du projet

Prototype pédagogique. Restent à développer : le contenu des pages propres à chaque rôle, la navigation par semaine et par mois (affichagesemmois.py) et le chiffrement des mots de passe.
