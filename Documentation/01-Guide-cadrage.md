# Guide de conduite — Réunion de cadrage (rempli)
**Document interne — ne pas partager avec le client**

| | |
|---|---|
| Client | Assurances Lagune Ivoire SA (ALI) — compagnie d'assurance non-vie, Abidjan-Plateau *(entreprise fictive)* |
| Interlocuteur | M. Yao Kouassi, Directeur administratif et financier (DAF) |
| Présents | Mme Aïcha Traoré, Directrice générale (20 premières minutes) ; M. Serge Bamba, responsable du système d'information |
| Date de la réunion | 05/11/2026 |
| Durée prévue | 60 minutes, en présentiel au siège |

---

## Avant la réunion (fait)
- [x] Recherche sur l'activité : assureur non-vie, environ 18 Md FCFA de primes, quatre branches (Automobile, Santé, Incendie et risques divers, Transport), réseau d'agents généraux et de courtiers.
- [x] Secteur et KPI typiques identifiés : primes émises et acquises, ratio sinistres/primes (S/P), taux de frais, ratio combiné, résultat technique, primes arriérées, provisions techniques (PSAP), marge de solvabilité. Référentiel comptable : code CIMA.
- [x] Guide préparé sur tablette.
- [x] Durée et format confirmés par courriel la veille.
- [x] Phrase d'introduction : « Avant de démarrer, j'ai quelques questions pour m'assurer qu'on vous livre exactement ce dont vous avez besoin. »

---

## 1. Contexte de la mission
**Q1. Votre activité en 2-3 phrases ?**
> « Nous assurons les particuliers et les entreprises en non-vie : l'automobile est notre premier métier, puis la santé collective des entreprises, l'incendie et le transport de marchandises. Nous vendons en direct, par nos agents généraux et par des courtiers. Nous cédons une partie des risques à des réassureurs. »

**Q2. Pourquoi lancer ce projet maintenant ?**
> « Le résultat 2025 a été bon, mais depuis le début de 2026 la branche Santé consomme plus qu'elle ne rapporte, et nous l'avons découvert trop tard, au moment de l'arrêté semestriel. Et la CIMA renforce ses contrôles sur les primes arriérées et la couverture des engagements. »

**Q3. Le principal problème non résolu ?**
> « Nous ne savons pas, branche par branche et mois par mois, si nos contrats sont rentables. Nous voyons le chiffre d'affaires tout de suite, mais la sinistralité avec trois mois de retard. »

**Q4. Comment suivez-vous vos performances aujourd'hui ?**
> « Le logiciel métier sort les primes et les sinistres ; la comptabilité est dans l'ERP. Chaque mois, mon équipe recolle tout sous Excel, en cinq jours environ. »

**Q5. Qu'est-ce qui ne fonctionne pas ?**
> « Les chiffres du technique et de la compta ne concordent pas toujours, le fichier Excel casse dès qu'on ajoute une branche, et la direction générale reçoit un tableau de 40 lignes sans savoir quoi regarder. »

**Notes — Contexte** : déclencheur clair (dérive de la Santé, pression réglementaire). Deux sources (logiciel technique et ERP) à rapprocher. Délai actuel : 5 jours. Le besoin réel est la **lecture rapide de la rentabilité technique par branche**.

**Signaux d'alerte** : aucun outil BI essayé auparavant. Le champion interne est le DAF, convaincu ; la DG est demandeuse. Budget : enveloppe validée par la DG, à cadrer dès maintenant.

---

## 2. Objectifs finaux
**Q1. Quelle décision concrète ?**
> « Savoir chaque mois s'il faut revoir les tarifs ou les conditions d'une branche, et quels intermédiaires relancer pour les primes non encaissées. »

**Q2. Si tout marche dans 6 semaines, qu'est-ce qui change ?**
> « Le comité de direction du premier lundi du mois part d'un seul rapport, et non de trois fichiers. On décide en séance au lieu d'attendre le trimestre. »

**Q3. Ce qu'on ne peut pas faire aujourd'hui ?**
> « Voir le ratio combiné par branche en cours d'année, et savoir combien chaque courtier nous doit, depuis combien de temps. »

**Q4. Un seul chiffre indispensable ?**
> « Le ratio combiné : s'il dépasse 100 %, on perd de l'argent sur nos contrats. »

**Reformulation validée** : « Donc vous voulez pouvoir décider, chaque mois, des **ajustements de tarif ou de souscription par branche** et des **relances d'encaissement par intermédiaire**, grâce au ratio combiné et aux primes arriérées ? » → **Confirmé par le DAF et la DG.**

**Points d'attention** : la DG voulait « tout voir ». Priorisation obtenue sur 3 indicateurs (voir rubrique 8).

---

## 3. Parties prenantes
**Q1. Qui utilise le rapport, à quelle fréquence ?**
> « Moi (DAF) chaque semaine, la DG et le comité de direction chaque mois, le directeur technique pour la sinistralité, le directeur commercial pour la production et les intermédiaires. »

**Q2. Qui d'autre y aura accès ?**
> « Le contrôleur de gestion, et l'actuaire conseil une fois par trimestre. »

**Q3. Qui fournit les données ?**
> « Serge Bamba (SI) pour les extractions du logiciel technique ; la comptable principale pour le grand livre. »

**Q4. Qui a validé le budget ?**
> « La DG. Elle validera la maquette et la version finale. »

**Q5. Qui ne doit pas voir certaines données ?**
> « Les agents et courtiers ne doivent voir que leurs propres chiffres si on leur ouvre un jour le rapport. Les sinistres corporels ne doivent pas faire apparaître le nom des victimes. »

**Les 4 profils**

| Profil | Personne |
|---|---|
| Décideur | DG, Mme Traoré |
| Utilisateurs | DAF, directeur technique, directeur commercial, contrôleur de gestion |
| Technique | M. Bamba (SI) |
| Sponsor | DG |

**Signaux** : profils différents (technique et commercial), d'où des pages séparées par thème. L'IT est identifiée.

---

## 4. Sources de données
**Q1. Où sont les données ?** Logiciel technique d'assurance (polices, primes, sinistres) ; ERP comptable (grand livre CIMA).
**Q2. Historique disponible ?** Depuis janvier 2024 dans les deux systèmes ; plus ancien dans l'ancien logiciel, non repris.
**Q3. Alimentation ?** Saisie par les gestionnaires (technique) et par la comptabilité ; extraction manuelle par le SI.
**Q4. Exports réguliers, format ?** Mensuels, en Excel (grand livre) et en CSV (primes, sinistres).
**Q5. Problèmes de qualité connus ?** Doublons de polices lors des renouvellements, sinistres sans date de déclaration, codes intermédiaires non harmonisés entre les deux systèmes.
**Q6. Extrait partagé ?** Oui, extrait de 10 lignes de chaque fichier remis en fin de réunion, anonymisé (noms des assurés retirés).

| Fichier / table | Format | Responsable | Disponible ? |
|---|---|---|---|
| Grand livre CIMA 2024 à octobre 2026 | Excel | Comptable principale | Oui |
| Primes émises (polices) | CSV | M. Bamba (SI) | Oui |
| Sinistres (déclarations et règlements) | CSV | M. Bamba (SI) | Oui |
| Placements et états de couverture | Excel | DAF | Oui, trimestriel |

**Signaux** : codes intermédiaires différents entre les sources, d'où une table de correspondance à prévoir. Pas de blocage d'accès.

---

## 5. Périmètre inclus et exclu
**Q1. Analyses à exclure ?** « Pas d'analyse individuelle des assurés ni de tarification actuarielle. »
**Q2. Formation incluse ?** « Une séance de prise en main pour le comité de direction et un guide utilisateur. »
**Q3. Maintenance après livraison ?** « Un mois d'accompagnement, puis à discuter. »
**Q4. Autres projets BI ?** « Aucun ; un projet de logiciel de gestion des sinistres est prévu en 2027. »

| Inclus | Hors périmètre |
|---|---|
| Assurance non-vie, quatre branches | Assurance vie et épargne |
| Primes, sinistres, frais, réassurance, encaissements | Tarification actuarielle, calcul des provisions par triangles |
| Provisions et placements (vue de couverture) | Calcul réglementaire complet de la marge de solvabilité |
| Résultat technique et net, par branche | Analyse nominative des assurés |
| Contrôles de cohérence technique-comptable | Saisie ou correction des données sources |
| Guide utilisateur et séance de prise en main | Maintenance au-delà d'un mois |

---

## 6. Livrables attendus
**Q1. Format ?** Fichier Power BI (PBIP) et exports PDF mensuels ; publication sur le service Power BI envisagée plus tard.
**Q2. Support ?** Ordinateur en comité, PDF sur tablette pour la DG.
**Q3. Guide et formation ?** Oui : guide utilisateur, aide intégrée à chaque page, séance de prise en main.
**Q4. Autres documents ?** PDF mensuel du comité de direction ; page de contrôles pour l'audit interne.

---

## 7. Calendrier et échéance
**Q1. Première version ?** Pour le comité du 7 décembre 2026.
**Q2. Date butoir absolue ?** Le conseil d'administration de mars 2027 (arrêté des comptes 2026).
**Q3. Points hebdomadaires ?** Oui, 15 minutes le jeudi avec le DAF.
**Q4. Qui valide les jalons ?** Le DAF pour la maquette et la version test ; la DG pour la version finale.
**Q5. Périodes à éviter ?** Clôture mensuelle (5 premiers jours ouvrés) et clôture annuelle (janvier).

| Jalon | Date | Validation |
|---|---|---|
| Note de cadrage | 07/11/2026 | DAF |
| Maquette (2 pages) | 18/11/2026 | DAF |
| Version test complète | 30/11/2026 | DAF et directeur technique |
| Version finale (comité) | 07/12/2026 | DG |

**Point d'attention** : délai de 4 semaines, tenable car les données sont disponibles.

---

## 8. Critères de succès et KPI
**Q1. Comment juger le succès ?** « Si en comité on identifie en moins d'une minute la branche déficitaire et les intermédiaires à relancer, sans demander d'explication. »
**Q2. Les 3 indicateurs indispensables ?**
1. **Ratio combiné par branche** (sinistres et frais rapportés aux primes acquises).
2. **Ratio S/P par branche** (sinistralité).
3. **Primes arriérées par intermédiaire** (créances de plus de 90 jours).

**Q3. Fréquence ?** Mensuelle, en cumul depuis le début de l'année, comparée à l'année précédente.
**Q4. Seuils ou objectifs ?** Ratio combiné inférieur à 95 %. S/P cible de 60 % en Automobile et en Incendie, 75 % en Santé. Primes arriérées de plus de 90 jours inférieures à 10 % des primes émises.
**Q5. Qui fixe les cibles ?** La direction technique, validée par la DG.

**Critères testables**
- La DG identifie la branche dont le ratio combiné dépasse 100 % en moins de 30 secondes.
- Le directeur commercial sort la liste des 5 intermédiaires à relancer en moins d'une minute.
- La page de contrôles montre l'écart entre primes techniques et primes comptables ; il doit être nul ou expliqué.

---

## 9. Conditions d'accès aux données
**Q1. Restrictions ?** Les intermédiaires ne voient que leurs chiffres, d'où une sécurité par ligne à prévoir en cas de publication. Aucune donnée nominative d'assuré.
**Q2. Transmission ?** Dossier partagé interne, déposé chaque mois par le SI.
**Q3. Données nominatives ?** Noms d'assurés présents dans les sources, à retirer à l'extraction ; seuls les numéros de police et de sinistre sont conservés.
**Q4. Conformité ?** Loi ivoirienne sur la protection des données personnelles (ARTCI) et confidentialité médicale pour la branche Santé : pas de libellé de pathologie.
**Q5. Responsable des données ?** M. Bamba (SI), avec le DAF pour les données financières.

**Signaux** : la confidentialité médicale impose de n'utiliser que des montants agrégés pour la Santé. Les données restent hébergées localement.

---

## 10. Modalités de communication
**Q1. Moyen de contact ?** Courriel pour les validations, WhatsApp pour les urgences.
**Q2. Fréquence des points ?** Point hebdomadaire le jeudi, plus les jalons.
**Q3. En copie ?** La DG sur les jalons ; le contrôleur de gestion sur les échanges de données.
**Q4. Donnée urgente ?** M. Bamba (SI).
**Q5. Validation d'un livrable ?** Courriel de validation du DAF ; signature de la DG pour la version finale.

---

## Après la réunion
- [x] Notes relues et complétées le jour même.
- [x] Note de cadrage rédigée (`02-Note-cadrage.md`).
- [x] Chiffres et informations vérifiés.
- [x] Note envoyée au DAF le 06/11/2026 pour validation.
- [x] Démarrage après validation de la note (reçue le 07/11/2026).
- [x] Dossier projet créé, notes sauvegardées.
