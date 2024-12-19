---

# Documentation d'installation et de configuration de MySQL sur Debian


## 1. Installation de MySQL Server

### Commande exécutée
```
sudo apt-get install mysql-server
```

#### Messages importants lors de l'installation :
- Le serveur MySQL a démarré sans erreur.
- Un avertissement concernant la configuration obsolète des options dans le fichier de configuration MySQL a été affiché.

---

## 2. Sécurisation de l'installation avec `mysql_secure_installation`

### commande
```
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
   - Vous avez été invité à supprimer la base de données de test.

5. **Rechargement des privilèges** :
   - Le script a demandé de recharger les privilèges pour que les changements prennent effet. Vous avez confirmé en répondant `y`.

---

## 4.  connexion mysql avec le mot de passe root

### Commande : 
``` 
mysql -u root -p

```
Welcome to the MySQL monitor.  Commands end with ; or \g.
```

Cela indique que la connexion a été réussie et que vous êtes désormais dans le client MySQL. 
``` 
---

## 5. Création d'une base de données et d'un utilisateur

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

---
