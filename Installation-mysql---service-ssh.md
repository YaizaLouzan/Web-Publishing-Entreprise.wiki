

## **Étape 1 : Préparer le fichier d'installation de MySQL**

1. **Téléchargez le fichier MySQL approprié :**

2. **Assurez-vous que vous avez un client SSH fonctionnel :**  
   Installez un outil comme **FileZilla**
---

## **Étape 2 : Transférer le fichier via SSH**



### 1 : Utiliser FileZilla
1. Ouvrez FileZilla.
2. Connectez-vous en SFTP (voir les paramètres dans les étapes précédentes).
3. Naviguez jusqu’au fichier téléchargé sur votre machine locale.
4. Transférez le fichier vers le serveur en le glissant-déposant dans un dossier de destination sur le serveur.

---

## **Étape 3 : Installer MySQL depuis le fichier transféré**

1. **Connectez-vous au serveur via SSH** :

2. **Naviguez jusqu’au dossier où vous avez transféré le fichier** :
   ```
   cd /chemin/destination
   ```

3. **Installer MySQL avec `dpkg`** :
  Faire la commande quand on est dans le répértoire : 

   ```bash
   sudo dpkg -i (nom installeur)
   ```

---

## **Étape 4 : Configurer et Démarrer MySQL**

1. **Lancez le service MySQL** :
   ```bash
   sudo service mysql start
   ```

2. **Configurer la sécurité de MySQL** :
   ```bash
   sudo mysql_secure_installation
   ```

3. **Testez la connexion à MySQL** :
   ```bash
   mysql -u root -p
   ```

---

## **Étape 5 : Vérifier l'accès SSH et MySQL**

