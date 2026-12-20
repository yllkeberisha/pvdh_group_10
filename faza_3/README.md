# Pjesa III · Vizualizimi i të dhënave

**Pyetja:** Si ndryshon çmimi për natë i listimeve Airbnb në Londër sipas llojit të dhomës, lagjes dhe kapacitetit?

Të dhënat janë nga [Inside Airbnb](https://insideairbnb.com/get-the-data/), snapshot-i i Londrës i 17 shtatorit 2026. Pjesa III vazhdon nga tabela `dataset/listings_outliers_handled.csv` e Pjesës II dhe paraqet të dhënat sipas tipit, në formë statike dhe interaktive, si dhe në shumë dimensione. Projekti në softuer është bërë me [Tableau](https://www.tableau.com/).

| Faza | Përzgjedhja | Listime |
|---|---|---:|
| Burimi | Listimet e Londrës | 91 954 |
| I | Hiqen 32 049 raste pa çmim dhe 59 mbi percentilin 99,9 sipas llojit | 59 846 |
| II | Përjashtohen 142 raste të dyshimta sipas rregullave të notebook-ut 07 | 59 704 |
| III | Analizohen të gjitha listimet e mbetura, përfshirë 1 314 të shënuara si ekstreme | 59 704 |

## Prezantimi

[Lexoni PDF-në](PVDH_Pjesa_III_Vizualizimi.pdf) ose [shkarkoni prezantimin në PowerPoint](PVDH_Pjesa_III_Vizualizimi.pptx). Të dy versionet kanë 22 slajde dhe mund të hapen pa ekzekutuar notebook-un.

| Slajdet | Përmbajtja |
|---|---|
| 1–3 | Pyetja e analizës, përzgjedhja e listimeve dhe zgjedhja e grafikëve |
| 4–12 | Çmimet sipas llojit të dhomës, kapacitetit dhe vendndodhjes, si dhe disponueshmëria gjatë vitit |
| 13–16 | Demonstrimi i [grafikut treemap në Plotly](interaktive/03_treemap.html) dhe i [dy paneleve në Tableau](London_Airbnb_PVDH.twbx) |
| 17–18 | Krahasimi i grafikëve statikë me ata interaktivë dhe përgjigjja ndaj pyetjes kryesore |
| 19–22 | Tri shtojca për medianën, koordinatat paralele dhe PCA-në, si dhe burimet |

## Materialet e analizës

| Skedari | Çfarë përmban |
|---|---|
| [08 · Vizualizimi](08_vizualizimi.ipynb) | Përgatitja e të dhënave dhe ndikimi i rasteve ekstreme, 13 grafikë statikë sipas tipit (matplotlib, seaborn), 6 grafikë interaktivë (Plotly), vizualizimi shumëdimensional, krahasimi statik/interaktiv dhe eksporti për Tableau |
| [`London_Airbnb_PVDH.twbx`](London_Airbnb_PVDH.twbx) | Projekti në Tableau: 2 panele dhe 9 fleta. Të dhënat janë brenda skedarit si ekstrakte `.hyper` |
| [`interaktive/`](interaktive/) | 6 grafikë HTML nga Plotly, që hapen në shfletues edhe pa internet |

### Grafikët interaktivë

Shkarkoni skedarin HTML nga GitHub dhe hapeni në shfletues. Për të ndjekur shembullin e slajdit 13, hapni [03_treemap.html](interaktive/03_treemap.html) dhe klikoni mbi **Westminster**. Mediana për natë për të gjitha llojet e dhomave është 280 £. Brenda lagjes mund të krahasoni banesat e plota (314 £) me dhomat private (125,50 £).

| Skedari | Çfarë mund të bëjë përdoruesi |
|---|---|
| [01_harta_interaktive.html](interaktive/01_harta_interaktive.html) | Zmadhon hartën e 59 704 listimeve, sheh detajet me miun dhe fsheh llojet e dhomës nga legjenda |
| [02_kalendari_interaktiv.html](interaktive/02_kalendari_interaktiv.html) | Zgjedh njërën nga 33 lagjet dhe periudhën e disponueshmërisë |
| [03_treemap.html](interaktive/03_treemap.html) | Hap një lagje për të parë llojet e dhomës dhe çmimin median |
| [04_kapaciteti.html](interaktive/04_kapaciteti.html) | Lëviz shiritin nga dy në tetë vende dhe krahason lagjet |
| [05_koordinata_paralele.html](interaktive/05_koordinata_paralele.html) | Filtron 3 000 listime duke tërhequr mbi boshtet |
| [06_pca_3d.html](interaktive/06_pca_3d.html) | Rrotullon PCA në 3D dhe krahason rastet e shënuara në Pjesën II |

## Si të rikrijohen grafikët

1. Ndiqni [udhëzimet e instalimit](../README.md#si-të-filloni) për të krijuar mjedisin Python dhe për të nisur JupyterLab.
2. Hapni [08_vizualizimi.ipynb](08_vizualizimi.ipynb) dhe ekzekutoni të gjitha qelizat me **Run → Run All Cells**.

Notebook-u mund të ekzekutohet pa shkarkuar të dhëna. Për të përdorur rezultatet e Pjesës II dhe kalendarin origjinal, vendosni `listings_outliers_handled.csv` nga notebook-u 07 dhe `calendar.csv.gz` në dosjen `dataset/`. Nëse mungon të paktën njëri skedar, notebook-u përdor tabelat e integruara.

Pas ekzekutimit, në dosjen `faza_3/` do të gjeni 13 figura PNG në `figures/`, 6 grafikë HTML në `interaktive/` dhe dy tabelat për Tableau në `tabelat/` (`viz_listings.csv` dhe `viz_calendar.csv`).

Me paketën `tableauhyperapi` (`pip install tableauhyperapi`), notebook-u rikrijon edhe ekstraktet `.hyper`. Paketa nuk është në `requirements.txt`; pa të, qeliza vetëm njofton dhe notebook-u vazhdon.

## Paneli në Tableau

Skedari hapet me Tableau Desktop ose me versionin falas [Tableau Public](https://public.tableau.com/app/discover). Është ruajtur me Tableau Public 2026.3.

- **Paneli kryesor:** harta e listimeve, çmimi median sipas lagjes, disponueshmëria ditore dhe histogrami i çmimit.
- **Paneli shumëdimensional:** grafiku me flluska i lagjeve (5 dimensione), matrica lagjja × lloji i dhomës, çmimi sipas kapacitetit dhe sipas statusit Superhost.
- **Parametrat:** lloji i dhomës, lagjja, çmimi maksimal dhe listimet ekstreme (Përfshi/Përjashto) filtrojnë njëkohësisht pamjet.
- **Veprimet:** klikimi mbi një lagje filtron hartën dhe histogramin; kalimi me miun mbi një lloj dhome ose lagje e thekson në fletët e tjera.

Kalendari merr vetëm filtrat e lagjes dhe të llojit të dhomës. Çmimi maksimal dhe rastet ekstreme filtrojnë vetëm pamjet e listimeve. Ngjyrat e llojeve të dhomës janë të njëjta në notebook, në Tableau dhe në prezantim.

## Vizualizimi sipas tipit të të dhënave

| Tipi | Kolonat | Grafiku |
|---|---|---|
| Numerik i vazhdueshëm | `price` | Histogram dhe densitet (KDE) në shkallë log |
| Numerik diskret | `accommodates` | Shtylla për çdo vlerë |
| Kategorik nominal | `room_type`, `borough` | Shtylla të renditura sipas vlerës dhe matricë çmimesh |
| Kategorik ordinal | `price_band`, `stay_type` | Shtylla 100% në rendin natyral |
| Binar | `host_is_superhost`, `is_outlier` | Krahasim i dy grupeve, filtër në Tableau |
| Gjeografik | `latitude`, `longitude` | Hartë me pika dhe hexbin i çmimit median |
| Kohor | `date` (kalendari) | Vijë kohore me mesatare 7-ditore |
| Shumëdimensional | disa kolona njëkohësisht | Matricë, panele të ndara, grafik me flluska, koordinata paralele, PCA |

## Statik kundrejt interaktiv

| | Statik (matplotlib, seaborn) | Interaktiv (Plotly, Tableau) |
|---|---|---|
| Qëllimi | Një mesazh i fiksuar | Eksplorim nga lexuesi |
| Kontrolli | Autori zgjedh pamjen | Filtra, zmadhim, tooltip |
| Përdorimi | Raport, PDF, slajde | Shfletues, Tableau |
| Kufizimi | Nuk tregon detajet e një listimi | Kërkon shfletues ose softuer |

## Përfundimet

1. **Lloji i dhomës.** Për dy mysafirë në Londër, mediana është 162 £ për banesë të plotë dhe 84,33 £ për dhomë private (raporti 1,92). Për të gjitha kapacitetet raporti është 2,83, sepse banesat e plota kanë zakonisht më shumë vende.
2. **Vendndodhja.** Për banesë të plotë me dy vende, mediana është 214 £ në Westminster dhe 80,50 £ në Sutton (1 487 dhe 50 listime). Korrelacioni Spearman mes distancës nga Charing Cross dhe çmimit është −0,39 për listimet individuale dhe −0,85 për medianat e 33 lagjeve.
3. **Kapaciteti.** Për banesat e plota, mediana për natë rritet nga 162 £ për dy vende në 369 £ për tetë, ndërsa kostoja për person bie nga 81 £ në rreth 46 £.
4. **Qëndrueshmëria.** Nëse përjashtohen edhe 1 314 rastet e shënuara, mediana e përgjithshme bie vetëm 3,06 £.
5. **PCA.** Tre komponentë ruajnë 81% të variancës së 7 vetive numerike. PC1 përfaqëson madhësinë e listimit.

## Kufizime

- Kalendari nuk e dallon rezervimin nga bllokimi nga hosti, prandaj disponueshmëria nuk mat rezervimet. Krahasimet përdorin 360 ditët ku shfaqet çdo listim.
- Disa grupe janë të vogla (p.sh. 50 banesa të plota për dy në Sutton), prandaj numri i listimeve jepet pranë medianës.
- Çmimet janë ato që kërkojnë hostët, jo ato që paguajnë mysafirët.
- Grafikët HTML e përfshijnë Plotly brenda skedarit (5–10 MB secili). Kjo i bën më të mëdhenj, por hapen pa internet.

## Burimet

- [Inside Airbnb · të dhënat e Londrës](https://insideairbnb.com/get-the-data/)
- [Tableau Public](https://public.tableau.com/app/discover) dhe [Tableau AI Pulse · demo](https://www.tableau.com/watch/tableau-ai-pulse-demo)
- [Plotly për Python](https://plotly.com/python/)
- [matplotlib](https://matplotlib.org/) dhe [seaborn](https://seaborn.pydata.org/)
- [scikit-learn · PCA](https://scikit-learn.org/stable/modules/generated/sklearn.decomposition.PCA.html)
