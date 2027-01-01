# **Rapport final : densité des lieux culturels à Lausanne**

## **1. Contexte et objectifs**

<p style="text-align: justify"> Les lieux culturels ne sont pas nécessairement disposés aléatoirement sur un territoire donné. Leur présence peut être corrélée à plusieurs variables, telles que l'histoire urbaine, la présence de transports publics, la localisation des équipements, les politiques culturelles, la centralité, le niveau de revenu ou encore la densité de population. Ici, notre analyse se concentre sur ces trois dernières variables. La question de recherche est la suivante : </p>

<p style="text-align: justify">"Dans quelle mesure la densité de lieux culturels (théâtres, bibliothèques, cinémas, centres d’art, musées) des quartiers de Lausanne est-elle liée au revenu médian et à la centralité ainsi qu'à la densité de population et dans quelle mesure un modèle entraîné sur une partie de la ville prédit-il correctement cette densité de lieux culturels dans des quartiers qu'il n'a jamais vus ?" </p>

<p style="text-align: justify">Un double objectif entoure donc ce travail : premièrement, identifier les liens entre ces variables et la densité de lieux culturels, et deuxièmement, mesurer la pertinence des prédictions de densité de ces lieux issu d'une telle modélisation. En outre, deux hypothèses ont été formulées en amont de cette recherche : </p>

1. La densité de lieux culturels est fortement corrélée à la centralité et au revenu médian des quartiers.
2. Un modèle de régression prédisant la densité de lieux culturels par quartier sera plus performant en incluant la densité de population, en plus du niveau de revenu et de la centralité du quartier.

<p style="text-align: justify">Ces hypothèses ont été formulées avant l'analyse des géodonnées. Il me paraît pertinent de les changer le moins possible. J'ajouterais peut-être seulement dans la première, l'hypothèse de la significativité de la corrélation qu'il me semble important d'intégrer dans l'analyse des corrélations.</p>

<p style="text-align: justify">La modélisation passe par une régression linéaire multiple appliquée à une transformation logarithmique de la densité des lieux culturels – étant répartie très inégalement dans la ville, avec une très grande concentration dans le quartier du Centre – avec une évaluation par validation croisée Leave-One-Out sur les 17 quartiers de la ville de Lausanne. La régression linéaire multiple est particulièrement adaptée à notre échantillon restreint de 17 quartiers, car elle garantit une grande transparence d'interprétation et limite le sur-apprentissage que provoqueraient des modèles plus complexes (comme les forêts aléatoires) sur si peu de données, tandis que la transformation logarithmique permet de stabiliser la variance face à la très forte concentration de lieux culturels dans le quartier central. La validation croisée Leave-One-Out se justifie également par le petit nombre de quartiers : elle permet d'entraîner le modèle sur 16 quartiers et de le tester sur 1 seul, et ce, 17 fois de suite, maximisant ainsi l'usage des données disponibles </p>

## **2. Méthodologie**

### **2.1 Géodonnées**

Ce tableau décrit brièvement les données d'origine utilisées pour mon projet, leur source et leur lien public de téléchargement¹ :

_Figure 1 : Tableau des données_
| Données | Nom de la couche | Fournisseur | Type | Lien de téléchargement | Date de téléchargement | Système de coordonnées | Résolution / échelle | Rôle dans l’analyse |
|---|---|---|---|---|---|---|---|---|
| Bibliothèques | source_bibliotheques_poly | Contributeurs OpenStreetMap | vecteur (polygone) | [Overpass-turbo](https://overpass-turbo.eu/)¹ | 05.11.2026 | EPSG:4326 - WGS 84 | — | variable à expliquer |
| Bibliothèques | source_bibliotheques_pt | Contributeurs OpenStreetMap | vecteur (point) | [Overpass-turbo](https://overpass-turbo.eu/)² | 05.11.2026 | EPSG:4326 - WGS 84 | — | variable à expliquer |
| Centres d’art | source_centresdart_poly | Contributeurs OpenStreetMap | vecteur (polygone) | [Overpass-turbo](https://overpass-turbo.eu/)³ | 05.11.2026 | EPSG:4326 - WGS 84 | — | variable à expliquer |
| Centres d’art | source_centresdart_pt | Contributeurs OpenStreetMap | vecteur (point) | [Overpass-turbo](https://overpass-turbo.eu/)⁴ | 05.11.2026 | EPSG:4326 - WGS 84 | — | variable à expliquer |
| Cinémas | source_cinemas_poly | Contributeurs OpenStreetMap | vecteur (polygone) | [Overpass-turbo](https://overpass-turbo.eu/)⁵ | 05.11.2026 | EPSG:4326 - WGS 84 | — | variable à expliquer |
| Cinémas | source_cinemas_pt | Contributeurs OpenStreetMap | vecteur (point) | [Overpass-turbo](https://overpass-turbo.eu/)⁶ | 05.11.2026 | EPSG:4326 - WGS 84 | — | variable à expliquer |
| Densité de population | source_densite_de_population | Ville de Lausanne | table | [Lausanne](https://www.lausanne.ch/officiel/statistique/quartiers/tableaux-donnees.html) [Surface des quartiers et des sous-secteurs de la Ville de Lausanne 2025]⁷ | 04.11.2026 | — | — | variable explicative |
| Musées | SERAC_MUSEE (source_musees_pt) | Administration cantonale vaudoise | vecteur (point) | [Viageo](https://viageo.ch/md/44ce4c84-ab35-4b33-9941-c26493ba7d0e) | 04.11.2026 | MN95 | — | variable à expliquer |
| Quartiers statistiques de la ville de Lausanne | Quartiers statistiques (source_quartiers_statistiques)| Ville de Lausanne | vecteur (polygones) | [Viageo](https://viageo.ch/md/29cfd252-6b51-4798-92af-6f9aaf229dcc) | 04.11.2026| MN95 | — | variable d’entrée |
| Revenu annuel médian en francs par quartier lausannois | source_revenu_annuel_median | Ville de Lausanne | table | [Lausanne](https://www.lausanne.ch/dam/jcr:f1190c27-428b-4b2b-962a-398fb3ddacda/Les-nombres-une-ville-Edition-2019-web.pdf) [chapitre 6]⁸ | 04.11.2026 | — | — | variable explicative |
| Théâtres | source_theatres_poly | Contributeurs OpenStreetMap | vecteur (polygone) | [Overpass-turbo](https://overpass-turbo.eu/)⁹ | 05.11.2026 | EPSG:4326 - WGS 84 | — | variable à expliquer |
| Théâtres | source_theatres_pt | Contributeurs OpenStreetMap | vecteur (point) | [Overpass-turbo](https://overpass-turbo.eu/)¹⁰ ¹¹ | 05.11.2026 | EPSG:4326 - WGS 84 | — | variable à expliquer |

<p style="text-align: justify">¹Des informations complémentaires à ce tableau sont disponibles dans le notebook maître, notamment concernant l'extraction des lieux culturels. Il se peut que le site de la ville de Lausanne soit inactif.</p>

#### **Incertitude**

<p style="text-align: justify">Les géodonnées des lieux culturels et celles des quartiers statistiques ne présentent à ma connaissance pas d'incertitude quant à leur précision positionnelle. Ces données ont comme unité le mètre. L'incertitude n'est sauf erreur pas non plus affichée pour les données sur les revenus et sur la densité de population. Par ailleurs, la précision des lieux culturels me semble largement suffisante pour les agréger dans les quartiers. L'incertitude se trouve plutôt du côté des lieux potentiellement manquants et de l'année des données sur le revenu, datant de 2009.</p>

### **2.2 Chaîne de pré-traitement**

<p style="text-align: justify">La chaîne de prétraitement a été entièrement réalisée dans le modeleur graphique de QGIS. Son schéma complet permettant sa reproduction se trouve en annexe (voir fig. 2).</p>

La chaîne peut être résumée en six parties :
- **Premièrement**, le modèle supprime les zones foraines de la couche et répare ses géométries, ce qui donne lieu à la couche `temp_quartiers_sans_zones_foraines_repare`.
- **Deuxièmement**, le modèle ajoute à cette couche des quartiers la quantité de chaque lieu culturel par quartier à l'aide de l'outil `joindre les attributs par localisation (résumé)`, puis calcule le nombre total de lieux culturels et leur densité pour chaque quartier.
- **Troisièmement**, la table de la densité de population en hab/ha est transformée en hab/km² et est jointe à la couche des quartiers.
- **Quatrièmement**, un champ est ajouté pour la centralité des quartiers, calculé à l'aide de la calculatrice de champ en se basant sur la distance du centroïde de chaque quartier par rapport à celui du Centre.
- **Cinquièmement**, le revenu annuel médian est ajouté à la couche des quartiers, ce qui donne la couche `temp_tableau_d_analyse_non_filtre`.
- **Sixièmement**, la couche des quartiers est filtrée afin de ne garder que les champs nécessaires au tableau d'analyse, donnant la couche `input_tableau_d_analyse`.

### **2.3 Analyse et modélisation**

<p style="text-align: justify">L'ensemble de l'analyse et de la modélisation a été réalisée dans le notebook maître à l'aide de cellules de Python et de texte. Le README présente à la fin une partie donnant toute les informations nécessaires à son exécution.</p>

## **3. Résultats**

### **Répartition spatiale et corrélations bivariées**

<p style="text-align: justify">L'hétérogénéité spatiale de la densité des lieux culturels à Lausanne est forte (voir fig. 3-6, annexes). À titre d'exemple, parmi les 17 quartiers, le Centre se distingue avec 30,57 lieux culturels par km², contre 0 à Vinet/Pontaise. Des densités élevées sont également à observer à Sébeillon/Malley (8,66 lieux/km²), Montriond/Cour (8,31) et Vallon/Béthusy (7,85). Cette distribution fortement inégale justifie la transformation logarithmique de la variable expliquée, `log₁₀((densité) + 1)`, pour limiter l’influence des valeurs extrêmes dans la régression.</p>

<p style="text-align: justify">Les corrélations bivariées de Pearson et de Spearman (n = 17) (voir fig. 7, annexes) indiquent une association positive entre la densité culturelle transformée et la centralité, respectivement (r=0,471) ((p=0,056)) et (ρ=0,395) ((p=0,117)). Toutefois, cette relation ne satisfait pas le seuil de significativité de 5 % et manque donc de robustesse. Le revenu médian est pratiquement non corrélé à la densité culturelle ((r=-0,095), (p=0,718) ; (ρ=0,020), (p=0,940)). La corrélation avec la densité de population varie en fonction du test mais reste relativement faible (r=0,072 ; ρ=0,326), et est dans tous les cas non significative (p=0,784 ; p=0,202). L’hypothèse H1 d'une forte corrélation significative avec la centralité et le revenu médian, n’est donc pas confirmée.</p>

### **Régression linéaire multiple et capacité prédictive**

<p style="text-align: justify">La régression linéaire multiple utilise trois variables explicatives : la densité de population, la distance au centroïde du Centre et le revenu annuel médian de 2009. Les facteurs d’inflation de la variance (VIF) sont respectivement pour chaque variable de 1,54, 1,50 et 1,28. Ils ne révèlent donc pas de multicolinéarité préoccupante entre ces variables.</p>

<p style="text-align: justify">Le modèle complet obtient un R² de -0,528, une RMSE de 0,442 et une MAE de 0,323 sur l’échelle logarithmique (voir fig. 8, annexes). Il fait moins bien que la référence fondée sur la moyenne des quartiers d’entraînement (R² = -0,129 ; RMSE = 0,380 ; MAE = 0,317). Le modèle excluant la densité de population réduit la MAE à 0,281, faisant mieux que la référence, réduit la RMSE (0,392) et le R² (-0,199). L’ajout de la densité de population n’améliore donc pas les performances prédictives. L’hypothèse H2 n’est donc pas soutenue.</p>

<p style="text-align: justify">La carte des prédictions, la carte des résidus et le tableau des résultats finaux (voir fig. 9-11, annexes) illustrent ces mauvaises performances. Par exemple, le modèle sous-estime fortement la densité du Centre (6,66 lieux/km² prédits contre 30,57 observés) et surestime celle de Vinet/Pontaise (15,73 prédits contre zéro observé). Il tend ainsi à atténuer les contrastes entre quartiers. Ces erreurs suggèrent que les trois variables retenues ne sont pas suffisantes pour expliquer les particularités locales de l’offre culturelle.</p>

En somme, en réponse à la question de recherche, les résultats suggèrent donc que la proximité du centre est le signal le plus cohérent avec la concentration des lieux culturels, mais ils ne permettent pas d'établir un lien robuste avec le revenu médian ou la densité de population, ni de produire des prédictions fiables pour chaque quartier.

### **Incertitudes et limites**

<p style="text-align: justify">L’incertitude d’estimation s'illustre au travers des intervalles de prédiction à 95 % calculés séparément pour chaque pli LOO (voir fig. 11-12, annexes). Leur largeur se trouve entre 11,63 et 71,68 lieux culturels/km², et leur médiane est de 27,77. Les intervalles de prédiction sont privilégiés aux intervalles de confiance, car l’objectif est d’encadrer une observation individuelle dans un quartier non utilisé pour l’ajustement, et non seulement d’estimer la moyenne conditionnelle. Les limites de la prédiction peuvent être illustrées notamment par l'exemple de Vinet/Pontaise dont l’intervalle obtenu, approximativement [2,97 ; 69,60] lieux/km², n’inclut pas la valeur observée de zéros.</p> 

<p style="text-align: justify">Comme il a déjà été mentionné plus haut, l’incertitude de mesure ne peut pas être chiffrée directement à partir des métadonnées disponibles, il se peut que des lieux culturels soient manquants et que les revenus de 2009 ne reflètent plus fidèlement la situation socio-économique actuelle, ce qui introduit une incertitude dans l’analyse du lien entre revenus et densité des lieux culturels.</p>

<p style="text-align: justify">Enfin, l’incertitude de visualisation tient surtout de l’agrégation en 17 quartiers qui ne permet pas de restituter les variations internes aux quartiers.</p>

<p style="text-align: justify">Les résultats de cette recherche doivent rester exploratoires, notamment en raison de l'ancienneté des revenus (2009), du nombre potentiellement incomplet de lieux culturels, et surtout du faible nombre de quartiers étudiés, rendant les estimations sensibles à quelques quartiers atypiques et rendant les hypothèses – de relation linéaire notamment – des intevalles pour la régression difficilement vérifiables. Par ailleurs, d'autres variables pourraient améliorer les estimations, telles que l’accessibilité en transports publics, l’histoire urbaine ou la localisation des équipements.</p>

## **4. Données et métadonnées**

### **Lien de téléchargement vers le projet empaqueté**

Ce lien possède tous les fichiers du projet.

https://unils-my.sharepoint.com/:u:/r/personal/timothee_schellenberg_unil_ch/_layouts/15/onedrive.aspx?id=%2Fpersonal%2Ftimothee%5Fschellenberg%5Funil%5Fch%2FDocuments%2Fschellenberg%5Ftimothee%5Fprojet%2Ezip&parent=%2Fpersonal%2Ftimothee%5Fschellenberg%5Funil%5Fch%2FDocuments&share=cQp2pAccwuCnRLtr%5FY4QCf4yEgUDRmjZAKvMCP70IuuZIa2%5FLA

## **Annexes**

### **Figures**

_Figure 2 : Schéma complet de la chaîne de pré-traitement_
<img width="2409" height="423" alt="schema_chaine_schellenberg_timothee_fond_blanc" src="https://github.com/user-attachments/assets/b95124fc-6f66-4644-a997-8aefcdef9c9e" />

_Figure 3 : Carte des lieux culturels de la ville de Lausanne_
<img width="2452" height="2462" alt="lieux_culturels_lausanne" src="https://github.com/user-attachments/assets/55d7db7e-4285-45cc-af03-a0f073f52e73" />

_Figure 4 : Carte de la densité de lieux culturels par quartier (nb / km²)_
<img width="2682" height="2466" alt="densite_lieux_culturel_linéaire" src="https://github.com/user-attachments/assets/33ad79b7-cd86-4056-ba0f-46be3d0ef11b" />

_Figure 5 : Carte de la densité de lieux culturels par quartier (nb / km²), Échelle de couleur logarithmique_
<img width="2644" height="2459" alt="densite_lieux_culturel_log" src="https://github.com/user-attachments/assets/2641c7d8-3f58-4593-a135-eb73c204e731" />

_Figure 6 : Distribution du nombre de lieux culturels par quartier_
<img width="3486" height="2467" alt="distribution_nb_lieux_culturels(1)" src="https://github.com/user-attachments/assets/9b782baa-d99d-460a-904b-31b23f7b4998" />

_Figure 7 : Corrélations de Spearman et de Pearson_
<img width="3859" height="1776" alt="corr_spearman_pearson" src="https://github.com/user-attachments/assets/1b220daa-b613-480b-be94-fa8ecdbf8989" />

_Figure 8 : Tableau des R², RMSE, MAE_
<img width="1630" height="321" alt="tableau_r2_rmse_mae" src="https://github.com/user-attachments/assets/972a06c9-cad1-47a8-8444-18c26c8b2b02" />

_Figure 9 : Carte de la densité des lieux culturels prédite_
<img width="2794" height="1949" alt="densite_predite(1)" src="https://github.com/user-attachments/assets/3d9a1536-351e-49cd-8769-0decfbe2a39b" />

_Figure 10 : Carte des résidus_
<img width="2842" height="1949" alt="carte_residus" src="https://github.com/user-attachments/assets/c59bc48a-9958-4ca5-bd0c-010bea7225fc" />

_Figure 11 : Tableau des résultats_
<img width="1746" height="673" alt="results_densite_culturelle_loo" src="https://github.com/user-attachments/assets/5ec37d75-66f8-4528-9ae7-a5c91a55c697" />

_Figure 12 : Carte de l'incertitude des prédictions_
<img width="2794" height="1951" alt="incertitudes_predictions(1)" src="https://github.com/user-attachments/assets/a3c7f3fc-a27d-4f35-a99d-7c719be91ebd" />


