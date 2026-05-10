# Zero Trust : le modele de securite qui remplace le perimetre

**Date** : Mai 2026
**Source** : NIST SP 800-207, Microsoft, ANSSI
**Auteur** : Mohamed Chahid Echattioui

---

## Qu'est-ce que le Zero Trust ?

Le Zero Trust est un modele de securite fonde sur un principe simple : **ne jamais faire confiance, toujours verifier**. Contrairement au modele traditionnel (chateau fort avec perimetre), le Zero Trust considere que toute requete peut etre malveillante, qu'elle vienne de l'interieur ou de l'exterieur du reseau.

## Les 3 piliers du Zero Trust

### 1. Verification explicite
Chaque acces est authentifie et autorise en fonction de multiples criteres :
- Identite de l'utilisateur (MFA)
- Etat de l'appareil (compliance, patch level)
- Localisation et comportement
- Sensibilite de la ressource

### 2. Moindre privilege
Chaque utilisateur ou service n'a acces qu'aux ressources strictement necessaires a sa mission. Les privileges sont :
- Limites dans le temps (Just-In-Time)
- Limites en portee (Just-Enough-Access)
- Revises regulierement

### 3. Presumer la compromission
Le reseau est concu en partant du principe qu'un attaquant est deja present :
- Micro-segmentation du reseau
- Chiffrement de bout en bout
- Monitoring continu et detection d'anomalies

## Lien avec le BTS SIO SISR

Le Zero Trust impacte directement nos competences :
- **Active Directory** : Conditional Access, tiering model
- **Reseaux** : Micro-segmentation, VLANs, firewalling
- **Systemes** : Durcissement, GPO, gestion des privileges

## Sources

- NIST SP 800-207 : https://csrc.nist.gov/publications/detail/sp/800-207/final
- Microsoft Zero Trust : https://www.microsoft.com/en-us/security/business/zero-trust
- ANSSI : https://www.ssi.gouv.fr/