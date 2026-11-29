# 03 — Métier, données et KPI
**Projet :** tableau de bord de pilotage technique et financier · **Client :** Assurances Lagune Ivoire SA *(entreprise fictive)*
**Arrêté des chiffres :** 31/10/2026 · montants en FCFA

---

## 1. Le métier en cinq minutes

### Ce que vend un assureur non-vie
Une promesse : payer les dommages si un événement survient pendant la durée du contrat (accident de voiture, frais de santé, incendie d'un entrepôt, perte d'une marchandise transportée).

### Le cycle inversé
Une entreprise commerciale paie d'abord ses coûts, puis encaisse ses ventes. L'assureur fait l'inverse : il **encaisse la prime d'abord** et **paie les sinistres plus tard**, parfois des années après. Il ne connaît donc son vrai coût de revient qu'après coup. D'où trois conséquences :
- il doit **provisionner** ce qu'il devra payer (PSAP) et la part des primes qui couvre l'avenir (PPNA) ;
- il **place** l'argent en attendant de payer les sinistres : ces placements rapportent des produits financiers ;
- il se protège des gros sinistres en **cédant** une partie de ses risques à un réassureur.

### D'où vient le résultat
| Étape | Ce qui se passe | Où le voir |
|---|---|---|
| Production | Les intermédiaires vendent des contrats : **primes émises (PE)** | Page Production |
| Acquisition | Seule la part de prime qui couvre la période écoulée est gagnée : **primes acquises (PA)** | Synthèse, cascade |
| Sinistralité | Les sinistres payés et les provisions pour sinistres à payer forment la **charge de sinistres** | Page Sinistralité |
| Frais | Commissions des intermédiaires et frais généraux | Page Frais et ratio combiné |
| Réassurance | Primes cédées moins ce que le réassureur rembourse | Page Réassurance |
| = Résultat technique | Ce que gagne le métier d'assureur | Cascade |
| + Produits financiers − impôt | Ce que rapportent les placements | Cascade |
| = Résultat net | | Synthèse |

**L'indicateur roi est le ratio combiné.** Sur 100 FCFA de primes acquises, combien partent en sinistres, en frais et en réassurance ? Au-dessus de 100 %, l'assureur perd de l'argent sur ses contrats et ne vit plus que de ses placements.

### Le réseau de distribution
| Canal | Exemples (fictifs) | Particularité |
|---|---|---|
| Direct | Siège Plateau, bureau San-Pédro | Pas de commission, encaissement immédiat |
| Agents généraux | Cocody Riviera, Yopougon, Marcory, Bouaké, Daloa, Abobo | Mandataires exclusifs ; commission de 10 à 14 % ; reversement sous 45 jours |
| Courtiers | Lagune Courtage, Sahel Brokers, Comoé Risques Conseil, Baobab Courtage, Ébène Brokers, Abidjan Assur Conseil | Représentent le client ; commission de 12 à 18 % ; reversement sous 60 jours |

L'intermédiaire encaisse la prime auprès de l'assuré, garde sa commission et **reverse le net** à la compagnie. Une prime non reversée est une **prime arriérée** : la CIMA (code des assurances de la zone franc) surveille ces arriérés de près.

---

## 2. Le plan comptable CIMA utilisé

| Compte | Intitulé | Rubrique du rapport |
|---|---|---|
| 7011 à 7014 | Primes émises (Automobile, Santé, Incendie et risques divers, Transport) | Primes émises |
| 7091 à 7094 | Variation des primes non acquises | Variation PPNA |
| 6011 à 6014 | Sinistres payés | Sinistres payés |
| 6111 à 6114 | Variation des provisions pour sinistres à payer | Variation PSAP |
| 6311, 6312 | Commissions des agents généraux et des courtiers | Commissions |
| 62, 64, 66, 68 | Services extérieurs, impôts et taxes, personnel, dotations | Frais généraux |
| 651 | Primes cédées aux réassureurs | Primes cédées |
| 751 | Commissions reçues des réassureurs | Commissions de réassurance |
| 752 | Part des réassureurs dans les sinistres | Part des réassureurs |
| 771 | Produits des placements | Produits financiers |
| 891 | Impôt sur le résultat | Impôt |
| 31 / 32 | PPNA / PSAP | Provisions techniques (bilan) |
| 25, 26 | Obligations, titres, dépôts à terme | Placements |
| 52 | Banque | Trésorerie |
| 41 | Assurés et intermédiaires : primes à encaisser | Primes arriérées (contrôle) |
| 40 | Réassureurs, comptes courants | Bilan |
| 10, 11, 12 | Capital, réserves, report à nouveau | Fonds propres |

Le classement se fait **par préfixe** dans Power Query (table Comptes). Un compte nouveau qui ne correspond à aucun préfixe tombe en « Non classé » et apparaît sur la page Contrôles.

---

## 3. Les sources et le dictionnaire des données

### 3.1 Grand livre (Excel, un fichier par export)
Dossier `Exports GL\`, fichier `GL_ALI_2024-2026.xlsx` : 37 689 lignes, équilibré au débit et au crédit.

| Colonne | Contenu | Utilisation |
|---|---|---|
| A Compte | N° de compte CIMA (8 chiffres) | Lien vers la table Comptes |
| B Intitulés | Libellé du compte | Comptes |
| C Code Tiers | Code de l'intermédiaire (DIR01, AG01, CT03…) | Lien vers Intermédiaires |
| D Nom Tiers | Nom de l'intermédiaire | Colonne Tiers |
| E Date | Date de l'écriture | Lien vers Calendrier |
| F Pièce | N° de pièce | Grand livre |
| G Libellé | Libellé de l'écriture | Grand livre |
| J Journal | AN (à-nouveaux), PR (primes), SI (sinistres), OD, BQ… | Les AN sont exclus des flux |
| L Sit | Statut de l'écriture | Information |
| P / Q | Débit / Crédit en FCFA | Montants |
| S Section analytique | Branche (Automobile, Santé…) | Lien vers Branches |

*Règle de chargement :* si plusieurs exports couvrent le même mois, seul **le plus récent** est retenu. On peut donc déposer un nouvel export sans supprimer l'ancien.

### 3.2 Fichiers techniques (CSV, séparateur « ; », UTF-8)
| Fichier | Une ligne par | Colonnes |
|---|---|---|
| `Données techniques\primes_emises.csv` | police émise (37 490) | Police, Branche, Code intermédiaire, Date effet, Date échéance, Prime nette, Taxes, Commission, Date encaissement, Montant encaissé |
| `Données techniques\sinistres.csv` | dossier sinistre (≈ 43 000) | Sinistre, Police, Branche, Code intermédiaire, Date survenance, Date déclaration, Coût estimé, Grand sinistre |
| `Données techniques\reglements.csv` | règlement (≈ 48 000) | Sinistre, Date règlement, Montant |
| `Référentiel\intermediaires.csv` | intermédiaire (14) | Code, Nom, Canal, Délai de reversement contractuel (jours) |

### 3.3 Le modèle (schéma en étoile)
- **Faits** : Écritures (grand livre), Polices, Sinistres, Règlements.
- **Dimensions** : Calendrier, Comptes, Branches (avec S/P cible), Intermédiaires.
- **Tables de présentation** : CPC (lignes de la cascade), Tranches (ancienneté des arriérés), Contrôles.
- **Mesures** : 179, rangées par dossier (Base, Technique, Sinistres, Encaissements, Provisions et solvabilité, Réassurance, Compte technique, Séries mensuelles, Voyants, Contrôles, Grand livre, Récit).

---

## 4. Les KPI

| KPI | Définition | Formule | Unité | Seuil | Pourquoi c'est important | Page |
|---|---|---|---|---|---|---|
| **PE · primes émises** | Primes des contrats émis sur la période | − flux des comptes 701 | FCFA | — | Mesure la production commerciale | Synthèse, Production |
| **PA · primes acquises** | Part des primes qui couvre la période écoulée | PE − variation PPNA | FCFA | — | Base de tous les ratios | Synthèse, Production |
| **Charge de sinistres** | Ce que coûtent les sinistres de la période | sinistres payés (601) + variation PSAP (611) | FCFA | — | Premier poste de charge | Sinistralité |
| **S/P** | Sinistres sur primes | charge de sinistres ÷ PA | % | 60 % Auto, IRD, Transport ; 75 % Santé | Dit si le tarif couvre le risque | Synthèse, Sinistralité |
| **Écart S/P** | Distance à la cible | (S/P − cible) × 100 | points | rouge > +10 pt | Désigne la branche à retarifer | Sinistralité |
| **Taux de frais** | Coût de distribution et de gestion | (commissions + frais généraux) ÷ PA | % | — | Mesure l'efficacité du réseau | Frais |
| **Ratio combiné net** | Coût total d'un contrat | S/P + taux de frais + coût net de réassurance ÷ PA | % | < 95 % (orange 95–100, rouge > 100) | **KPI n° 1** : > 100 % = perte technique | Synthèse, Frais |
| **Ratio combiné brut** | Idem, avant réassurance | S/P + taux de frais | % | — | Montre l'effet de la protection | Frais |
| **Résultat technique** | Ce que gagne le métier d'assureur | PA − sinistres − frais − coût réassurance | FCFA | > 0 | Rentabilité hors placements | Synthèse, cascade |
| **RN · résultat net** | Résultat de l'exercice | − flux des classes 6, 7, 8 | FCFA | — | Vision actionnaire | Synthèse |
| **Primes arriérées** | Primes émises non reversées à la date d'arrêt | Σ (prime + taxes − commission) des polices non encaissées | FCFA | — | Risque de trésorerie et de contrôle CIMA | Encaissements |
| **Arriérés > 90 j / PE** | Part des arriérés anciens | arriérés de plus de 90 jours ÷ PE | % | < 10 % (orange 10–15, rouge > 15) | KPI n° 3 de la note de cadrage | Synthèse, Encaissements |
| **Délai d'encaissement** | Délai moyen effet → encaissement | moyenne pondérée par les montants | jours | ≤ délai contractuel | Discipline du réseau | Encaissements |
| **S/P du portefeuille** | S/P par apporteur, d'après la technique | coût des sinistres déclarés ÷ primes des polices émises | % | rouge > 75 % | Repère les apporteurs qui apportent de mauvais risques | Production, fiche |
| **Délai de règlement** | Délai moyen déclaration → paiement | moyenne pondérée par les montants réglés | jours | — | Qualité de service et maîtrise des PSAP | Sinistralité |
| **PSAP / PPNA** | Engagements envers les assurés | soldes des comptes 32 et 31 | FCFA | — | Ce que la compagnie doit | Provisions |
| **Couverture des engagements** | Les actifs couvrent-ils les provisions ? | (placements + trésorerie) ÷ provisions techniques | % | > 110 % (orange 100–110, rouge < 100) | Exigence CIMA de représentation des engagements | Synthèse, Provisions |
| **Marge de solvabilité (indicatif)** | Fonds propres face au minimum exigé | fonds propres ÷ max(20 % des PE ; 25 % de la charge) sur 12 mois | % | > 100 % | Vision simplifiée, non réglementaire | Provisions |
| **Taux de cession** | Part des primes cédées | primes cédées ÷ PE | % | — | Niveau de protection acheté | Réassurance |
| **Taux de récupération** | Part des sinistres remboursée | part des réassureurs ÷ sinistres payés | % | — | Ce que la protection rapporte | Réassurance |

---

## 5. Les chiffres du rapport

### 5.1 Par exercice
| Indicateur | 2024 (clos) | 2025 (clos) | Au 31/10/2026 | vs 31/10/2025 |
|---|---:|---:|---:|---:|
| PE | 16 178 M | 17 449 M | 16 071 M | +7,2 % |
| PA | 15 692 M | 16 877 M | 15 050 M | +7,7 % |
| Charge de sinistres | 9 120 M | 10 206 M | 10 233 M | +20,5 % |
| S/P | 58,1 % | 60,5 % | **68,0 %** | +7,2 pt |
| Taux de frais | 27,7 % | 27,5 % | 25,6 % | |
| Ratio combiné net | 91,6 % | 93,1 % | **98,8 %** | +5,4 pt |
| Résultat technique | 1 318 M | 1 159 M | 173 M | −81 % |
| Produits financiers | 808 M | 909 M | 866 M | |
| RN | 1 595 M | 1 551 M | 1 039 M | −37 % |
| Arriérés > 90 j / PE | 1,4 % | 2,9 % | 7,4 % | |
| Couverture des engagements | 181 % | 184 % | 168 % | |

### 5.2 Par branche au 31/10/2026
| Branche | PE | S/P | Cible | Ratio combiné | Résultat technique |
|---|---:|---:|---:|---:|---:|
| Automobile | 7 001 M | 63,1 % | 60 % | 92,4 % | 505 M |
| **Santé** | 4 457 M | **98,3 %** | 75 % | **123,1 %** | **−926 M** |
| Incendie et risques divers | 3 184 M | 45,3 % | 60 % | 84,6 % | 472 M |
| Transport | 1 429 M | 53,7 % | 60 % | 91,1 % | 122 M |

### 5.3 Les faits marquants (le scénario fictif)
1. **La Santé dérape en 2026** : S/P de 72 % en 2024, 77 % en 2025, 98 % en 2026. À elle seule, la branche perd 926 M et fait passer le ratio combiné global de 93 % à 99 %.
2. **Comoé Risques Conseil ne reverse plus** depuis juillet 2025 : 959 M d'arriérés de plus de 90 jours, soit 81 % des arriérés anciens de la compagnie.
3. **Grand incendie d'un entrepôt à Vridi (mars 2025)** : 650 M. Il porte le S/P Incendie de 41 % (2024) à 53 % (2025) et son ratio combiné à 95,5 %. Le traité de réassurance Incendie (cession de 50 %) en absorbe environ la moitié.
4. **Deux apporteurs à surveiller sur la qualité du risque** : Ébène Brokers (S/P 95 %) et l'agence de Yopougon (S/P 89 %), contre 44 à 70 % pour les autres.
5. **Solidité financière intacte** : couverture des engagements à 168 %, marge de solvabilité indicative à 306 %. La compagnie n'est pas en danger ; c'est sa rentabilité technique qui se dégrade.
