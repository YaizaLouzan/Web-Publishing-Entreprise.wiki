
---

## 1. Configuration Initiale de la Machine

### 2.1. Installation de Debian 7
1. **Démarrage de l'installation** :
   - Démarrer à partir du support d'installation (CD/DVD ou USB).
   - Sélectionner l'option "Installer" ou "Installation graphique".

2. **Configuration réseau** :
   - Pendant l'installation, la machine obtient une adresse IP via **DHCP** par défaut.
   - Le réseau est configuré automatiquement, mais nous ajusterons ces paramètres après l'installation.

3. **Nom de la machine (hostname)** :
   - Nom attribué : **SRV-WEB**.

4. **Création de l'utilisateur** :
   - Nom d'utilisateur : **user**.
   - Mot de passe défini lors de l'installation.

5. **Sélection des services** :
   - Choisir d'installer un **serveur web(apache2)**, le service **SSH**, et une **base de données(postgresql)** proposée par l'installation.

6. **Finalisation** :
   - Compléter l'installation et redémarrer la machine.

---

## 3. Configuration des Paramètres Réseau
Après l'installation, nous allons modifier la configuration réseau pour attribuer une adresse IP statique ( 192.168.1.10).

---

## 4. Configuration des Services

### 4.1. Serveur Web
1. Pendant l'installation, le **serveur Apache** a été installé automatiquement.
2. Pour vérifier l'installation :
   - Lancer le navigateur et accéder à l'adresse IP : `http://192.168.1.100`.
   - La page par défaut "It works!" doit s'afficher.

3. Redémarrer Apache si nécessaire :
   ```bash
   sudo service apache2 restart
   ```


### 4.3. Base de données
1. La base de données installée par défaut est **postgresql** 

---

## 5. Vérifications 

1. **Services actifs** :
   - Apache : `sudo service apache2 status`
   - SSH : testée la connection avec un client ssh ou sftp
