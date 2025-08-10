![Capture Mr Robot](./Capture.PNG)

# TryHackMe - Mr. Robot CTF

## Introduction
Ce dépôt documente toutes les étapes et scripts pour réussir le challenge Mr. Robot sur TryHackMe. Vous trouverez ici un script d'automatisation, les erreurs rencontrées et des astuces pour chaque phase.

## Prérequis
- Linux/WSL/Windows
- Outils : nmap, gobuster, hydra, socat, curl
- Wordlist : fsocity.dic (fournie par le challenge)

## Étapes principales
1. **Scan Nmap**
   - Identifier les ports ouverts (22, 80, 443)
2. **Enumération Web**
   - Utiliser gobuster pour trouver des répertoires cachés
   - Télécharger fsocity.dic et les clés
3. **Nettoyage de la wordlist**
   - Supprimer les doublons : `sort fsocity.dic | uniq > fsocity_unique.dic`
4. **Bruteforce WordPress**
   - Utiliser hydra pour trouver le mot de passe de l'utilisateur (robot, elliot)
5. **Tunnel socat**
   - Accéder au site via le navigateur Windows : `socat TCP-LISTEN:8080,fork TCP:<IP_CIBLE>:80`
6. **Exploitation WordPress**
   - Obtenir un shell, rechercher les clés, élévation de privilèges

## Script d'automatisation
Voir le fichier `scrypt.sh` pour automatiser les étapes principales.

## Erreurs rencontrées
- Hydra : "too many connection errors" → vérifier le tunnel socat et le port
- Wordlist trop longue → nettoyer avec `sort | uniq`
- SSH inaccessible → chercher la clé privée ou le mot de passe dans les fichiers
- 405 Method Not Allowed → vérifier l'URL et la méthode HTTP

## Astuces
- Toujours nettoyer les wordlists pour accélérer le bruteforce
- Vérifier les utilisateurs dans les articles, commentaires, et URLs `/author/`
- Adapter le paramètre de succès Hydra selon la réponse WordPress

## Ressources
- [TryHackMe - Mr Robot](https://tryhackme.com/room/mrrobot)
- [Hydra](https://github.com/vanhauser-thc/thc-hydra)
- [Gobuster](https://github.com/OJ/gobuster)
- [PayloadsAllTheThings](https://github.com/swisskyrepo/PayloadsAllTheThings)

---
Auteur : miicha333l
