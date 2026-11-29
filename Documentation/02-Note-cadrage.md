# Note de cadrage — Tableau de bord de pilotage technique et financier
**Client :** Assurances Lagune Ivoire SA *(entreprise fictive)*
**Destinataires :** M. Yao Kouassi, DAF ; copie : Mme Aïcha Traoré, DG
**Date :** 06/11/2026 · **Version :** 1.0 · **Statut :** validée le 07/11/2026

## 1. Contexte
Assurances Lagune Ivoire exerce en non-vie (Automobile, Santé, Incendie et risques divers, Transport), avec un réseau direct, d'agents généraux et de courtiers. Le suivi mensuel se fait sous Excel en rapprochant le logiciel technique et la comptabilité, en cinq jours environ. La dérive de la branche Santé en 2026 a été détectée tardivement. La CIMA renforce par ailleurs le contrôle des primes arriérées et de la couverture des engagements.

## 2. Objectif
Permettre au comité de direction de décider **chaque mois** :
- des **ajustements de tarification ou de souscription par branche**, à partir du ratio combiné et de la sinistralité ;
- des **relances d'encaissement par intermédiaire**, à partir des primes arriérées.

## 3. Parties prenantes

| Rôle | Personne | Usage |
|---|---|---|
| Sponsor et décideur | Mme Traoré, DG | Comité mensuel ; validation finale |
| Chef de projet client | M. Kouassi, DAF | Suivi hebdomadaire ; validation des jalons |
| Utilisateurs | Directeur technique, directeur commercial, contrôleur de gestion | Sinistralité, production, encaissements |
| Données | M. Bamba (SI), comptable principale | Extractions mensuelles |

## 4. Sources de données
- Grand livre CIMA, de janvier 2024 à octobre 2026 (Excel, mensuel).
- Primes émises par police (CSV, mensuel).
- Sinistres par dossier : survenance, déclaration, règlements, provisions (CSV, mensuel).

Contrôles prévus : rapprochement des primes techniques et comptables, cohérence des sinistres payés, équilibre du grand livre, correspondance des codes intermédiaires.

## 5. Périmètre

| Inclus | Exclu |
|---|---|
| Non-vie, quatre branches | Vie et épargne |
| Production, sinistralité, frais, réassurance, encaissements | Tarification actuarielle, triangles de provisionnement |
| Provisions techniques et placements (vue de couverture) | Marge de solvabilité réglementaire complète |
| Résultat technique et net, par branche | Données nominatives des assurés |
| Guide utilisateur, aide intégrée, séance de prise en main | Maintenance au-delà d'un mois |

## 6. Livrables
1. Rapport Power BI (projet PBIP), sept pages métier plus Contrôles, Grand livre, Glossaire et Fiche intermédiaire.
2. Export PDF mensuel pour le comité de direction.
3. Aide intégrée à chaque page et guide utilisateur.
4. Mode opératoire de mise à jour mensuelle.

## 7. Calendrier

| Jalon | Date | Validation |
|---|---|---|
| Note de cadrage | 07/11/2026 | DAF |
| Maquette | 18/11/2026 | DAF |
| Version test | 30/11/2026 | DAF et directeur technique |
| Version finale | 07/12/2026 | DG |

Point hebdomadaire de 15 minutes le jeudi. Pas de livraison pendant les cinq premiers jours ouvrés du mois (clôture).

## 8. Indicateurs prioritaires et critères de succès

| KPI | Définition | Cible |
|---|---|---|
| Ratio combiné | (Charge de sinistres + frais de gestion et d'acquisition, nets de réassurance) ÷ primes acquises | < 95 % |
| S/P | Charge de sinistres ÷ primes acquises, par branche | Automobile et Incendie ≤ 60 % ; Santé ≤ 75 % |
| Primes arriérées > 90 jours | Primes émises non encaissées depuis plus de 90 jours | < 10 % des primes émises |

Le projet est réussi si :
- la DG identifie la branche dont le ratio combiné dépasse 100 % en moins de 30 secondes ;
- le directeur commercial obtient la liste des cinq intermédiaires à relancer en moins d'une minute ;
- l'écart entre primes techniques et primes comptables est nul ou expliqué sur la page Contrôles.

## 9. Accès et confidentialité
- Aucune donnée nominative d'assuré ; branche Santé présentée en montants agrégés (confidentialité médicale).
- Sécurité par intermédiaire à prévoir en cas de publication.
- Données transmises par dossier partagé interne ; hébergement local.
- Responsable des données : M. Bamba (SI) ; données financières : le DAF.

## 10. Communication
Courriel pour les validations, WhatsApp pour les urgences. Validation des jalons par courriel du DAF ; version finale signée par la DG.

---
*Bon pour accord :* M. Yao Kouassi, DAF — 07/11/2026
