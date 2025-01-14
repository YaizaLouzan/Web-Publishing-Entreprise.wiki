# Introduction
Cette documentation fournit des instructions pour assurer la maintenance des services et systèmes configurés sous Debian 7, y compris Apache, MySQL, et WordPress. Elle est destinée aux administrateurs systèmes et techniciens responsables de maintenir ces services en bon état de fonctionnement.
# Présentation du Système
## Hyperviseur Proxmox
* Version de Proxmox : 8.2.2
* Ressources:
   - CPU: 4
   - RAM: 31.20 GiB
   - Disque : 93.93 GiB
## Machine Virtuelle Debian 7 
* Nom de la VM: SRV-Deb7-1
* Ressources attribuées:
   - CPU: 2
   - RAM : 4GiB
### Services Installés
- Serveur Web: Apache 2.0.50
- Base de Données : MySQL 5.5.27
- PHP: Version 5.3.18
- Application: WordPress
# Tâches régulières de maintenace
## 
1. CPU, RAM et disque
- Sur Proxmox vérifier les performances de la VM via l'interface graphique
- Identifier toute surcharge ou utilisation excessive des ressources
2. Planifiez des sauvegardes régulières via Proxmox
- Méthode: Snapshot ou sauvegardes complète
- Commande:
> vzdump <VMID> --dumpdir /var/lib/vz/dump
3. Vérifiez que les services critiques (Apache, MySQL, PostgreSQL, SSH) sont actifs.
## Maintenance Corrective 
### Problèmes au niveau Proxmox
- Redémarrage de la VM : Si la VM ne répond pas, redémarrez-la via Proxmox
- Problèmes de stockage : Vérifiez l'espace disponible sur le stockage Proxmox
> df -h
# Mise à jour du Système
## Sauvegarder la VM entière
> vzdump 100 --dumpdir /var/lib/vz/dump --mode snapshot
## Sauvegarde des données
- Utilisez tar ou rsync pour sauvegarder vos fichiers, configurations, et bases de données
> tar -czvf /backup/srv-web.tar.gz /var/www /etc/apache2 /etc/mysql pg_dumpall > /backup/mysql.sql
## Migration directe via apt-get:
- Sur Debian 7, vous devrez passer par les versions intermédiaires, car Debian ne supporte pas les sauts directs de versions majeures (par ex. Debian 7 → 8 → 9 → ... → 12).
- Commandes de mise à niveau :
> * apt-get update
> * apt-get upgrade
> * apt-get dist-upgrade
## Utiliser une version récente de Debian en réinstallant 
- Téléchargez l’ISO de la dernière version de Debian (Debian 12 actuellement).
- Installez Debian sur une nouvelle VM tout en réimportant vos données et configurations.
## Installation des services Mise à Jour
- Installer les version récentes des services
> apt-get install apache2 php mysql
- Reconfigurer les applications 
> cp /backup/apache2.conf /etc/apache2/ pg_restore -U mysql -d new_database /backup/mysql.sql
## Test et Validation
* Testez tous les services pour vous assurer qu’ils fonctionnent correctement :
* Apache : Accédez à votre site web via un navigateur.
* MySQL : Connectez-vous à la base de données.
* WordPress : Connectez-vous à l’interface d’administration



