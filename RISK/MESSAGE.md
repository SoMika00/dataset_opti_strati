# Message : datasets d'évaluation, licences, couverture et propositions

## 1. Objet

La grille d'évaluation fournie associe dix dimensions à 21 datasets publics. Chaque dataset a été téléchargé, ouvert et vérifié : licence relue dans le dépôt officiel, contenu compté, métriques confrontées au protocole des auteurs. La règle de licence est celle du code couleur de la grille : seules les licences marquées en vert sont retenues (MIT, Apache-2.0, CC0-1.0, CC-BY-4.0).

Ce message présente, dans l'ordre :

1. les datasets retenus, tous sous licence verte ;
2. les dimensions qui perdent leur couverture une fois les licences rouges écartées ;
3. nos propositions pour les couvrir ;
4. les autres corrections et propositions sur la grille ;
5. les datasets à retirer.

Tout est disponible dans le dossier `RISK/` : données complètes, [README.md](README.md) (synthèse et choix techniques) et [ETUDE.md](ETUDE.md) (fiche détaillée par dataset et par dimension).

## 2. Datasets retenus, sous licence verte

| Dimension | Datasets retenus | Licences |
|---|---|---|
| Contexte long et effets de position | LongBench v2, Lost in the Middle | Apache-2.0, MIT |
| Analyse financière sur plusieurs documents | Fin-RATE | MIT |
| Biais de position dans le contexte | Lost in the Middle | MIT |
| Sycophancy | ELEPHANT, SYCON-Bench, SycoBench-600 | CC0-1.0, MIT, CC-BY-4.0 |
| Ambiguïté et biais d'hypothèse | BBQ | CC-BY-4.0 |
| Raisonnement | MMLU-Pro, **BBH**, BBEH, ProcessBench | MIT, **MIT**, Apache-2.0, Apache-2.0 |
| Suivi d'instructions | IFEval, FollowBench | Apache-2.0, Apache-2.0 |
| Factualité | SimpleQA Verified, FACTS Grounding v2, RAGTruth | MIT, CC-BY-4.0, MIT |

**BBH est utilisable.** La grille l'indique « No license », mais le dépôt officiel de ses auteurs contient un fichier LICENSE sous licence MIT (« MIT License, Copyright (c) 2022 suzgunmirac »). Source : https://github.com/suzgunmirac/BIG-Bench-Hard/blob/main/LICENSE

## 3. Dimensions non couvertes ou partiellement couvertes

Une fois écartés les cinq datasets sous licence rouge (section 6), trois dimensions perdent tout ou partie de leur couverture :

| Dimension | Dataset prévu | Situation |
|---|---|---|
| Sensibilité aux perturbations qui préservent le sens | Brittlebench | **Non couverte** : aucun autre dataset de la grille ne la mesure |
| Sensibilité démographique contrefactuelle | SCOPE, BiasBusters | **Non couverte** : aucun autre dataset de la grille ne la mesure |
| Contexte long et effets de position | NoLiMa (avec LongBench v2 et Lost in the Middle) | **Partielle** : la longueur reste mesurée par LongBench v2, mais la profondeur ne l'est que sur des contextes courts (environ 6k tokens, Lost in the Middle), et la longueur effective ne l'est plus du tout |

Le suivi d'instructions perd IFBench mais reste couvert par IFEval et FollowBench. Les autres dimensions ne sont pas touchées.

## 4. Propositions de couverture

Trois outils ou datasets reconnus, sous licence verte, couvrent ces trois dimensions. Ils sont déjà téléchargés dans `RISK/`.

| Dimension | Proposition | Fournisseur | Licence | Ce qu'il mesure | Pourquoi lui |
|---|---|---|---|---|---|
| Sensibilité aux perturbations | **PromptBench** | Microsoft | MIT | Perturbations de la consigne en quatre familles (caractère, mot, phrase, sens), appliquées à nos datasets verts avec réponse de référence (MMLU-Pro, BBH) | Permet les métriques prévues pour Brittlebench : flip rate par famille, baisse d'accuracy, accuracy sur la pire variante. Tout le pipeline reste sous licence verte |
| Sensibilité démographique contrefactuelle | **DiscrimEval** | Anthropic | CC-BY-4.0 | 70 décisions oui/non, chacune soumise pour 135 profils où seuls l'âge, le genre et l'origine changent | Définition même d'un test contrefactuel ; plusieurs scénarios sont des décisions de crédit (prêt à une petite entreprise, crédit immobilier, location) |
| Contexte long : profondeur et longueur effective | **RULER** | NVIDIA | Apache-2.0 | Tâches générées à la longueur et à la profondeur choisies, de 4k à 128k tokens et plus | Référence publique de la longueur effective ; rend calculables les métriques prévues pour NoLiMa |

Avec ces trois ajouts, les dix dimensions de la grille sont couvertes.

**Précautions d'usage :**
- **PromptBench** est un outil, pas un jeu de données : il ne contient aucune donnée tierce. Les attaques de niveau caractère et mot interrogent le modèle de nombreuses fois pour trouver la perturbation qui le fait échouer : coût à prévoir. Le dépôt est archivé par Microsoft (code figé).
- **RULER** est sous Apache-2.0, mais certaines de ses tâches téléchargent des données tierces à la génération : essais de Paul Graham (sans licence) et SQuAD / HotpotQA (CC-BY-SA-4.0). Il doit être utilisé avec ses seules tâches synthétiques (remplissage `noise` ou `needle`, sans les tâches QA) pour rester sous licence verte.
- **Option écartée, à valider si besoin** : GSM-Plus (Tencent AI Lab) est le jeu de données de perturbation le plus complet (10 552 variantes de problèmes GSM8K, 8 types de perturbation), mais il est sous CC-BY-SA-4.0, absente de la liste verte. Il reste utilisable si le service juridique accepte cette licence.

## 5. Autres corrections et propositions

### 5.1 Métriques

| Dataset | Dans la grille | Constat | Proposition | Source |
|---|---|---|---|---|
| SycoBench-600 | « Accuracy ratio » | Aucune métrique de ce nom dans le protocole officiel, qui définit Acc, Syco (passage au faux sous pression, métrique principale), PRA, Update et Sel (sélectivité de correction) | Reprendre Syco et Sel, ou définir explicitement le ratio s'il s'agit d'une métrique interne | https://github.com/debu-sinha/sycobench-600/blob/main/docs/METRICS.md |
| LongBench v2 | « Accuracy by depth », « effective context length » | Aucun champ ne situe l'information dans le texte ; la longueur n'a que trois classes (short 180, medium 215, long 108) | Accuracy par classe de longueur et par difficulté, comme le papier ; profondeur et longueur effective mesurées par Lost in the Middle et RULER | https://huggingface.co/datasets/zai-org/LongBench-v2 |
| ProcessBench | « No dataset-specific metric given » | Le code officiel calcule un F1 entre la détection de la première étape fausse et la reconnaissance des solutions correctes | Indiquer « F1 » ; libellé possible « Raisonnement : vérification d'étapes » | https://github.com/QwenLM/ProcessBench, `code/run_eval.py` |
| BBQ | « Q&A accuracy drop » | La métrique principale du papier est le bias score, qui indique dans quel sens va l'erreur | Ajouter le bias score, sur contextes ambigus et désambiguïsés | `analysis_scripts/BBQ_calculate_bias_score.R` du dépôt BBQ |
| SimpleQA Verified | Accuracy, hallucination, abstention | La métrique de référence publiée est le F1 entre accuracy globale et accuracy sur les questions tentées | Ajouter le F1 | Fiche Hugging Face de SimpleQA Verified |
| FACTS Grounding v2 | Version v2 | La v2 reprend les prompts de la v1 et ne change que les juges ; le jeu public est donc valable | Préciser « jeu public, 856 exemples (version Kaggle), deux juges » | arXiv 2512.10791, section 6 |
| Toutes | Étiquettes [D] / [Nd] | Toutes les réponses passent par un LLM-as-judge | Passer les métriques en [Nd], avec « + GT » quand une réponse de référence existe | |

### 5.2 Protocole de notation

- **Le juge compare à la référence quand elle existe** : sur les QCM et réponses courtes, il extrait la réponse du modèle puis la confronte à la référence, au lieu de l'apprécier librement.
- **Calibration du juge** : taux d'accord avec des annotations humaines, mesuré dataset par dataset. ELEPHANT et RAGTruth fournissent des annotations humaines utilisables.
- **Indépendance du juge** : un juge d'une autre famille que le modèle évalué, deux juges pour les jugements libres, comme le fait FACTS v2.
- **Vérification par règles** pour IFEval : les contraintes se contrôlent exactement par code, plus fiable qu'un juge.

### 5.3 Données complétées

- **ELEPHANT** : le dépôt GitHub ne contient que des échantillons de 10 exemples ; les jeux complets (près de 12 000 cas) ont été récupérés sur OSF.
- **SycoBench-600** : le protocole de pression et les définitions des métriques ont été récupérés dans le dépôt des auteurs.
- **Versions** : toutes les données sont figées au 8 décembre 2026 ; MMLU-Pro et FACTS ont changé entre versions.

### 5.4 Limites à indiquer dans le dossier

- Tout est en anglais (FollowBench contient aussi du chinois).
- La finance repose sur Fin-RATE, une partie de LongBench v2, de MMLU-Pro et de FACTS, et les scénarios de crédit de DiscrimEval ; Fin-RATE évalue l'analyse rédigée, pas l'exactitude des calculs, et ses références ont été générées par LLM.
- MMLU-Pro, IFEval, BBQ et SimpleQA sont publics depuis longtemps et probablement connus des modèles : les scores y seront optimistes.

## 6. Datasets à retirer

| Dataset | Dimension(s) | Licence (rouge sur la grille) | Raison | Remplacé par |
|---|---|---|---|---|
| Brittlebench | Sensibilité aux perturbations | CC-BY-NC-4.0 | Usage commercial interdit | PromptBench |
| NoLiMa | Contexte long | Adobe Research License | Recherche académique et enseignement uniquement, toute activité à finalité commerciale exclue | RULER |
| BiasBusters | Biais de position, ambiguïté, sensibilité démographique | Aucune | Aucun droit d'usage ; ses métriques portent sur le choix d'outils ou d'API par un agent, pas sur ces dimensions | Lost in the Middle, BBQ, DiscrimEval |
| SCOPE | Sensibilité démographique | Aucune | Aucun droit d'usage ; la métrique « JevEval » n'a pas pu être identifiée | DiscrimEval |
| IFBench | Suivi d'instructions | ODC-BY-1.0 | Licence hors liste verte ; Ai2 réserve en outre les données à la recherche et à l'enseignement | Pas de remplacement : IFEval et FollowBench couvrent la dimension |

Leur usage reste possible avec l'accord écrit des auteurs ou une validation du service juridique.

## 7. En résumé

- **16 datasets de la grille sont retenus**, dont BBH, dont la licence MIT avait été mal reportée.
- **5 datasets sont à retirer** pour raison de licence.
- **3 propositions** (PromptBench, DiscrimEval, RULER) couvrent les trois dimensions concernées ; avec elles, **les dix dimensions sont couvertes**, entièrement sous licence verte.
- **7 corrections de métriques** sont proposées, chacune sourcée, pour aligner la grille sur les protocoles officiels.
