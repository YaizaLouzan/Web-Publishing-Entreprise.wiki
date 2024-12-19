---

# Documentation d'installation et de configuration de MySQL sur Debian

## Contexte

Cette section documente les étapes détaillées de l'installation et de la configuration de MySQL sur un serveur Debian, en commençant par l'installation du serveur MySQL et en poursuivant avec la création d'une base de données et d'un utilisateur.

---

## 1. Installation de MySQL Server

### Commande exécutée
```bash
sudo apt-get install mysql-server
```

### Description

Vous avez utilisé cette commande pour installer le paquet `mysql-server` sur votre système Debian. Le processus d'installation a téléchargé et installé plusieurs paquets nécessaires au fonctionnement de MySQL, dont `mysql-client`, `mysql-server`, et `mysql-common`.

### Résultat de l'installation

L'installation a réussi, et les paquets suivants ont été installés :

- **libaio1**
- **libdbd-mysql-perl**
- **libdbi-perl**
- **libhtml-template-perl**
- **libmysqlclient18**
- **mysql-client-5.5**
- **mysql-common**
- **mysql-server**
- **mysql-server-5.5**
- **mysql-server-core-5.5**

Après l'installation, le service MySQL a été démarré automatiquement. Aucune mise à jour n'était nécessaire à ce moment-là.

#### Messages importants lors de l'installation :
- Le serveur MySQL a démarré sans erreur.
- Un avertissement concernant la configuration obsolète des options dans le fichier de configuration MySQL a été affiché.

---

## 2. Tentative de connexion à MySQL avec l'utilisateur root

### Commande exécutée
```bash
mysql
```

### Résultat de la commande

Après l'installation, vous avez tenté de vous connecter à MySQL en tant qu'utilisateur root sans spécifier de mot de passe. Cependant, l'accès a été refusé :

```
ERROR 1045 (28000): Access denied for user 'root'@'localhost' (using password: NO)
```

Cela signifie qu'un mot de passe est requis pour l'utilisateur root, ou qu'une configuration d'accès supplémentaire est nécessaire.

---

## 3. Sécurisation de l'installation avec `mysql_secure_installation`

### Commande exécutée
```bash
mysql_secure_installation
```

### Description

La commande `mysql_secure_installation` est utilisée pour sécuriser une installation MySQL en configurant plusieurs paramètres importants, notamment la définition du mot de passe root, la suppression des utilisateurs anonymes, et la suppression de la base de données de test.

### Étapes suivies :

1. **Mot de passe root** :
   - Si vous n'aviez pas encore défini de mot de passe pour l'utilisateur root, vous avez eu la possibilité de le faire. Si le mot de passe était déjà défini, vous avez été invité à le modifier.
   - Vous avez choisi de modifier le mot de passe root.
   - Un mot de passe a été défini et confirmé avec succès.

2. **Suppression des utilisateurs anonymes** :
   - Vous avez été invité à supprimer les utilisateurs anonymes. Vous avez choisi de conserver ces utilisateurs pour l'instant (`n`).

3. **Connexion root à distance** :
   - Vous avez été invité à interdire la connexion à distance pour l'utilisateur root. Vous avez choisi de ne pas restreindre cette connexion (`n`).

4. **Suppression de la base de données de test** :
   - Vous avez été invité à supprimer la base de données de test, mais une erreur est survenue car cette base de données n'existait pas :
     ```
     ERROR 1008 (HY000) at line 1: Can't drop database 'test'; database doesn't exist
     ```
   - Malgré cette erreur, l'opération de suppression a été ignorée et le script a continué sans problème.

5. **Rechargement des privilèges** :
   - Le script a demandé de recharger les privilèges pour que les changements prennent effet. Vous avez confirmé en répondant `y`.

### Résultats de `mysql_secure_installation` :
- Le mot de passe root a été modifié avec succès.
- Les utilisateurs anonymes n'ont pas été supprimés.
- La base de données de test n'a pas pu être supprimée, mais ce n'est pas une erreur critique.
  
---

## 4. Tentatives de connexion avec le mot de passe root

### Commande exécutée
```bash
mysql -u root -p
```

### Résultat de la première tentative

Après avoir sécurisé l'installation, vous avez tenté de vous connecter à MySQL en utilisant le mot de passe que vous venez de définir. Cependant, vous avez reçu l'erreur suivante :

```
ERROR 1045 (28000): Access denied for user 'root'@'localhost' (using password: YES)
```

Cela indique que l'accès était toujours refusé, probablement à cause d'une mauvaise configuration ou d'un mot de passe incorrect.

### Résultat de la deuxième tentative

Après avoir réessayé avec le bon mot de passe, vous avez réussi à vous connecter à MySQL :

```
Welcome to the MySQL monitor.  Commands end with ; or \g.
```

Cela indique que la connexion a été réussie et que vous êtes désormais dans le client MySQL.

---

## 5. Création d'une base de données et d'un utilisateur

### Commandes exécutées

1. **Création d'une base de données** :
    ```sql
    CREATE DATABASE testdb;
    ```
   Cette commande crée une nouvelle base de données nommée `testdb`.

2. **Création d'un utilisateur** :
    ```sql
    CREATE USER 'testuser'@'localhost' IDENTIFIED BY 'Admlocal1';
    ```
   Cette commande crée un utilisateur `testuser` avec le mot de passe `Admlocal1`.

3. **Attribution des privilèges à l'utilisateur** :
    ```sql
    GRANT ALL ON testdb.* TO 'testuser' IDENTIFIED BY 'Admlocal1';
    ```
   Cette commande accorde tous les privilèges sur la base de données `testdb` à l'utilisateur `testuser`.

### Résultat

Les commandes ont été exécutées avec succès, et la base de données ainsi que l'utilisateur ont été créés avec les privilèges appropriés.

---

## 6. Connexion avec l'utilisateur `testuser`

### Commande exécutée
```bash
mysql -u testuser -p
```

### Résultat

Vous avez essayé de vous connecter à MySQL avec le nouvel utilisateur `testuser` et avez utilisé le mot de passe `Admlocal1`. La connexion a été réussie :

```
Welcome to the MySQL monitor.  Commands end with ; or \g.
```

Cela montre que l'utilisateur a bien été créé et que la connexion fonctionne comme prévu.

---

## Résumé des étapes

1. **Installation de MySQL Server** : Vous avez installé MySQL en utilisant `sudo apt-get install mysql-server`.
2. **Sécurisation de MySQL** : Vous avez sécurisé l'installation en définissant un mot de passe root et en configurant diverses options de sécurité avec `mysql_secure_installation`.
3. **Connexion avec l'utilisateur root** : Après avoir rencontré une erreur de connexion, vous avez réussi à vous connecter à MySQL avec le mot de passe root correct.
4. **Création de la base de données et de l'utilisateur** : Vous avez créé une base de données `testdb` et un utilisateur `testuser` avec des privilèges.
5. **Connexion avec l'utilisateur `testuser`** : Vous avez réussi à vous connecter à MySQL en tant que `testuser`.

---

Si vous avez d'autres questions ou besoin d'aide supplémentaire, n'hésitez pas à me demander !