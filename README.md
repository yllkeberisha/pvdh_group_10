| | |
|:---:|:---|
| <a href="https://commons.wikimedia.org/wiki/File:University_of_Prishtina_logo.svg"><img src="assets/university_of_prishtina_logo.svg" alt="Logoja e Universitetit të Prishtinës" width="110"></a> | **Universiteti i Prishtinës**<br>Fakulteti i Inxhinierisë Elektrike dhe Kompjuterike<br>Inxhinieri Kompjuterike dhe Softuerike — Programi Master<br>**Profesori:** Dr. Sc. Mërgim H. HOTI<br>**Asistenti:** Blend Berisha<br>**Lënda:** Përgatitja dhe vizualizimi i të dhënave |

# London Airbnb Listings · Para-procesimi, përjashtuesit dhe vizualizimi (Pjesa I–III)

**[Lexoni prezantimin (PDF)](faza_3/PVDH_Pjesa_III_Vizualizimi.pdf) · [Hapni versionin PowerPoint](faza_3/PVDH_Pjesa_III_Vizualizimi.pptx) · [Eksploroni grafikët dhe panelet](faza_3/README.md)**

**Pyetja:** Si ndryshon çmimi për natë i listimeve Airbnb në Londër sipas llojit të dhomës, lagjes dhe kapacitetit?

Nga 91 954 listime në Londër, 59 704 hynë në analizën përfundimtare. Për dy mysafirë, çmimi median për natë ishte **162 £ për banesë të plotë** dhe **84,33 £ për dhomë private**.

Të dhënat janë nga [Inside Airbnb](https://insideairbnb.com/get-the-data/), snapshot-i i Londrës i **17 shtatorit 2026**. Një rresht në `listings.csv.gz` përfaqëson një listim. Pjesa I mbulon inspektimin, pastrimin, integrimin, krijimin dhe zgjedhjen e vetive për analizën e çmimit. Pjesa II detekton dhe trajton përjashtuesit, ndërsa Pjesa III i vizualizon të dhënat në Python dhe në Tableau.

## Pjesa I · Përgatitja e të dhënave

| Notebook-u | Çfarë përmban |
|---|---|
| [01 · Inspektimi dhe kualiteti](notebooks/01_inspektimi_dhe_kualiteti.ipynb) | Burimi dhe tipet e të dhënave, statistikat përshkruese, mungesat, dublikatat, anomalitë, tri metoda mostrimi dhe agregimet. |
| [02 · Pastrimi dhe integrimi](notebooks/02_pastrimi_dhe_transformimi.ipynb) | Korrigjimi i tipeve, integrimi me komentet dhe kalendarin, trajtimi i mungesave dhe çmimeve ekstreme, tabela e analizës. |
| [03 · Krijimi i vetive](notebooks/03_krijimi_vetive_dhe_kodimi.ipynb) | Veti të reja për vendndodhjen, host-in dhe pajisjet; grupimi i kategorive, diskretizimi, binarizimi dhe kodimi one-hot. |
| [04 · Transformimi dhe reduktimi](notebooks/04_transformimi_dhe_reduktimi.ipynb) | Logaritmi dhe rrënja katrore, min-max dhe z-score, zgjedhja sipas korrelacionit dhe variancës, PCA dhe tabela finale. |

Për të gjithë rrjedhën në një skedar, përdorni [para_procesimi.ipynb](notebooks/para_procesimi.ipynb). Ai bashkon katër notebook-et në rendin 01 → 02 → 03 → 04 dhe përmban rezultatet e ruajtura prej tyre.

Për hapat pas pastrimit, shihni [Pjesën II](faza_2/) dhe [Pjesën III](faza_3/README.md).

## Si të filloni

Hapni terminalin në dosjen `pvdh_group_10`. Nevojitet **Python 3.10+**. Instaloni paketat e `requirements.txt` dhe nisni JupyterLab:

**Windows (PowerShell)**

```powershell
py -3 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m jupyter lab
```

**Linux / macOS (bash ose zsh)**

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m jupyter lab
```

Në JupyterLab zgjidhni kernel-in Python të mjedisit `.venv` dhe hapni dosjen `notebooks/`.

### Të dhënat

Shkarkoni **të tre** skedarët e të njëjtit snapshot në `dataset/`. Notebook-u 02 ka nevojë për `reviews.csv.gz` dhe `calendar.csv.gz`; vetëm `listings.csv.gz` nuk mjafton.

**Windows (PowerShell)**

```powershell
$base = 'https://data.insideairbnb.com/united-kingdom/england/london/2026-09-17/data'
New-Item -ItemType Directory -Force dataset | Out-Null
curl.exe -L --fail --output dataset/listings.csv.gz "$base/listings.csv.gz"
curl.exe -L --fail --output dataset/reviews.csv.gz "$base/reviews.csv.gz"
curl.exe -L --fail --output dataset/calendar.csv.gz "$base/calendar.csv.gz"
```

**Linux / macOS (bash ose zsh)**

```bash
base='https://data.insideairbnb.com/united-kingdom/england/london/2026-09-17/data'
mkdir -p dataset
curl -L --fail --output dataset/listings.csv.gz "$base/listings.csv.gz"
curl -L --fail --output dataset/reviews.csv.gz "$base/reviews.csv.gz"
curl -L --fail --output dataset/calendar.csv.gz "$base/calendar.csv.gz"
```

Skedarët origjinalë dhe CSV-të e krijuara nga notebook-et janë në `.gitignore` për shkak të madhësisë së tyre. Notebook-et nuk i ndryshojnë skedarët origjinalë.

### Rendi i notebook-eve

Ekzekutoni qelizat e secilit notebook nga fillimi në fund:

1. **01 · Inspektimi:** lexon `dataset/listings.csv.gz` dhe shfaq tabelat e grafikët brenda notebook-ut. Nuk krijon CSV.
2. **02 · Pastrimi:** lexon `listings.csv.gz`, `reviews.csv.gz` dhe `calendar.csv.gz`; krijon `dataset/listings_clean_full.csv` dhe `dataset/listings_preprocessed.csv` (18 kolona për analizë).
3. **03 · Krijimi i vetive:** lexon `listings_clean_full.csv` dhe krijon `dataset/listings_features.csv`.
4. **04 · Transformimi dhe reduktimi:** lexon `listings_features.csv` dhe krijon `dataset/listings_transformed.csv` dhe `dataset/listings_model_ready.csv`.

Për rrjedhën e plotë ekzekutoni **01 → 02 → 03 → 04** në këtë rend. Notebook-u 01 mund të hapet edhe më vete; notebook-et 03 dhe 04 lexojnë CSV-të e krijuara nga hapat para tyre. Mund t'i ekzekutoni veçmas ose të hapni `para_procesimi.ipynb` dhe t'i ekzekutoni të gjitha qelizat e tij nga fillimi në fund.

**Pjesa II** (dosja `faza_2/`, pasi të jenë krijuar `listings_clean_full.csv` dhe `listings_features.csv`):

5. **05 · Detektimi univariate:** krijon `dataset/flags_univariate.csv`.
6. **06 · Detektimi multivariate:** krijon `dataset/flags_lof.csv` dhe `dataset/flags_multivariate.csv`.
7. **07 · Mënjanimi dhe eksplorimi:** lexon të dy skedarët e flamujve dhe krijon `dataset/listings_outliers_handled.csv`.

Ekzekutoni **05 → 06 → 07** në këtë rend.

**Pjesa III** mund të ekzekutohet edhe më vete.

8. [**08 · Vizualizimi**](faza_3/08_vizualizimi.ipynb) lexon `dataset/listings_outliers_handled.csv` dhe `dataset/calendar.csv.gz`. Nëse mungon njëri ose të dy skedarët, përdor tabelat e integruara në notebook. Krijon figurat në `faza_3/figures/`, grafikët HTML në `faza_3/interaktive/` dhe tabelat për Tableau në `faza_3/tabelat/`.

## Rezultati kryesor

- `listings.csv.gz`: **91,954 listime × 90 kolona**.
- Integrimi përdor **2,323,969 komente** dhe **33,563,890 rreshta kalendari**; listimet nuk shumëzohen nga bashkimi, sepse këto të dhëna agregohen sipas `listing_id`.
- Pas pastrimit mbeten **59,846 listime**: hiqen 32,049 pa çmim dhe 59 me çmim mbi percentilin 99.9 të llojit përkatës të dhomës.
- `listings_preprocessed.csv` ka **18 kolona** për analizë; `listings_model_ready.csv` ka **62 kolona**: ID, `price`, `price_log`, 48 veti të zgjedhura dhe 11 komponentë PCA.

### Rezultate në grafikë

**Mostrimi sipas llojit të dhomës.** Notebook-u 01 krahason shpërndarjen e llojeve të dhomave në të dhënat origjinale dhe në mostrat e rastësishme, të shtresëzuara dhe sistematike.

<img src="assets/mostrimi_sipas_llojit_te_dhomes.png" alt="Llojet e dhomave në të dhënat origjinale dhe në tri mostra" width="800">

**Çmimi median sipas llojit të dhomës.** Pas pastrimit, çmimi median për `Entire home/apt` është 226.67, ndërsa për `Private room` është 80.00. Grafiku është nga notebook-u 02.

<img src="assets/cmimi_sipas_llojit_te_dhomes.png" alt="Çmimi median për natë sipas llojit të dhomës" width="800">

**Pajisjet e listimeve.** Notebook-u 03 tregon sa shpesh shfaqen vetitë binare të krijuara nga lista e pajisjeve, si Wi-Fi, kuzhina dhe parkimi.

<img src="assets/pajisjet_e_listimeve.png" alt="Përqindja e listimeve me secilën pajisje" width="800">

**Reduktimi i dimensionit me PCA.** Nga 26 veti numerike, 11 komponentë shpjegojnë 82.77% të variacionit. Grafiku është nga notebook-u 04.

<img src="assets/pca_varianca.png" alt="Varianca e shpjeguar nga komponentët PCA" width="800">

## Kufizime të metodës

- Rreshtat pa çmim largohen sepse çmimi është variabla kryesore; analiza e çmimit përfaqëson vetëm listimet me çmim të njohur.
- Vlerat e `bathrooms`, `bedrooms` dhe `beds` që mbeten bosh plotësohen me medianë sipas kapacitetit. Këto janë vlerësime, jo matje origjinale.
- Çmimet mbi percentilin 99.9 të secilit lloj dhome (59 listime) hiqen si të pabesueshme; ky kufi është statistikor, ndaj disa mund të ishin listime të vërteta luksoze. Çmimet mbi percentilin 99 të mbetur vetëm shënohen, nuk fshihen.
- `price_band` është krijuar nga çmimi. Nuk duhet përdorur si hyrje për një model që parashikon çmimin; për të njëjtën arsye duhen përjashtuar `price_quote_*` dhe `estimated_revenue_l365d` (saktësisht çmimi × zënia e vlerësuar).
- Vlerësimet dhe datat e komenteve mbeten bosh për listimet pa komente. Edhe disa vlera të netëve minimale/maksimale mbeten bosh; tabela finale kërkon trajtim të mëtejshëm të këtyre mungesave nëse përdoret për modelim.
- Edhe `price_per_person` është nxjerrë nga çmimi. Përdoret vetëm për përshkrim dhe përjashtohet nga nënbashkësia finale.
- Flamujt e pajisjeve (`has_wifi`, `has_parking` etj.) gjenden me fjalë kyçe në tekstin e lirë të host-eve; shkrime të rralla mund të mos kapen.
- `borough_frequency`, min-max, z-score dhe PCA llogariten mbi të gjitha listimet e disponueshme për qëllimin përshkrues. Për një model parashikues, ndajini fillimisht të dhënat në trajnim/test dhe llogaritni këto statistika vetëm te trajnimi. `listings_model_ready.csv` i ruan vetitë numerike të transformuara, por të pashkallëzuara; komponentët e ruajtur të PCA janë për analizë eksploruese.
- PCA përdor vetëm listimet me të gjitha vlerat numerike (**47,317 nga 59,846**). Komponentët PCA mungojnë për 12,529 listimet e tjera, kryesisht për shkak të mungesës së komenteve ose të disa vlerave të netëve.
- Kufijtë e zgjedhjes së vetive (|ρ| ≥ 0.8 për korrelacionin, mbi 98% për vlerën më të shpeshtë) dhe radha e kolonave brenda grupeve janë zgjedhje të zakonshme, jo rregulla absolute. Me kufij të tjerë, nënbashkësia do të ndryshonte pak.

## Pjesa II · Detektimi i përjashtuesve dhe mënjanimi

Notebook-et e Pjesës II janë në dosjen [`faza_2/`](faza_2/). Hyrja e përbashkët është `dataset/listings_clean_full.csv` (**59,846 listime**), e bashkuar sipas `id` me `distance_to_center_km` nga `dataset/listings_features.csv`. Kolonat numerike të përbashkëta janë `price`, `accommodates`, `bedrooms`, `beds`, `bathrooms`, `minimum_nights` dhe `distance_to_center_km`.

| Notebook-u | Çfarë përmban |
|---|---|
| [05 · Detektimi univariate](faza_2/05_detektimi_univariate.ipynb) | Statistikat përmbledhëse, Z-score, IQR globalisht dhe sipas llojit të dhomës, vizualizimet univariate, krahasimi i metodave dhe `flags_univariate.csv`. |
| [06 · Detektimi multivariate](faza_2/06_detektimi_multivariate.ipynb) | Standardizimi, LOF, K-Means (distanca nga qendra), distanca Mahalanobis, krahasimi i metodave dhe `flags_multivariate.csv`. |
| [07 · Mënjanimi dhe eksplorimi](faza_2/07_menjanimi_dhe_eksplorimi.ipynb) | Bashkimi i flamujve (`flag_count`), kontrolli manual i rasteve, politika hiq/shëno/lër, efekti para dhe pas, eksplorimi multivariant (korrelacioni, kovarianca, pairplot, lloji i dhomës × kapaciteti × lagjja) dhe `listings_outliers_handled.csv`. |

### Detektimi univariate

**Statistikat përmbledhëse.** Çmimi është fort i anuar djathtas: mesatarja është **237 £**, mediana **175 £**, asimetria **8.31** dhe kurtoza **120.75**. Mediana e çmimit sipas llojit të dhomës është **226.67 £** për `Entire home/apt`, **187.50 £** për `Hotel room`, **80 £** për `Private room` dhe **35.71 £** për `Shared room`. Vlerat maksimale `bedrooms` = 30, `bathrooms` = 30, `beds` = 50 dhe `minimum_nights` = 365 janë të dyshimta. Te kolonat kategorike, `Entire home/apt` përbën **67.6%** të listimeve, lagjja më e shpeshtë është Westminster (**13.3%**) dhe 64 nga 84 lloje prone kanë nën 0.1% të listimeve.

**Z-score** (|z| > 3) dhe **IQR** (Q1 − 1.5·IQR, Q3 + 1.5·IQR) aplikohen për secilën kolonë veçmas:

| Kolona | Z-score | IQR global | Të përbashkëta | IQR sipas `room_type` |
|---|---:|---:|---:|---:|
| `price` | 752 | 3,719 | 752 | 4,331 |
| `accommodates` | 678 | 1,394 | 678 | 1,658 |
| `bedrooms` | 1,083 | 3,272 | 1,083 | – |
| `beds` | 814 | 814 | 814 | – |
| `bathrooms` | 719 | 5,240 | 719 | – |
| `minimum_nights` | 404 | 5,271 | 404 | 6,306 |
| `distance_to_center_km` | – | 1,449 | – | – |

- **Z-score kundrejt IQR:** çdo pikë që shënon Z-score e shënon edhe IQR. Kufiri i Z-score për çmimin është **1,085 £**, ndërsa i IQR **548 £**. Përjashtuesit e rrisin vetë devijimin standard: pa 752 pikat e shënuara, devijimi bie nga 283 £ në 165 £ dhe kufiri në 711 £, kështu që do të shënoheshin 1,299 listime të tjera (efekti i maskimit).
- **IQR sipas llojit të dhomës:** kufiri i sipërm i çmimit është **598 £** për `Entire home/apt` dhe **188 £** për `Private room`. Kundrejt IQR global, kjo mënyrë shënon 667 shtëpi të plota më pak dhe 1,272 dhoma private më shumë, sepse krahason çdo listim me listime të të njëjtit lloj.
- **Transformimi logaritmik:** pas `log1p`, asimetria e çmimit bie nga **8.31** në **0.31**. Shumë nga vlerat e larta janë pjesë e bishtit natyral të shpërndarjes, jo gabime.
- **Kolonat diskrete:** IQR shënon shumë te `minimum_nights`, sepse kufiri është 6 netë. Vlerat më të shpeshta mbi të (7, 14, 28 dhe 30 netë) janë qira javore e mujore, jo gabime.
- Gjithsej **16,891 listime (28%)** kanë të paktën një flag univariate. Flag-et nuk janë vendim për heqje: kombinohen me metodat multivariate dhe kontrollohen manualisht te mënjanimi.

**Rezultati:** `dataset/flags_univariate.csv` (59,846 rreshta × 19 kolona), me `id`, `flag_z_<kolona>`, `flag_iqr_<kolona>`, `flag_iqr_<kolona>_by_room`, `flag_univariate_count` dhe `flag_univariate_any` (1 = i shënuar). Ky skedar ruhet në Git që të përdoret drejtpërdrejt te detektimi multivariate dhe mënjanimi.

**Kufizime:**

- Nuk ka etiketa të vërteta anomalie, prandaj nuk llogariten precision ose recall. Numrat tregojnë sa pika shënon secila metodë, jo sa prej tyre janë gabime të vërteta.
- Te `price` dhe `minimum_nights` kufiri i poshtëm i të dy metodave del negativ, kështu që shënohen vetëm vlerat e larta. Përjashtim bën `bathrooms`, ku 540 listime me 0 banjo shënohen si vlera të ulëta.
- `listings_clean_full.csv` i ka të hequra tashmë 59 çmimet mbi percentilin 99.9, prandaj përjashtuesit më ekstremë nuk janë në këtë analizë.
- Metodat univariate nuk kapin kombinime të pazakonta, si një çmim normal për një listim shumë të vogël. Këto i kapin metodat multivariate te notebook-u 06.

### Detektimi multivariate

Notebook-u 06 përdor të njëjtat 7 kolona numerike. Mungesat plotësohen me medianën dhe kolonat standardizohen, që të kenë peshë të krahasueshme në distanca. Për secilën metodë provohen disa parametra dhe zgjidhet një, duke krahasuar rezultatet me indeksin Jaccard.

| Metoda | Parametrat e zgjedhur | Listime të shënuara | Çfarë kap |
|---|---|---:|---|
| **LOF** (Local Outlier Factor) | `n_neighbors` = 20, `contamination` = 1% | 599 | Listime të izoluara **lokalisht** mes fqinjëve të ngjashëm, shpesh me çmim normal (mediana 173 £) |
| **K-Means** (distanca nga qendra e grupit) | K = 4 (metoda e bërrylit), percentili 99 | 599 | Skajet e grupeve: shtëpi shumë të mëdha, çmime mbi 6,000 £, kombinime të pamundura si "dhomë private me 30 dhoma gjumi" |
| **Mahalanobis** | pragu χ² 99% (D² > 18.5) | 2,840 | Kombinime që nuk shkojnë bashkë, sepse e merr parasysh korrelacionin mes kolonave |

- **LOF:** rezultati varet nga `k` (Jaccard 0.49 mes k = 20 dhe k = 35). Me k = 20 metoda mbetet lokale. Me k = 50 fillon t'u ngjajë metodave globale.
- **K-Means:** 4 grupet kanë kuptim të qartë: listime të vogla (2 persona, 121 £), apartamente të mesme (5 persona, 270 £), shtëpi të mëdha (8 persona, 458 £) dhe qira afatgjata (`minimum_nights` mediane 90). K = 4 dhe K = 5 pajtohen shumë (Jaccard 0.92).
- **Mahalanobis kundrejt Euklidianes:** `accommodates`, `bedrooms` dhe `beds` kanë korrelacion 0.77–0.84 mes tyre. Mahalanobis shënon kombinime të pazakonta si "12 persona në 1 dhomë gjumi me 1 shtrat". Distanca Euklidiane shënon shtëpi të mëdha por koherente. Mahalanobis shënon 4.7% në vend të 1% që pritet teorikisht, sepse kolonat nuk kanë shpërndarje normale.
- **Krahasimi:** mbivendosja është e vogël. Jaccard është 0.04 mes LOF dhe K-Means, dhe 0.21 mes K-Means dhe Mahalanobis. 94.4% e listimeve nuk i shënon asnjë metodë, ndërsa 47 i shënojnë të treja. Në pamjen me PCA (63.6% e variancës), K-Means dhe Mahalanobis shënojnë skajet e resë së pikave. LOF shënon pika brenda bërthamës së dendur, prandaj i plotëson dy metodat e tjera dhe nuk i zëvendëson.

**Rezultati:** `dataset/flags_multivariate.csv` me `id`, `LOF_Score`, `flag_lof`, `KMeans_Dist`, `flag_kmeans`, `Mahalanobis_D2` dhe `flag_mahalanobis`.

### Mënjanimi i zbulimeve jo të sakta

Notebook-u 07 i bashkon flamujt e pesë metodave në kolonën `flag_count`: Z-score i çmimit, IQR i çmimit sipas `room_type`, LOF, K-Means dhe Mahalanobis.

- **Shumica e flamujve janë të vetmuar:** 88.9% e listimeve nuk kanë asnjë flamur. Nga 6,625 listime të shënuara, 78% i shënon vetëm një metodë. Vetëm 317 listime (0.53%) kanë 4 ose 5 flamuj.
- **Metodat nuk pajtohen shumë:** Jaccard maksimal është 0.29. Z-score është nënbashkësi e IQR, dhe K-Means nënbashkësi e Mahalanobis. LOF është metoda më e veçantë: 448 nga 599 listimet e saj nuk i shënon asnjë metodë tjetër.
- **Kontrolli manual i 14 rasteve:** 7 janë gabime të dukshme, 4 listime luksoze reale dhe 3 alarme të rreme. Një `flag_count` i lartë nuk mjafton për të dalluar gabimin nga listimi luksoz. I dallon **çmimi për mysafir**: mediana është 1,436 £ te gabimet dhe 231 £ te luksozet. Gabimet kanë gjithashtu 0 vlerësime dhe shpesh minimum 28–90 netë.

**Politika e trajtimit.** Pragu `T` është percentili 99.9 i çmimit për mysafir te listimet pa asnjë flamur (274.96 £).

| Vendimi | Kur | Listime |
|---|---|---:|
| **hiq** | `flag_count` ≥ 2 **dhe** (çmimi për mysafir > `T` me `minimum_nights` ≥ 28, **ose** çmimi për mysafir > 2·`T` pa asnjë vlerësim) | 142 (0.24%) |
| **shëno** (`is_outlier` = 1) | `flag_count` ≥ 2, pa shenja gabimi: listime ekstreme por reale | 1,314 (2.2%) |
| **lër** | `flag_count` ≤ 1 | pjesa tjetër |
| **kufizo** (`price_clipped`) | kolonë shtesë me çmimin e kufizuar në P99 (1,110.85 £); `price` nuk ndryshohet | të gjitha |

Rregullat pajtohen me vendimet manuale në të 14 rastet. Pas heqjes, mediana e çmimit ndryshon pak (175 £ → 174 £). Mesatarja bie nga 237 £ në 232 £, devijimi standard nga 283 £ në 251 £ dhe asimetria nga 8.3 në 7.3. Kur përjashtohen edhe listimet e shënuara, asimetria bie në 1.9. Pra bishti i gjatë vjen kryesisht nga listime luksoze reale, të cilat i mbajmë dhe i shënojmë.

**Rezultati:** `dataset/listings_outliers_handled.csv` (59,704 rreshta × 116 kolona). Kolonat e reja janë `distance_to_center_km`, `flag_count`, `is_outlier`, `price_clipped` dhe `price_per_guest`. Skedari ka rreth 180 MB, prandaj është në `.gitignore` dhe rikrijohet duke ekzekutuar notebook-un 07.

### Eksplorimi multivariant

Eksplorimi përdor të dhënat pa 142 gabimet dhe i përgjigjet pyetjes: **si ndryshon çmimi për natë sipas llojit të dhomës, lagjes dhe kapacitetit?**

- **Korrelacioni dhe kovarianca:** `accommodates` lidhet më fort me çmimin (Pearson 0.49, Spearman 0.69). Distanca nga qendra lidhet negativisht (Spearman −0.39), ndërsa `minimum_nights` pothuajse nuk lidhet me çmimin. Spearman del më i lartë se Pearson, sepse lidhja është monotone por jo lineare. Kovarianca varet nga njësitë matëse: e njëjta lidhje jep −313.7 me distancën në km dhe −313,720 në metra.
- **Pairplot** (mostër me 4,000 listime, `log1p(price)`): çmimi rritet me kapacitetin, dhomat dhe banjot, dhe bie me distancën. Ngjyrat tregojnë ndarjen sipas llojit të dhomës.
- **Lloji i dhomës × kapaciteti:** për të njëjtin kapacitet, shtëpia e plotë kushton 1.7 deri 2 herë më shumë se dhoma private. Për 2 mysafirë, 162 £ kundrejt 84 £. Çmimi rritet me kapacitetin, por çmimi për mysafir bie nga 110 £ në 40 £.
- **Lagjja × lloji i dhomës:** për shtëpi të plotë, mediana shkon nga 314 £ në Westminster deri te 142 £ në Sutton. Mes lagjeve, distanca mediane dhe çmimi median kanë korrelacion Spearman −0.70.

**Përfundimet:**

1. Lloji i dhomës është faktori më i qartë: mediana është 226 £ për shtëpi të plotë, 80 £ për dhomë private dhe 36 £ për dhomë të përbashkët.
2. Kapaciteti e rrit çmimin, por jo proporcionalisht. Listimet e mëdha janë më të lira për person.
3. Lagjja ndikon kryesisht përmes distancës nga qendra.
4. Të tre faktorët veprojnë pothuajse të pavarur. Raporti shtëpi/dhomë private është rreth 2.3–2.9 në shumicën e lagjeve.
5. Trajtimi i përjashtuesve i ruan këto përfundime, sepse hiqen vetëm gabimet e dukshme.

**Kufizime të Pjesës II:**

- Pa etiketa të vërteta anomalie, precision dhe recall nuk mund të llogariten. Rregullat e heqjes janë ndërtuar mbi 14 raste të zgjedhura me dorë.
- Pragjet (1%, percentili 99, χ² 99%, `T`, 28 netë, `flag_count` ≥ 2) janë zgjedhje të arsyeshme, jo rregulla absolute.
- K-Means supozon grupe sferike, ndërsa Mahalanobis supozon shpërndarje normale. Mesatarja dhe kovarianca ndikohen gjithashtu nga vetë përjashtuesit. Një variant robust do të ishte `MinCovDet`.
- Çmimi është një fotografi e një çasti dhe nuk merr parasysh sezonin (`calendar.csv.gz`).

## Pjesa III · Vizualizimi i të dhënave

Materialet e Pjesës III janë në dosjen [`faza_3/`](faza_3/). Shpjegimi i plotë, udhëzimet për Tableau, përfundimet dhe kufizimet janë te [`faza_3/README.md`](faza_3/README.md).

| Skedari | Çfarë përmban |
|---|---|
| [08 · Vizualizimi](faza_3/08_vizualizimi.ipynb) | 13 grafikë statikë sipas tipit të të dhënave (matplotlib, seaborn), 6 grafikë interaktivë (Plotly), vizualizimi shumëdimensional dhe eksporti për Tableau |
| [`faza_3/London_Airbnb_PVDH.twbx`](faza_3/London_Airbnb_PVDH.twbx) | Projekti në [Tableau](https://www.tableau.com/): paneli kryesor dhe paneli shumëdimensional, me 4 parametra dhe të dhënat brenda skedarit |
| [`faza_3/interaktive/`](faza_3/interaktive/) | Harta, kalendari me zgjedhje të lagjes, treemap, çmimi sipas kapacitetit, koordinatat paralele dhe PCA 3D |
| [Prezantimi në PDF](faza_3/PVDH_Pjesa_III_Vizualizimi.pdf) · [PowerPoint](faza_3/PVDH_Pjesa_III_Vizualizimi.pptx) | 22 slajde me rezultatet kryesore, demonstrimet në Plotly dhe Tableau, shtojcat dhe burimet |

Për të parë si ndryshon çmimi sipas lagjes, hapni [grafikun e kapacitetit](faza_3/interaktive/04_kapaciteti.html) në shfletues pasi ta shkarkoni. Zgjidhni dy vende dhe krahasoni banesat e plota. Mediana për natë është **214 £ në Westminster** dhe **80,50 £ në Sutton**.

## Kontribuesit

- [Alketa Zekaj](https://github.com/AlketaZekaj)
- [Yllka Berisha](https://github.com/yllkeberisha)
- [Zana Ademi](https://github.com/Zanaad)
