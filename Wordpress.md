
# **Installation Manuelle de WordPress**

### **Prérequis :**
- Une base de données MySQL déjà créée avec un utilisateur et un mot de passe.
- Un hébergement web avec PHP et MySQL activés.
- Un client FTP (exemple : FileZilla) pour envoyer les fichiers à l'hébergement.

---

## **Étape 1 : Télécharger WordPress**
1. Rendez-vous sur [https://fr.wordpress.org/download/](https://fr.wordpress.org/download/).
2. Téléchargez l'archive ZIP de WordPress.
3. Décompressez l'archive dans un dossier vide de votre ordinateur.

---

## **Étape 2 : Configurer la Base de Données**
1. Localisez le fichier `wp-config-sample.php` dans le dossier extrait.
2. Ouvrez ce fichier avec un éditeur de texte (exemple : Notepad++, WordPad ou tout autre éditeur de votre choix).
3. Complétez les informations suivantes :

   ```php
   /** Nom de la base de données */
   define('DB_NAME', 'votre_nom_de_base_de_donnees');

   /** Nom d'utilisateur MySQL */
   define('DB_USER', 'votre_nom_utilisateur');

   /** Mot de passe MySQL */
   define('DB_PASSWORD', 'votre_mot_de_passe');

   /** Adresse de l’hôte MySQL */
   define('DB_HOST', 'localhost');
   ```

4. Sauvegardez ce fichier sous le nom **`wp-config.php`**.

---

## **Étape 3 : Transférer les fichiers sur votre hébergement**
1. Connectez-vous à votre hébergement avec un client FTP (par exemple, FileZilla).
2. Téléversez tous les fichiers WordPress (y compris le fichier `wp-config.php`) dans le dossier public de votre hébergement, souvent nommé **`public_html`** ou **`www`**.

---

## **Étape 4 : Lancer l’installation via votre navigateur**
1. Ouvrez votre navigateur et accédez à l'URL correspondant à votre site (exemple : `http://votre-domaine/wp-admin/install.php`).
2. Suivez les étapes de l’installateur WordPress :
   - Renseignez le titre de votre site.
   - Définissez un identifiant (par défaut, c'est `admin`) et un mot de passe.
   - Ajoutez une adresse e-mail valide.
3. Cliquez sur **Installer WordPress**.

---

## **Étape 5 : Résoudre les problèmes de configuration (si nécessaire)**
Si l'installation ne fonctionne pas :
- Vérifiez les informations dans le fichier **`wp-config.php`** (nom de la base, utilisateur, mot de passe, hôte).
- Si nécessaire, modifiez ces informations directement dans `wp-config.php` et réessayez.

---

## **Étape 6 : Connexion à WordPress**
1. Une fois l'installation terminée, vous serez redirigé vers la page de connexion (`http://votre-domaine/wp-login.php`).
2. Connectez-vous avec l'identifiant et le mot de passe créés lors de l'installation.
3. Si un mot de passe a été généré automatiquement, connectez-vous et rendez-vous dans **Profil** pour le modifier.

---

# Erreur "the requested URL /index.php was not found"

Si quand vous avez publié une page et vous voulez y accéder vous avez cette erreur:

![Capture d'écran 2025-01-08 084637](https://github.com/user-attachments/assets/388fc6dd-3058-42dc-b1e3-8120378f632d)

C'est car le fichier "index.php" est dans le mauvais dossier. Vous pouvez utiliser un serveur via SSH comme FileZilla pour le trouver plus facilement. Généralement, le fichier est dans /var/www/html . Donc s'il n'y est pas, il est sûrement dans les dossiers près de celui-là.

Par exemple, dans notre cas, on a trouvé le fichier index.php dans le dossier /var/www/wp-content . Ceci ne fonctionnera pas car il se trouve dans un dossier de WordPress alors qu'il devait être dans le répertoire racine de l'installation de WordPress.

On a donc éxécuté la commande suivante, qui déplacera le fichier index.php depuis /var/www/wp-content à /var/www/ qui est donc le répertoire racine.

`sudo mv /var/www/wp-content/index.php /var/www/`


_Fait par Yaiza Louzan_









