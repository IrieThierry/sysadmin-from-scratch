# Semaine 1 :  Exercices détaillés

## Exercice 1 : Navigation et manipulation fichiers (15 min)

### Étapes

1. **Ouvrez terminal** dans VirtualBox ubuntu-lab
   ```bash
   Ctrl+Alt+T  (ou menu → Terminal)
   ```

2. **Vérifiez votre position**
   ```bash
   pwd
   # Résultat attendu : /home/ubuntu
   ```

3. **Créez structure de dossiers**
   ```bash
   mkdir -p ~/sysadmin-labs/week-01
   cd ~/sysadmin-labs/week-01
   pwd
   # Résultat : /home/ubuntu/sysadmin-labs/week-01
   ```

4. **Créez et éditez fichiers**
   ```bash
   # Méthode 1 : echo
   echo "Ceci est la ligne 1" > test.txt
   cat test.txt
   
   # Méthode 2 : ajouter (append)
   echo "Ceci est la ligne 2" >> test.txt
   cat test.txt
   # Résultat attendu : 
   # Ceci est la ligne 1
   # Ceci est la ligne 2
   ```

5. **Manipulez fichiers**
   ```bash
   # Lister avec détails
   ls -la
   # Résultat :  test.txt avec taille et date
   
   # Copier
   cp test.txt test-copy.txt
   ls -la
   
   # Renommer
   mv test-copy.txt test-old.txt
   ls -la
   
   # Supprimer
   rm test-old.txt
   ls -la
   ```

### Validation

✅ **Critères** :
- [ ] Dossier créé :  `ls -la ~/sysadmin-labs/week-01`
- [ ] Fichier avec 2 lignes : `cat test.txt` affiche 2 lignes
- [ ] Copie fonctionnée : fichier renommé avec succès
- [ ] Suppression fonctionnée : fichier disparu après rm

---

## Exercice 2 :  Permissions et scripts exécutables (15 min)

### Étapes

1. **Créez un script bash**
   ```bash
   cd ~/sysadmin-labs/week-01
   
   # Utilisez heredoc pour créer le script
   cat > hello.sh << 'EOF'
   #!/bin/bash
   # Mon premier script
   echo "Bonjour $(whoami) !"
   echo "Je suis sur $(hostname)"
   echo "Date :  $(date)"
   EOF
   ```

2. **Vérifiez permissions initiales**
   ```bash
   ls -la hello.sh
   # Résultat : -rw-r--r-- (PAS d'exécution)
   
   # Essayez d'exécuter
   ./hello.sh
   # Erreur attendue : ./hello.sh: Permission denied
   ```

3. **Rendez exécutable**
   ```bash
   chmod +x hello.sh
   # Ou numérique : chmod 755 hello.sh
   
   ls -la hello.sh
   # Résultat : -rwxr-xr-x (maintenant exécutable)
   ```

4. **Exécutez**
   ```bash
   ./hello.sh
   # Résultat attendu : 
   # Bonjour ubuntu !
   # Je suis sur ubuntu-lab
   # Date :  Mon Jan 12 10:30:45 UTC 2026
   ```

5. **Testez différentes permissions**
   ```bash
   # Très restrictif :  propriétaire seul
   chmod 700 hello.sh
   ls -la hello.sh
   # Résultat :  -rwx------ 
   
   # Partage avec groupe
   chmod 750 hello.sh
   ls -la hello.sh
   # Résultat : -rwxr-x---
   
   # Standard (lecture public, exécution groupe+autres)
   chmod 755 hello.sh
   ls -la hello.sh
   # Résultat : -rwxr-xr-x
   ```

### Validation

✅ **Critères** :
- [ ] Script créé avec `#!/bin/bash`
- [ ] Exécution refusée avant chmod
- [ ] Exécution réussie après chmod +x
- [ ] Affichage correct :  username, hostname, date

---

## Exercice 3 : Utilisateurs, groupes et partage (15 min)

### Étapes

1. **Créez 2 utilisateurs**
   ```bash
   # Connecté en tant que ubuntu (compte actuel)
   sudo adduser --gecos "Alice Test" alice
   # Entrez mot de passe :  alice123
   # Confirmez et acceptez les valeurs par défaut
   
   sudo adduser --gecos "Bob Test" bob
   # Entrez mot de passe : bob123
   ```

2. **Vérifiez création**
   ```bash
   cat /etc/passwd | grep -E "alice|bob"
   # Résultat : 
   # alice:x:1001:1001:Alice Test,,,:/home/alice:/bin/bash
   # bob:x: 1002:1002:Bob Test,,,:/home/bob:/bin/bash
   
   # Vérifiez dossiers home créés
   ls -la /home/ | grep -E "alice|bob"
   ```

3. **Créez un groupe de partage**
   ```bash
   sudo groupadd project-team
   
   # Vérifiez
   cat /etc/group | grep project-team
   # Résultat : project-team:x: 1003:
   ```

4. **Ajoutez utilisateurs au groupe**
   ```bash
   sudo usermod -aG project-team alice
   sudo usermod -aG project-team bob
   
   # Vérifiez
   cat /etc/group | grep project-team
   # Résultat : project-team:x:1003:alice,bob
   
   # Alternative : see groups d'alice
   groups alice
   # Résultat : alice :  alice project-team
   ```

5. **Créez un dossier partagé**
   ```bash
   sudo mkdir -p /opt/shared
   
   # Définissez propriétaire = ubuntu, groupe = project-team
   sudo chown ubuntu:project-team /opt/shared
   
   # Permissions :  propriétaire (rw), groupe (rw), autres (rien)
   sudo chmod 770 /opt/shared
   
   # Vérifiez
   ls -ld /opt/shared
   # Résultat : drwxrwx--- 2 ubuntu project-team ...
   ```

6. **Testez accès**
   ```bash
   # Créez fichier test
   echo "Test partage" | sudo tee /opt/shared/shared. txt
   sudo chmod 660 /opt/shared/shared. txt
   
   # Vérifiez permissions
   ls -la /opt/shared/shared.txt
   # Résultat :  -rw-rw---- ubuntu project-team ... 
   
   # Testez que alice peut lire
   sudo -u alice cat /opt/shared/shared.txt
   # Résultat :  Test partage
   ```

### Validation

✅ **Critères** :
- [ ] 2 utilisateurs (alice, bob) avec dossiers home
- [ ] Groupe `project-team` avec alice et bob
- [ ] Dossier `/opt/shared` avec permissions 770
- [ ] Fichier dans dossier accessible par groupe

---

## 📋 Résumé commandes clés

| Commande | Effet |
|----------|-------|
| `ls -la` | Lister fichiers + permissions |
| `chmod 755 file` | Modifier permissions (numérique) |
| `chmod +x file` | Rendre exécutable |
| `chown user:group file` | Changer propriétaire: groupe |
| `adduser username` | Créer utilisateur |
| `groupadd groupname` | Créer groupe |
| `usermod -aG group user` | Ajouter user à group |

---

## ⏱️ Timing

- Exercice 1 : 10–15 min
- Exercice 2 : 10–15 min
- Exercice 3 : 15–20 min
- **Total : 45–50 min** (parfait pour 1h/semaine avec 10 min pause)

---

**Quand vous avez terminé tous les exercices :**
1. Créez un fichier `week-01/DONE.txt` avec : 
   ```
   Semaine 1 :  COMPLÉTÉE
   Date : 2026-01-12
   Exercices validés : ✅ 1, ✅ 2, ✅ 3
   ```

2. Commitez : 
   ```bash
   cd ~/sysadmin-labs
   git add . 
   git commit -m "Week 1 exercises completed"
   git push
   ```