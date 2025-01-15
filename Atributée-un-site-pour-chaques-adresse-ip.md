# **Configuration Apache pour 3 Sites : WPE, PNT et AMI**

## **1. Configuration des fichiers Virtual Hosts**
Nous utiliserons la configuration fournie pour les fichiers `.conf`. Chaque site aura son propre fichier de configuration basé sur son IP distincte. 

### **Fichiers de configuration des Virtual Hosts**

#### **1.1. Fichier pour WPE (`/etc/apache2/sites-available/wpe.conf`)**
```apache
<VirtualHost 192.168.152.15:80>
    ServerAdmin webmaster@localhost
    ServerName wpe.example.com
    DocumentRoot /var/www/wpe

    # Configuration des permissions d'accès
    <Directory />
        Options FollowSymLinks
        AllowOverride None
        Order deny,allow
        Deny from all
        Allow from 0.0.0.0/0
    </Directory>

    <Directory /var/www/wpe>
        Options Indexes FollowSymLinks MultiViews
        AllowOverride None
        Order allow,deny
        Allow from all
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/wpe_error.log
    CustomLog ${APACHE_LOG_DIR}/wpe_access.log combined
</VirtualHost>
```

## **2. Configurer les dossiers des sites**
1. **Créer les répertoires pour chaque site :**
   ```bash
   sudo mkdir -p /var/www/wpe /var/www/pnt /var/www/ami
   ```

2. **Donnez les permissions nécessaires :**
   ```bash
   sudo chown -R www-data:www-data /var/www/wpe /var/www/pnt /var/www/ami
   sudo chmod -R 755 /var/www
   ```

3. **Copier WordPress dans chaque dossier :**
   Téléchargez et décompressez WordPress, puis copiez les fichiers dans les répertoires des sites :
   ```bash
   wget https://wordpress.org/latest.tar.gz
   tar -xzvf latest.tar.gz

   sudo cp -R wordpress/* /var/www/wpe/
   sudo cp -R wordpress/* /var/www/pnt/
   sudo cp -R wordpress/* /var/www/ami/
   ```

4. **Configurer le fichier `wp-config.php` pour chaque site :**
   - Faites une copie du fichier `wp-config-sample.php` dans chaque répertoire et renommez-le en `wp-config.php`.
   - Modifiez les informations de connexion à la base de données pour chaque site.

---

## **3. Activer les sites dans Apache**
1. **Activer les Virtual Hosts :**
   ```bash
   sudo a2ensite wpe.conf
   sudo a2ensite pnt.conf
   sudo a2ensite ami.conf
   ```

2. **Redémarrer Apache :**
   ```bash
   sudo systemctl reload apache2
   ```

3. **Vérifier les fichiers Virtual Hosts :**
   Vous pouvez vérifier la syntaxe des fichiers de configuration Apache avant de redémarrer :
   ```bash
   sudo apache2ctl configtest
   ```

---

## **4. Configurer les IPs supplémentaires sur la carte réseau**
1. **Éditer le fichier `/etc/network/interfaces` :**
   Ajoutez les configurations pour les adresses IP secondaires :
   ```bash
   auto eth0:1
   iface eth0:1 inet static
       address 192.168.152.15
       netmask 255.255.255.0

   auto eth0:2
   iface eth0:2 inet static
       address 192.168.152.16
       netmask 255.255.255.0

   auto eth0:3
   iface eth0:3 inet static
       address 192.168.152.17
       netmask 255.255.255.0
   ```

2. **Redémarrez le réseau :**
   ```bash
   sudo systemctl restart networking
   ```

3. **Vérifiez que les IPs sont bien configurées :**
   ```bash
   ip a
   ```

---

## **5. Installation de WordPress pour chaque site**
1. **Accédez aux sites via leur adresse IP dans le navigateur :**
   - **WPE** : `http://192.168.152.15`
   - **PNT** : `http://192.168.152.16`
   - **AMI** : `http://192.168.152.17`

2. **Suivez l'assistant d'installation WordPress :**
   - Définissez le titre du site.
   - Configurez un utilisateur administrateur et un mot de passe.
   - Complétez l'installation.

---

## **6. Résolution des problèmes**
- **Erreur de permissions :** Vérifiez que les dossiers des sites ont les bonnes permissions :
  ```bash
  sudo chown -R www-data:www-data /var/www/wpe /var/www/pnt /var/www/ami
  sudo chmod -R 755 /var/www
  ```

- **Erreur Apache :** Vérifiez les fichiers de logs pour identifier les problèmes :
  ```bash
  sudo tail -f /var/log/apache2/error.log
  ```

---

### **Conclusion**
Avec cette configuration, vous aurez trois sites WordPress distincts, hébergés sur des IP différentes avec une version de configuration Apache adaptée à votre environnement. 🎉