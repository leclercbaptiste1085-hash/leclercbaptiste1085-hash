## Baptiste Leclerc

**Data et pilotage financier** · contrôle de gestion · analyse financière · estimation de coûts

Troyes · disponible immédiatement · [LinkedIn](https://www.linkedin.com/in/baptiste-leclerc-4b8a34346) · leclercbaptiste1085@gmail.com

---

### À propos

Économiste de formation (Master Économie Appliquée, Université de Lille, mention Bien), je travaille à la jonction de la donnée et de la finance. Je pars d'une question de gestion, je construis un jeu de données fiable, puis je produis un chiffre que la direction peut utiliser.

Chez **EDF**, pendant six mois, comme estimateur de coûts en appui au contrôle de gestion, j'ai :
- construit la trajectoire budgétaire à dix ans d'un marché national, indexée sur un indice contractuel ;
- séparé effet prix et effet volume dans l'analyse des coûts ;
- fiabilisé les extractions SAP ;
- refondu le tableau de bord Power BI partagé par vingt sites.

| Formation | Expérience | Langues |
|:--|:--|:--|
| Master Économie Appliquée, mention Bien | EDF · estimation de coûts, contrôle de gestion | Anglais B2 |
| Économétrie, contrôle de gestion, analyse financière | DRFiP Lille · comptabilité et recouvrement | Espagnol B2 · Italien B2 |

---

### Projets

#### [Reporting producteur d'énergies renouvelables →](https://github.com/leclercbaptiste1085-hash/1-reporting-producteur-energie)

SQL · PostgreSQL · Python · Power BI · données réelles RTE et prix spot, janvier à août 2026

Un producteur éolien et solaire des Hauts-de-France a-t-il tenu son budget ? Et l'écart vient-il de la production ou des prix ?

| Chiffre d'affaires vs budget | Effet volume | Effet prix | Heures à prix négatif |
|:-:|:-:|:-:|:-:|
| **−6,0 %** | **−535 k€** | **+152 k€** | **452 h** |

Le manque à gagner vient du vent, pas du marché. Le solaire ne capte que 39,7 €/MWh, contre environ 73 €/MWh en moyenne sur le marché : c'est l'effet de cannibalisation.

[![Tableau de bord Power BI](https://raw.githubusercontent.com/leclercbaptiste1085-hash/1-reporting-producteur-energie/main/rapport_p1.png)](https://github.com/leclercbaptiste1085-hash/1-reporting-producteur-energie)

#### [Usine : coût de revient réel vs standard →](https://github.com/leclercbaptiste1085-hash/2-usine-cout-de-revient)

SQL · PostgreSQL · Power BI (DAX, PBIP) · prix spot réels de l'électricité 2022-2025

Une usine de pièces automobiles a-t-elle tenu ses coûts standards en 2025 ? Où part l'argent : matière, main-d'œuvre, énergie, rebuts ?

| Écart de coût | Rebuts | Prix de l'électricité | Sous-activité d'août |
|:-:|:-:|:-:|:-:|
| **+331 k€ (+6,3 %)** | **+215 k€** | **−74 k€** | **130 k€** |

Le rebut coûte plus que tous les autres écarts réunis. L'électricité moins chère que prévu a sauvé 74 k€, mais aux prix de 2022 la facture aurait dépassé le budget de 880 k€.

[![Tableau de bord Power BI](https://raw.githubusercontent.com/leclercbaptiste1085-hash/2-usine-cout-de-revient/main/rapport_p1.png)](https://github.com/leclercbaptiste1085-hash/2-usine-cout-de-revient)

#### [La défiance des ménages français envers les valeurs mobilières →](https://github.com/leclercbaptiste1085-hash/3-defiance-valeurs-mobilieres)

R · économétrie (régression, Newey-West, test ADF) · Eurostat, INSEE, AMF

Pourquoi les Français, à revenu comparable, détiennent-ils si peu d'actions, d'obligations et de parts de fonds ?

| Part de l'épargne financière (2025) | Écart à PIB égal | Ménages détenteurs | Parmi les 10 % les plus aisés |
|:-:|:-:|:-:|:-:|
| **10,9 %** (9e sur 10 pays) | **−7,9 points** | **24 % → 17 %** (2004-2024) | **52 % sans aucune** |

Les cours des actions ont été multipliés par 2,5 depuis 1998 et ont effacé chaque krach ; le nombre de détenteurs, lui, ne s'est jamais reconstitué. La crise ne fait pas vendre tout le monde, mais elle réduit durablement le nombre d'épargnants en Bourse.

[![Cours des actions et taux de détention](https://raw.githubusercontent.com/leclercbaptiste1085-hash/3-defiance-valeurs-mobilieres/main/sorties/5_cours_vs_detention.png)](https://github.com/leclercbaptiste1085-hash/3-defiance-valeurs-mobilieres)

#### [La France et la mer : un savoir-faire réel, un espace délaissé →](https://github.com/leclercbaptiste1085-hash/4-france-maritime)

R · données publiques (Eurostat, Cour des comptes) · comptes de cinq industriels cotés

La France possède le deuxième espace maritime du monde. Qu'en fait-elle, et que valent ses industriels de la mer ?

| Aquaculture : Norvège / France | Marge nette de GTT (2025) | Bénéteau, de 2023 à 2025 | Fret porté par le fleuve |
|:-:|:-:|:-:|:-:|
| **× 9** | **51,5 %** | **+12,6 % → −5,1 %** | **1,8 %** |

La valeur est dans la connaissance : GTT vend la conception des cuves de méthaniers, la construction est partie en Asie. Le fleuve, lui, souffre d'un réseau resté au gabarit de 1879.

[![Marge nette des industriels de la mer](https://raw.githubusercontent.com/leclercbaptiste1085-hash/4-france-maritime/main/sorties/3_entreprises_marge.png)](https://github.com/leclercbaptiste1085-hash/4-france-maritime)

#### [La France et la terre : l'agriculture 2.0, mêler au lieu de séparer →](https://github.com/leclercbaptiste1085-hash/5-france-terre)

R · Python · Power BI (DAX, paramètres de simulation, PBIP) · FAOSTAT, INSEE, Eurostat, INRAE

Le rendement du blé plafonne depuis le milieu des années 1990 et la France importe l'essentiel de ses engrais. Que rapporte l'agroforesterie, qui mêle arbres, cultures et bêtes sur le même hectare, et pourquoi a-t-elle disparu ?

| Agroforesterie (gain mesuré) | Part des grandes cultures | Prés-vergers, 1950 → aujourd'hui | Systèmes comparés |
|:-:|:-:|:-:|:-:|
| **× 1,34** | **0,1 %** | **500 000 → 100 000 ha** | **19** |

L'arbre n'a pas reculé parce qu'il produisait moins : la PAC payait l'hectare d'une seule culture. Ce qui subsiste en France vit au contact de l'eau (étangs de la Dombes, riz de Camargue, prés-salés, claires à huîtres), et onze systèmes étrangers montrent qu'on peut encore mêler à grande échelle. Un simulateur Power BI chiffre en complément l'azote que l'on pourrait ne plus perdre.

[![Gain de l'agroforesterie](https://raw.githubusercontent.com/leclercbaptiste1085-hash/5-france-terre/master/sorties/6_agroforesterie.png)](https://github.com/leclercbaptiste1085-hash/5-france-terre)

#### [Contrôle des coûts d'un programme aéronautique →](https://github.com/leclercbaptiste1085-hash/7-controle-couts-programme)

R · Excel (rapport mensuel) · valeur acquise · Monte-Carlo · IFRS 15

Au dix-huitième mois d'un programme au forfait de 48 M€, vendu 55 M€, que coûtera-t-il à terminaison et que rapportera-t-il encore ?

| CPI / SPI | Estimation à terminaison (par lot) | EAC au P80 (risques) | Probabilité de perte |
|:-:|:-:|:-:|:-:|
| **0,90 / 0,86** | **51,5 M€** | **54,0 M€** | **8,5 %** |

Le dépassement vient de l'ingénierie et le retard d'un fournisseur, deux problèmes qui n'appellent pas le même plan d'action. Les quatre formules d'EAC s'écartent de près de 7 M€, et le registre des risques simulé vingt mille fois justifie une provision de 2,5 M€.

[![EAC simulée](https://raw.githubusercontent.com/leclercbaptiste1085-hash/7-controle-couts-programme/main/sorties/4_eac_monte_carlo.png)](https://github.com/leclercbaptiste1085-hash/7-controle-couts-programme)

#### [Déclin ou plafonnement ? Le progrès technique de Gimpel à l'IA →](https://github.com/leclercbaptiste1085-hash/8-industrie)

R · API Eurostat · séries longues de la Banque de France depuis 1890 · IFR

La productivité commande à long terme les salaires, les taux et la valeur des entreprises. Pourquoi ralentit-elle depuis cinquante ans dans tous les pays avancés, et d'où pourrait venir un rebond ?

| Productivité globale, zone euro | Chercheurs pour doubler les puces | Flamanville, devis puis coût final | Industrie dans la valeur ajoutée en France |
|:-:|:-:|:-:|:-:|
| **4,0 % → 0,4 % par an** (1950-73 puis 2005-19) | **× 18** depuis 1971 | **3,3 → 23,7 Md€** | **16,4 % → 11,2 %** |

Le progrès technique ne s'effondre pas mais coûte de plus en plus cher, et le vrai déclin tient aux savoir-faire perdus faute de pratique. L'étude confronte la thèse de l'historien Jean Gimpel aux données, compare l'Europe aux cités grecques face à Rome et examine ce que l'intelligence artificielle change au pari de l'économie de la connaissance.

[![Croissance de la productivité globale des facteurs par période](https://raw.githubusercontent.com/leclercbaptiste1085-hash/8-industrie/main/sorties/5_plafonnement_ptf.png)](https://github.com/leclercbaptiste1085-hash/8-industrie)

#### [Financement de projet : centrale solaire de 50 MWc →](https://github.com/leclercbaptiste1085-hash/9-financement-centrale-solaire)

Excel (modèle entièrement en formules) · Python (contrôle du modèle, sensibilités)

Une centrale solaire financée à 75 % par la dette est-elle rentable pour l'actionnaire, et la banque sera-t-elle remboursée ?

| TRI du projet | TRI de l'actionnaire | DSCR minimum | Coût complet (LCOE) |
|:-:|:-:|:-:|:-:|
| **7,47 %** | **13,46 %** | **1,42** (seuil 1,20) | **52 €/MWh** |

L'effet de levier double presque le TRI de l'actionnaire, et le DSCR laisse de la marge aux prêteurs. Le prix de vente est la variable décisive : 10 % de prix en moins coûtent 3,4 points de TRI. Le classeur Excel, recalculé par Excel, donne les mêmes résultats que Python au centime.

[![Sensibilités du TRI](https://raw.githubusercontent.com/leclercbaptiste1085-hash/9-financement-centrale-solaire/main/sorties/3_tornade.png)](https://github.com/leclercbaptiste1085-hash/9-financement-centrale-solaire)

#### [Valorisation de Schneider Electric : DCF et comparables →](https://github.com/leclercbaptiste1085-hash/10-valorisation-schneider)

Python (pandas) · Yahoo Finance · MEDAF, bêta, CMPC, multiples de marché

Que vaut une action Schneider Electric, et pourquoi le marché la paie-t-il plus cher qu'un DCF prudent ?

| CMPC (bêta 1,29) | Valeur DCF | Multiples des pairs | CMPC implicite dans le cours |
|:-:|:-:|:-:|:-:|
| **9,8 %** | **107 €** | **246 €** | **6,5 %** |

Le cours (223 €) colle aux comparables mais vaut deux fois le DCF. Le DCF inversé montre que le marché suppose un risque bien plus faible ou une croissance plus longue, portée par l'électrification et les centres de données.

[![Fourchettes de valeur](https://raw.githubusercontent.com/leclercbaptiste1085-hash/10-valorisation-schneider/main/sorties/1_terrain_de_football.png)](https://github.com/leclercbaptiste1085-hash/10-valorisation-schneider)

#### [Portefeuille d'actions et risque de marché →](https://github.com/leclercbaptiste1085-hash/11-portefeuille-risque-marche)

Python (numpy, pandas) · dix valeurs du CAC 40, 2016-2026 · Markowitz, VaR, Expected Shortfall

Combien la diversification réduit-elle le risque, et une VaR calculée comme en banque tient-elle à l'épreuve des faits ?

| Volatilité : un titre → portefeuille | VaR 99 % historique | VaR si la loi était normale | Dépassements observés / attendus |
|:-:|:-:|:-:|:-:|
| **26,8 % → 18,7 %** | **3,59 %** | **2,70 %** | **38 / 25** |

Les queues épaisses rendent la loi normale trop optimiste, et le test de Kupiec rejette une VaR sur un an glissant, trop lente à réagir aux changements de régime comme en mars 2020.

[![Backtest de la VaR](https://raw.githubusercontent.com/leclercbaptiste1085-hash/11-portefeuille-risque-marche/main/sorties/3_backtest_var.png)](https://github.com/leclercbaptiste1085-hash/11-portefeuille-risque-marche)

#### [Risque de crédit : score, capital Bâle et provisions IFRS 9 →](https://github.com/leclercbaptiste1085-hash/12-risque-credit)

Python (scikit-learn, scipy) · régression logistique · Bâle III IRB · IFRS 9

Comment une banque décide-t-elle d'accorder un crédit, et combien de capital et de provisions ce crédit lui coûte-t-il ?

| AUC (test) | Gini | Seuil d'octroi optimal | Densité des RWA |
|:-:|:-:|:-:|:-:|
| **0,79** | **0,59** | **PD < 21 %** | **95 %** |

Le score classe bien les dossiers jamais vus, sans recourir au sexe ni à la nationalité. Le capital couvre la perte inattendue et la provision la perte attendue, ce qui explique que le capital baisse pour les dossiers les plus risqués.

[![Classes de risque](https://raw.githubusercontent.com/leclercbaptiste1085-hash/12-risque-credit/main/sorties/2_classes_de_risque.png)](https://github.com/leclercbaptiste1085-hash/12-risque-credit)

---

### Méthode

| Sourcer | Formaliser | Contrôler | Restituer |
|:--|:--|:--|:--|
| Données publiques et traçables | Hypothèses écrites et justifiées | Valeurs de contrôle à chaque étape | Une note lisible par un décideur, avec ses limites |

### Outils

`Excel` `Power Query` `Power BI` `SQL` `PostgreSQL` `Python` `R` `SAS` `Stata` `SAP`

Économétrie (panel, séries temporelles) · analyse d'écarts · budget · modélisation financière
