# Hi, I'm Amit Rao 👋

**Student · Builder · Athlete** — Leigh High School, San Jose · Class of 2028

I'm a high school student interested in **data science, bioinformatics, and biomedical engineering** — using Python to find the story in data, from city crash records to cancer genomes. Outside of code, I compete in water polo year-round and co-run a small streetwear brand.

---

## 📊 Data Science Projects

### [License-Plate Cameras in Santa Clara County](https://github.com/amitbrao/santa-clara-alpr-cameras)
Where the county's automated license-plate cameras are, who lives near them, and how police report using the data.
**[▶ Live dashboard](https://santa-clara-alpr.streamlit.app/)**
- Matched **1,303 OpenStreetMap ALPR cameras** (90% Flock Safety) to **Census block groups** for income and race/ethnicity
- **68% of residents** in the lowest-income fifth of neighborhoods live within 500 m of a camera, vs **36%** in the highest (San Jose: 77% vs 33%)
- The gap stays at **~25 points** after adjusting for density, street length, highway access and city (bootstrap 95% intervals)
- Police transparency portals: **8.4 million vehicles** logged in 30 days; sharing lists of up to **352 agencies**, all in California
- Interactive **Streamlit dashboard** with a camera map, neighborhood charts and police-use data
- **24 automated tests** · Python · pandas · Shapely · Plotly · Streamlit

### [Wildfire Smoke in Santa Clara County](https://github.com/amitbrao/bay-area-wildfire-smoke)
How wildfire smoke changed Santa Clara County's air quality over 15 years.
**[▶ Live dashboard](https://santa-clara-smoke.streamlit.app/)**
- Combined **EPA daily PM2.5 data (2010–2024, 21 Bay Area monitors)** with NOAA satellite smoke maps to label smoke days
- Smoke days rose from **3.3 a year (2010–2016) to 23.5 a year (2017–2024)**
- Smoke days were **31 of the 37 days** over EPA's daily PM2.5 limit
- Underlying air got 11% cleaner, but smoke cancelled the gain; in 2018 and 2020 smoke alone pushed the county over the annual standard
- Interactive **Streamlit dashboard** with timelines, seasonal patterns and a monitor map
- **28 automated tests** · Python · pandas · Shapely · Plotly · Streamlit

### [San Jose Traffic Safety](https://github.com/amitbrao/san-jose-traffic-safety)
Who is killed or seriously injured in San Jose traffic crashes, and when and where it happens.
- Downloaded **56,555 crashes (2015–2025)** from the City of San Jose open data API, paging 2,000 records at a time
- Pedestrians and motorcyclists are **7% of crashes but 39%** of those where someone is killed or seriously injured
- The city's 31 Vision Zero safety corridors (~150 miles of road) account for **57% of fatal crashes**
- Logistic regression (statsmodels) ranks the risk factors with 95% confidence intervals; ROC AUC 0.79 on held-out crashes
- Maps, heatmaps and charts, plus an honest list of limitations
- **20 automated tests** · Python · pandas · statsmodels · matplotlib

### [Cancer Type Classifier](https://github.com/amitbrao/cancer-type-classifier)
Predicts which of five cancers a tumor is from its gene activity.
- **801 TCGA tumors × 20,531 genes** (breast, colon, kidney, lung, prostate)
- Compared four models with 5-fold stratified cross-validation, using pipelines so no information leaks from test data
- Best model scored **161 of 161** held-out tumors correctly; a sparse model reached 98.8% using only **32 genes**
- Includes a demo of how data leakage inflates scores
- **12 automated tests** · Python · scikit-learn · pandas

---

## 🧬 Bioinformatics Projects

### [DNA Sequence Analyzer](https://github.com/amitbrao/dna-sequence-analyzer)
A Python CLI toolkit for analyzing DNA sequences from FASTA files.
- FASTA parser with multi-sequence support
- GC content calculator with sliding-window visualization and GC skew
- Open Reading Frame finder across all 6 reading frames with full codon translation
- Needleman-Wunsch pairwise alignment to detect SNPs and classify mutations (transitions vs. transversions)
- Validated on human and mouse BRCA1 gene fragments — detected a T→C transition at position 44 (99.51% identity)
- **48 automated tests** · Python · Biopython

### [CRISPR Guide RNA Designer](https://github.com/amitbrao/crispr-guide-designer)
A Python CLI tool for designing and scoring CRISPR-Cas9 guide RNAs.
- SpCas9 PAM site detection (NGG) on both DNA strands
- gRNA filtering by GC content (40–70%), homopolymer runs, and poly-T stretches
- On-target activity scoring using position-specific weights (Doench et al. 2014, Rule Set 1)
- Off-target risk estimation via seed-region mismatch analysis
- Validated on human VEGFA and EMX1 gene targets from landmark CRISPR studies
- **53 automated tests** · Python

---

## 🔬 Research & Programs

| Year | Program | Focus |
|------|---------|-------|
| Jul 2026 | **Biomedical Engineering Summer Program** — Case Western Reserve University | Biomedical research & engineering design |
| Jul 2025 | **Computational Biology Research Camp** — Scripps Research Institute (via miRCore) | Bioinformatics & data analysis |
| Jan 2025 | **Polygence Pod: Cancer Immunotherapy** | Hallmarks of cancer, T cell activation, checkpoint inhibitors, adoptive cell therapies |

---

## 🛠 Skills

**Technical:** Python · pandas · scikit-learn · statsmodels · Streamlit · Plotly · Geospatial Analysis · Machine Learning · Data Visualization · JavaScript · Bioinformatics · Biochemistry · Molecular Biology · Robotics & Circuitry

**Other:** Entrepreneurship · Brand Design · Team Leadership · Strategic Thinking

---

## 🏊 Beyond the Screen

- **Water Polo** — Driver/Wing, Leigh High School Varsity + Club · Most Improved Player (2024) · Regional Finalists (2024) · JV Captain (2023)
- **Apparel Brand** — Co-Founder & Design Lead since 2023
- **Infinity Club** — Advanced mathematics, Leigh High School

---

## 📬 Get in Touch

- Email: [amitrao2010@gmail.com](mailto:amitrao2010@gmail.com)
- Website: https://amitrao.duckdns.org/
