## **Problème :**
Le message d'erreur suivant s'affiche lors de la tentative de connexion graphique :

![image](https://github.com/user-attachments/assets/7f84143e-6ecf-4940-9e70-3dd7a956b7c7)

---

## **Solution : Réinstaller GDM3 avec `apt-get` en mode dépannage**

### **1. Redémarrer en mode dépannage :**
1. Redémarrez votre ordinateur.
2. Lorsque le menu **GRUB** s'affiche, sélectionnez votre système d'exploitation et appuyez sur la touche **`e`** pour éditer les options de démarrage.

---

### **2. Accéder au shell root :**
Dans le mode dépannage, vous serez connecté automatiquement ou invité à entrer le mot de passe root. Cela vous permet d'accéder à un shell avec des privilèges élevés.

---

### **3. Réinstaller GDM3 :**
Pour réinstaller GDM3 et réparer les éventuels fichiers corrompus :

#### Mettre à jour les dépôts :
```bash
apt-get update
```

#### Réinstaller GDM3 :
```bash
apt-get install --reinstall gdm3 -y
```

### **4. Redémarrer le système :**
Redémarrez le système pour voir si le problème est résolu :
