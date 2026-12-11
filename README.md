# 🖥️ Lab Windows Server – Active Directory, DNS, DHCP & partages sécurisés

> Lab réalisé dans le cadre de ma formation Administratrice Systèmes & Réseaux.
> Objectif : monter une infrastructure Windows Server **centralisée et redondante**, de A à Z.

![Arborescence des partages](captures/00-schema.png)
*📸 Schéma de l'arborescence du volume Z: et des droits d'accès*


---

## 🎯 Qu'est-ce qu'Active Directory (AD DS) et pourquoi c'est utile en entreprise ?

Sans AD, chaque PC gère ses propres comptes : c'est comme si chaque bureau d'une entreprise avait sa propre clé.
Avec AD, j'ai **un seul trousseau central** : un compte, des droits, des règles, gérés depuis un seul endroit, le contrôleur de domaine (DC).

Concrètement, l'AD permet de :
- **Centraliser** les comptes utilisateurs et ordinateurs
- **Organiser** l'entreprise (services, équipes) avec des OU
- **Donner des droits** par groupe plutôt qu'une personne à la fois
- **Appliquer des règles** automatiquement avec les GPO

---

## 🧱 Mon infrastructure

| Machine | Rôle | IP |
|---|---|---|
| DC-01 | Contrôleur de domaine + DNS + DHCP + partages (RAID 1) | `192.168.11.240` (fixe) |
| DC-02 | Contrôleur de domaine + DNS + DHCP | `192.168.11.241` (fixe) |
| PC-001 | Poste Windows 10 Pro joint au domaine | `192.168.11.115` (DHCP) |

**Domaine :** `form-linda.loc` · **Réseau :** `192.168.11.0/24` · **Virtualisation :** VMware Workstation

💡 J'ai 2 DC pour que les services restent disponibles : si un DC tombe, l'autre prend le relais. C'est le principe de la **redondance**.

---

## 🛠️ Ce que j'ai fait

### 1. Active Directory
- Installation du rôle AD DS et **promotion de DC-01** : création de la forêt `form-linda.loc`
- **Ajout de DC-02** comme second contrôleur dans le domaine existant
- Création de l'**OU LYON** avec 6 utilisateurs et 2 groupes : **RH** et **Directeur**

![DC-01 et ses rôles](captures/01-dc01.png)
*📸 DC-01 dans le domaine form-linda.loc, avec les rôles AD DS, DHCP et DNS installés (menu de gauche)*

![OU LYON](captures/02-ou-lyon.png)
*📸 L'OU LYON avec les 6 utilisateurs et les groupes RH et Directeur*


### 2. DNS
- Zone de recherche **directe** (nom → IP) et zone **inversée** (IP → nom), intégrées à l'AD

![Zone DNS directe](captures/03-dns.png)
*📸 Zone DNS directe : les 2 contrôleurs de domaine et PC-001 sont enregistrés*


### 3. DHCP avec basculement
- Étendue `192.168.11.0/24` avec exclusions (les adresses des serveurs ne sont pas distribuées)
- Options : passerelle, 2 serveurs DNS, nom de domaine
- **Basculement entre DC-01 et DC-02** en équilibrage de charge 50/50 : les 2 serveurs distribuent les adresses

![Options DHCP](captures/04-dhcp-options.png)
*📸 Options de l'étendue DHCP : passerelle (003), serveurs DNS (006) et nom de domaine (015)*

![Étendue présente sur DC-02](captures/05-dhcp-dc02.png)
*📸 La même étendue est présente sur DC-02 grâce au basculement DHCP*


### 4. Stockage en RAID 1
- 2 disques de 100 Go en **miroir** : chaque fichier est écrit sur les 2 disques. Si un disque lâche, les données sont toujours là.
- Volume `DATA (Z:)` en NTFS

![RAID 1](captures/06-raid.png)
*📸 Gestion des disques : les disques 1 et 2 forment le volume en miroir DATA (Z:)*


### 5. Partages sécurisés 🔐
Chaque groupe n'accède **qu'à ce dont il a besoin** (principe du **moindre privilège**) :

| Dossier | RH | Directeur | Administrateurs |
|---|---|---|---|
| Fiches de paie | Modification | ❌ Aucun accès | Contrôle total |
| Projet 2026 | ❌ Aucun accès | Modification | Contrôle total |

J'ai retiré le groupe « Utilisateurs » par défaut : aucun autre salarié ne peut ouvrir ces dossiers.

![Droits NTFS Fiches de paie](captures/07-ntfs-paie.png)
*📸 Onglet Sécurité de « Fiches de paie » : seuls Système, RH et Administrateurs ont accès*

![Droits NTFS Projet 2026](captures/08-ntfs-projet.png)
*📸 Onglet Sécurité de « Projet 2026 » : seuls Système, Directeur et Administrateurs ont accès*


### 6. GPO lecteur mappé
Les dossiers partagés apparaissent automatiquement en lecteurs réseau à l'ouverture de session : P: pour « Fiches de paie » et R: pour « Projet 2026 ».

![GPO lecteur mappé](captures/09-gpo.png)
*📸 Paramètres de la GPO : le lecteur R: pointe vers `\\DC-01\Projet 2026`*


### 7. Poste client
PC-001 reçoit son adresse par DHCP, utilise les 2 DNS et une utilisatrice du domaine (a.diallo) est connectée : **toute l'infrastructure fonctionne**.

![ipconfig PC-001](captures/10-client.png)
*📸 ipconfig /all sur PC-001 : adresse reçue par DHCP, 2 serveurs DNS, session de a.diallo (utilisatrice du domaine)*


---

## 🐞 Le problème que j'ai rencontré (et comment je l'ai résolu)

**Symptôme :** connectée sur PC-001 avec le compte d'Aïcha Diallo (groupe RH), je n'arrivais pas à ouvrir son dossier « Fiches de paie ».

**Ma démarche, couche par couche :**
1. `ping DC-01` → la machine répond, le réseau fonctionne ✅
2. `ipconfig /all` → le client utilise bien le DNS du domaine ✅
3. `nslookup form-linda.loc` → le nom est bien résolu ✅
4. Vérification du chemin → **erreur trouvée** : je tapais le mauvais chemin réseau ❌

**Cause :** ma configuration était bonne, c'est le chemin UNC (Universal Naming Convention : l'adresse d'un dossier partagé sur le réseau, au format `\\serveur\partage`) que je tapais qui était faux. 🤯
Le bon chemin : `\\DC-01\Fiches de paie` (et non le chemin local `Z:\Fiches de paie`, qui n'existe que sur le serveur).

**Solution durable :** une **GPO de lecteur mappé** avec le bon chemin, pour ne plus risquer de se tromper 10 fois comme moi 🫨
Les utilisateurs n'ont plus besoin de le taper : le lecteur apparaît tout seul. 🪄

**Ce que j'en retiens :**
- Toujours vérifier du plus simple au plus complexe quand un problème se présente
- Automatiser ce qui peut provoquer une erreur humaine : moins de tickets au support du type « je ne trouve pas mon dossier » 😅

---

## 🔍 Limites et améliorations possibles

- **GPO à cibler par groupe** : ma GPO s'applique à tout le domaine, donc chaque utilisateur voit les 2 lecteurs. Exemple : Aïcha Diallo (RH) voyait P: Fiches de paie **et** R: Projet 2026. Les droits NTFS ont bien fait leur travail : en ouvrant R:, l'accès lui était refusé. L'idéal reste que chacun ne voie que son propre lecteur (P: pour les RH, R: pour les directeurs). Prochaine étape : le ciblage par groupe dans la GPO.
- **Partages sur un DC** : si DC-01 tombe, l'authentification continue grâce à DC-02, mais les fichiers ne sont plus accessibles.
  → En entreprise, on placerait les fichiers sur un serveur dédié, voire avec DFS (Distributed File System : regroupe les partages de plusieurs serveurs sous une seule adresse et les recopie d'un serveur à l'autre, pour qu'un dossier reste accessible même si un serveur tombe).
- **Le RAID n'est pas une sauvegarde** : il protège d'une panne de disque, pas d'une suppression ou d'un ransomware.
  → En entreprise : un serveur de fichiers dédié en RAID 6 ou RAID 10, **plus** des sauvegardes selon la règle **3-2-1** (3 copies, sur 2 supports différents, dont 1 hors site ou hors ligne), recommandée par l'ANSSI et la CNIL.
- Maintenant que je sais installer en interface graphique, la prochaine installation sera en ligne de commande (PowerShell) 💪🏽

---

## 🧰 Compétences mobilisées

`Windows Server` · `Active Directory` · `DNS` · `DHCP (basculement)` · `RAID 1` · `Droits NTFS` · `GPO` · `Moindre privilège` · `Haute disponibilité` · `Dépannage réseau`
