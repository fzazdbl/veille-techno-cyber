# Ransomware en 2026 : tendances et evolution des menaces

**Date** : Mai 2026
**Source** : CERT-FR, ANSSI, The Hacker News
**Auteur** : Mohamed Chahid Echattioui

---

## Contexte

Les attaques par ransomware continuent d'evoluer en 2026. Les groupes cybercriminels adoptent des strategies de plus en plus sophistiquees, ciblant les infrastructures critiques, les collectivites territoriales et les PME.

## Tendances observees

### 1. Ransomware-as-a-Service (RaaS)
Le modele RaaS se generalise. Des groupes comme LockBit, BlackCat (ALPHV) et leurs successeurs proposent des kits d'attaque complets a des affilies, democratisant l'acces au ransomware.

### 2. Double et triple extorsion
Au-dela du chiffrement des donnees, les attaquants :
- Exfiltrent les donnees avant chiffrement (double extorsion)
- Menacent les clients/partenaires de la victime (triple extorsion)
- Lancent des attaques DDoS pour augmenter la pression

### 3. Ciblage des sauvegardes
Les attaquants ciblent systematiquement les systemes de sauvegarde (Veeam, Acronis) et les snapshots VSS avant de lancer le chiffrement, rendant la restauration impossible.

### 4. Exploitation des vulnerabilites zero-day
L'exploitation de failles zero-day dans les VPN (Fortinet, Cisco), les solutions RMM et les hyperviseurs (VMware ESXi) reste un vecteur d'acces initial majeur.

## Recommandations ANSSI

- Segmenter le reseau (VLANs, micro-segmentation)
- Sauvegardes 3-2-1 avec au moins une copie hors-ligne
- MFA sur tous les acces distants
- Patch management rigoureux (< 72h pour les critiques)
- Plan de reponse a incident teste regulierement
- Formation et sensibilisation des utilisateurs

## Impact sur le BTS SIO SISR

En tant que futurs techniciens, la protection contre les ransomwares fait partie de nos competences cles :
- **SI2** : Administration securisee des systemes
- **SI3** : Cybersecurite des services informatiques
- **SISR** : Securisation des infrastructures reseau

## Sources

- CERT-FR : https://www.cert.ssi.gouv.fr/
- ANSSI - Guide ransomware : https://www.ssi.gouv.fr/
- The Hacker News : https://thehackernews.com/