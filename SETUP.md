# Installation VirtualBox + Ubuntu LTS

## 📦 Prérequis

- VirtualBox téléchargé :  https://www.virtualbox.org/wiki/Downloads
- Ubuntu Server 24.04 LTS ISO téléchargée : https://ubuntu.com/download/server
- ~25 GB d'espace disque libre

## 🛠️ Étapes installation

### 1. Créer une nouvelle VM dans VirtualBox

1. Ouvrez **VirtualBox**
2. Cliquez **"New"** (ou `Ctrl+N`)
3. Remplissez : 
   - **Name** : `ubuntu-lab`
   - **Machine Folder** : garder défaut
   - **ISO Image** : sélectionner le fichier Ubuntu 24.04 LTS . iso téléchargé
   - **Type** : Linux
   - **Version** : Ubuntu (64-bit)
   - Cliquez **"Next"**

### 2. Allouer ressources

- **RAM** : 2048 MB (2 GB minimum, 4 GB recommandé)
- **CPU** : 2 cores (si vous en avez 4+)
- **Disque** : 20 GB (dynamique, ça grandit selon besoin)
- Cliquez **"Finish"**

### 3. Configurer réseau (important pour SSH plus tard)

1. Sélectionnez votre VM `ubuntu-lab` dans VirtualBox
2. **Settings** → **Network**
3. **Adapter 1** : NAT (par défaut, OK)
4. **Adapter 2** : Host-only Adapter (optionnel, pour accès facile via host)
5. OK

### 4. Démarrer et installer Ubuntu

1. Double-cliquez la VM ou cliquez **"Start"**
2. Suivez l'assistant d'installation Ubuntu (c'est graphique, simple) :
   - Langue : English (ou votre préférence)
   - Réseau : configuré auto
   - Disque : garder la suggestion (tout sur /dev/sda)
   - User : créer compte (ex: `ubuntu`, password: `password123`)
   - OpenSSH : **cochez "Install OpenSSH server"** ← important !
3. Installation :  ~5–10 min
4. Redémarrage automatique → **Ubuntu prêt ! **

### 5. Post-install :  setup de base

Une fois Ubuntu démarré, connectez-vous et exécutez :

```bash
# Mises à jour
sudo apt update
sudo apt upgrade -y

# Outils essentiels
sudo apt install -y \
  git \
  curl \
  wget \
  vim \
  htop \
  net-tools \
  openssh-client \
  build-essential \
  python3 \
  python3-pip \
  tmux

# Optionnel :  éditeur VS Code
sudo snap install code --classic

# Vérifier SSH
sudo systemctl status ssh
```

### 6. Accès SSH depuis votre host (recommandé)

**Depuis votre VM Ubuntu**, exécutez : 
```bash
hostname -I
# Note l'IP (ex: 192.168.1.100)
```

**Depuis votre machine host**, ouvrez un terminal et connectez-vous : 
```bash
ssh ubuntu@<IP-VM>
# Enter password
```

**Ou sans password (clé SSH)** :
```bash
# Host :  générer clé
ssh-keygen -t ed25519 -f ~/.ssh/ubuntu-lab

# Host : copier clé publique
ssh-copy-id -i ~/.ssh/ubuntu-lab. pub ubuntu@<IP-VM>

# Host : connexion facile
ssh -i ~/.ssh/ubuntu-lab ubuntu@<IP-VM>
```

### 7. Snapshot de sécurité

C'est important pour pouvoir revenir en arrière pendant les labs. 

1. Sélectionnez la VM dans VirtualBox
2. **Machine** → **Take Snapshot**
3. Nommez-la :  `fresh-install`
4. OK

Maintenant vous pouvez faire des labs sans peur.  Si vous cassez quelque chose :  **Machine** → **Restore Snapshot** → `fresh-install`.

---

## ✅ Checklist final

- [ ] VM `ubuntu-lab` créée et lancée
- [ ] Ubuntu 24.04 LTS installé
- [ ] SSH server actif
- [ ] Accès SSH fonctionnel depuis host
- [ ] Snapshot `fresh-install` créé
- [ ] Outils basics installés (git, curl, python3, etc.)

Vous êtes prêt·e pour **Semaine 1** ! 🚀

---

**Conseil** : Une fois que tout fonctionne, vous pouvez ajouter une **Adapter 2 Host-only** pour une IP fixe facile d'accès. 