# Semaine 4 : Stockage, LVM et Sauvegarde

## 🎯 Objectifs
- Comprendre partitions et montage
- Mettre en place LVM
- Créer script de sauvegarde

## 📖 Concepts clés
### Disques
- `/dev/sdX` : disques
- `fdisk/parted` : partitionnement
- `mkfs` : créer filesystem
- `mount/umount` : monter/démonter

### LVM
- PV (Physical Volume), VG (Volume Group), LV (Logical Volume)
- Avantage : redimensionner volumes facilement

### Sauvegarde
- RTO (Recovery Time Objective)
- RPO (Recovery Point Objective)
- rsync : copie incrémentale

## 📝 Exercices (45–60 min)
[Voir exercices.md]

## ✅ Checklist
- [ ] Exercice 1 : Disque virtuel ajouté et monté
- [ ] Exercice 2 : Script backup avec rsync
- [ ] Exercice 3 : Restauration testée