# Lab 09 – Drug Repurposing

Autor: Dobrean Timeea
GitHub: dtimeea

## Exercițiul 1 – Network ranking

Am utilizat datele simulate ale laboratorului pentru
boala D03, cu 500 de replicări și seed 42.

Proximitatea reprezintă media distanțelor minime
dintre țintele medicamentului și modulul bolii.
Țintele din modul au distanța zero. Dacă o țintă
este inaccesibilă, candidatul nu poate fi evaluat.

Modelul nul păstrează numărul de ținte pentru fiecare
grad și eșantionează fără înlocuire în fiecare replicare.
Scorul z este calculat folosind deviația standard
populațională (ddof=0). Pentru deviație standard zero,
scorul z este nedefinit.

Toți cei 72 de candidați au statusul ok.

| Medicament | Ținte | Distanță | Media nulă | Scor z | Rang brut | Rang ajustat |
|---|---:|---:|---:|---:|---:|---:|
| R016 | 1 | 1.000 | 5.724 | -3.409410 | 2 | 3 |
| R033 | 2 | 1.500 | 5.413 | -3.987606 | 3 | 2 |

R033 depășește R016 după ajustarea în funcție de grad,
deoarece proximitatea sa este mai neobișnuită în
raport cu propriul model nul.

Drumurile minime pentru R033 sunt:

- P03_05 -> P03_04 (distanță 1).
- P03_08 -> P03_07 -> P03_06 (distanță 2).

Distanța medie este 1.5. Proteina P03_07 este
un intermediar. Absența unor interacțiuni sau
modificarea adnotării modulului bolii ar putea
schimba distanțele și clasamentul.

## Exercițiul 2 – Machine Learning

Am utilizat partiția fixă: 8 boli și 576 perechi
pentru antrenare, 4 boli și 288 perechi pentru testare.

Pipeline-ul StandardScaler și LogisticRegression
(max_iter=1000) este ajustat exclusiv pe datele
de antrenare. Asocierile known primesc eticheta 1,
iar unlabeled primesc eticheta de lucru 0.

Am comparat distanța brută, regresia logistică
cu toți cei trei predictori și regresia logistică
reantrenată fără pathway_overlap.

Fiecare boală are 72 de candidați și 3 asocieri cunoscute.

| Boală | Distance top 5 | Recall@5 | Logistic top 5 | Recall@5 | Without pathway top 5 | Recall@5 |
|---|---:|---:|---:|---:|---:|---:|
| D03 | 1 | 0.333333 | 3 | 1.000000 | 2 | 0.666667 |
| D06 | 1 | 0.333333 | 2 | 0.666667 | 1 | 0.333333 |
| D09 | 2 | 0.666667 | 3 | 1.000000 | 2 | 0.666667 |
| D12 | 1 | 0.333333 | 2 | 0.666667 | 1 | 0.333333 |
| Macro recall@5 | - | 0.416667 | - | 0.833333 | - | 0.500000 |

Modelul complet obține cea mai bună performanță.

Pentru boala D09, candidatul R051 are două ținte,
distanța 5.5 și pathway_overlap 1.0.

| Metodă | Rang R051 |
|---|---:|
| Distance | 47 |
| Logistic | 3 |
| Without pathway | 41 |

Eliminarea predictorului pathway_overlap determină
coborârea candidatului cu 38 de poziții.
Recall@5 pentru D09 scade de la 1.0 la 0.666667.

Recall@5 măsoară proporția asocierilor cunoscute
recuperate în primele cinci poziții.
Perechile unlabeled nu sunt neapărat negative.

Pentru validarea unui candidat real sunt necesare
date independente despre interacțiuni, expresia
proteinelor, mecanismul biologic și toxicitate,
precum și validare experimentală. Datele simulate
nu demonstrează eficacitatea terapeutică.

## MLflow

Experiment: BIOINF-Y4 Lab09
Rulare părinte: exercise02
Run ID: ddbc76b08c284dfc8187a71db6bb87be

- distance: 0.416667
- logistic: 0.833333
- without_pathway: 0.500000

Cele trei rulări copil au fost finalizate cu succes.
Artefacte verificate: disease_split.json,
metrics.csv și rankings.csv.

## Reproducere

Din rădăcina repository-ului:

    python -m pip install -r labs/09_repurposing/requirements.txt
    python labs/09_repurposing/demo01_network.py
    python labs/09_repurposing/demo02_compare_rankings.py
    python labs/09_repurposing/submissions/dtimeea/ex01_network_ranking.py --disease D03 --replicates 500 --seed 42
    python labs/09_repurposing/submissions/dtimeea/ex02_ml_ranking.py

Rezultatele sunt generate în outputs/ex01 și
outputs/ex02, iar rulările MLflow în mlruns.

## Utilizarea IA și verificare

Am utilizat un asistent IA pentru implementarea
funcțiilor, testare, interpretare și redactare.

Am verificat cazurile speciale ale exercițiului 1,
separarea datelor de antrenare și testare,
unicitatea candidaților, rangurile, metricile
și artefactele MLflow. Toate testele au trecut.
