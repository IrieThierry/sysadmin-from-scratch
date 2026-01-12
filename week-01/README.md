# Semaine 1 : Shell, Fichiers et Permissions

## 🎯 Objectifs

À la fin de cette semaine, vous saurez :
- Naviguer dans le système de fichiers (ls, cd, pwd)
- Manipuler fichiers et dossiers (cp, mv, rm, mkdir)
- Comprendre et modifier les permissions (chmod, chown)
- Gérer utilisateurs et groupes (adduser, usermod)
- Créer un premier script bash pour sauvegarde

## 📖 Concepts clés

### Structure du système de fichiers Linux

```
/
├── /bin         → commandes essentielles (bash, ls, etc.)
├── /etc         → fichiers de configuration
├── /home        → dossiers utilisateurs
├── /root        → dossier root
├── /var         → données variables (logs, cache)
├── /tmp         → fichiers temporaires
└── /usr         → programmes et librairies
```

### Permissions (chmod)

```
-rw-r--r--  1  ubuntu  ubuntu  1234  Jan 12 10:30  file.txt
│││││││││
│││││││││
││││││││└─ others:  read
│││││││└── others: write
││││││└─── others: execute
│││││└──── group: read
││││└───── group: write
│││└────── group: execute
││└─────── owner: read
│└──────── owner: write
└───────── owner: execute

Représentation numérique :
r (read)    = 4
w (write)   = 2
x (execute) = 1

chmod 644 file.txt  → owner:  rw- (6), group: r-- (4), others: r-- (4)
chmod 755 file.txt  → owner: rwx (7), group: r-x (5), others: r-x (5)
chmod 700 file.txt  → owner: rwx (7), group: --- (0), others: --- (0)
```

## 📝 Exercices (45–60 min)

### Exercice 1 : Navigation et fichiers (15 min)

```bash
# 1. Ouvrez un terminal dans votre VM Ubuntu

# 2. Naviguez
pwd                          # Où êtes-vous ?
cd /home                     # Allez à /home
ls -la                       # Listez (incluant fichiers cachés)
cd ~                         # Allez à votre dossier home
pwd

# 3. Créez une structure de dossiers pour vos exercices
mkdir -p sysadmin-labs/week-01
cd sysadmin-labs/week-01
pwd

# 4. Créez des fichiers
echo "Ceci est un test" > test.txt
cat test.txt
echo "Ligne 2" >> test.txt
cat test.txt

# 5. Copiez et déplacez
cp test.txt test-backup.txt
ls -la
mv test-backup.txt test.bak
ls -la

# 6. Supprimez
rm test.bak
ls -la
```

**Critère d'acceptation** : 
- [ ] Dossier `~/sysadmin-labs/week-01` créé
- [ ] Fichier `test.txt` avec 2 lignes
- [ ] Fichier renommé en `.bak`
- [ ] Fichier `.bak` supprimé

---

### Exercice 2 : Permissions (15 min)

```bash
# Depuis votre dossier week-01

# 1. Créez un script bash simple
cat > hello.sh << 'EOF'
#!/bin/bash
echo "Bonjour $(whoami) !"
echo "Je suis sur $(hostname)"
EOF

# 2. Vérifiez permissions
ls -la hello.sh
# Résultat :  -rw-r--r-- (propriétaire peut lire/écrire, groupe et autres lisent seul)

# 3. Rendez-le exécutable
chmod +x hello.sh
ls -la hello.sh
# Résultat : -rwxr-xr-x (propriétaire peut exécuter)

# 4. Exécutez
./hello.sh
# Résultat : Bonjour ubuntu ! 
#            Je suis sur ubuntu-lab

# 5. Testez permissions restrictives
chmod 700 hello.sh
ls -la hello.sh
# Résultat : -rwx------ (seul propriétaire peut lire/exécuter)

# 6. Remettez en 755 (standard)
chmod 755 hello.sh
ls -la hello.sh
```

**Critère d'acceptation** :
- [ ] Script `hello.sh` créé
- [ ] Script exécutable (permission `x`)
- [ ] Exécution réussie :  `./hello.sh` affiche message
- [ ] Permissions testées et comprises

---

### Exercice 3 : Utilisateurs et groupes (15 min)

```bash
# ⚠️ Ces commandes nécessitent sudo
# Connectez-vous en tant qu'administrateur ou utilisez sudo

# 1. Créez 2 utilisateurs pour tester
sudo adduser --gecos "Alice Test" alice
# Entrez password :  alice123
# Confirmez et suivez assistant

sudo adduser --gecos "Bob Test" bob
# Entrez password : bob123

# 2. Vérifiez
cat /etc/passwd | grep -E "^(alice|bob):"
# Résultat : 
# alice:x:1001:1001:Alice Test,,,:/home/alice:/bin/bash
# bob:x:1002:1002:Bob Test,,,:/home/bob:/bin/bash

# 3. Créez un groupe pour partage
sudo groupadd project-team

# 4. Ajoutez alice et bob au groupe
sudo usermod -aG project-team alice
sudo usermod -aG project-team bob

# 5. Vérifiez
getent group project-team
# Résultat : project-team: x:1003:alice,bob

# 6. Créez un dossier partagé
sudo mkdir -p /opt/shared
sudo chown -R ubuntu:project-team /opt/shared
sudo chmod 770 /opt/shared

# 7. Vérifiez accès
ls -ld /opt/shared
# Résultat : drwxrwx--- 2 ubuntu project-team ... 
```

**Critère d'acceptation** :
- [ ] 2 utilisateurs créés (alice, bob)
- [ ] Groupe `project-team` créé
- [ ] Utilisateurs ajoutés au groupe
- [ ] Dossier `/opt/shared` avec permissions 770
- [ ] Comprenez :  propriétaire + groupe peuvent lire/écrire, autres non

---

## 🎓 Notes et résumé

Sauvegardez ces notes dans un fichier `week-01/notes.md` :

```markdown
# Notes Semaine 1

## Commandes essentielles

- `ls -la` : lister fichiers + permissions + propriétaires
- `cd /path` : changer de répertoire
- `pwd` : afficher répertoire courant
- `mkdir -p dir/subdir` : créer dossier (+ parents si besoin)
- `cp source dest` : copier fichier
- `mv old new` : déplacer/renommer
- `rm file` : supprimer fichier (attention !)
- `rm -rf dir` : supprimer dossier + contenu (ATTENTION!! !)

## Permissions (rappel)

| Valeur | Lettres | Sens |
|--------|---------|------|
| 4 | r | read (lire) |
| 2 | w | write (écrire) |
| 1 | x | execute (exécuter) |

`chmod 755 file.sh` = propriétaire rwx, groupe r-x, autres r-x
`chmod 644 file.txt` = propriétaire rw-, groupe r--, autres r--
`chmod 700 secret. sh` = seul propriétaire rwx

## Utilisateurs

- `adduser username` : créer utilisateur
- `usermod -aG group username` : ajouter utilisateur à groupe
- `groupadd groupname` : créer groupe
- `/etc/passwd` : fichier contenant utilisateurs
- `/etc/group` : fichier contenant groupes

## À retenir

- Les **permissions** protègent les fichiers (qui peut faire quoi ?)
- Les **groupes** permettent de partager accès facilement
- **Never run `rm -rf /`** 😱
```

---

## ✅ Checklist semaine 1

- [ ] Exercice 1 complété (navigation, fichiers)
- [ ] Exercice 2 complété (permissions, scripts exécutables)
- [ ] Exercice 3 complété (utilisateurs, groupes)
- [ ] Notes sauvegardées en `week-01/notes.md`
- [ ] Changements commitées sur Git :  `git add . && git commit -m "Week 1 complete"`

---

**Félicitations !  Vous avez terminé Semaine 1 !  🎉**

Passez à **Semaine 2** quand vous êtes prêt·e. 