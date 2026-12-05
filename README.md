# My LBDD Project - BRAF V600E

Hi, I am Ram Pandey. I am from Bioinformatics background.
I made this project to learn how drug discovery works in real life, specially LBDD.

Target I selected is BRAF V600E. This is related to melanoma / cancer.
I selected this because Vemurafenib and Dabrafenib like drugs already work on this target, so I wanted to find new molecules like them.

![Workflow](Workflow.png)

## What I Used

- Maestro (Schrodinger 2020-3)
- LigPrep, Phase, QikProp
- PubChem for downloading molecules

My laptop is normal, no GPU, so I did everything on CPU only.

## How I Did - Step by Step

### Step 1 - Dataset
I downloaded 10 known BRAF inhibitors from PubChem.
Names are - Vemurafenib, Dabrafenib, Encorafenib, Sorafenib, PLX4720, SB590885, RAF265, GDC-0879, LY3009120, TAK-632.
All files are in 01_Dataset/Active folder.

### Step 2 - LigPrep
I did LigPrep on these 10. After LigPrep, 10 became 28 forms.
Setting was OPLS3e, pH 7.0.

### Step 3 - Pharmacophore
I made pharmacophore model on Vemurafenib only, single ligand model.
Hypothesis_1 came, with 6 features - A1, A2, D6, H9, H10, R13.

![Pharmacophore With Molecule](02_Pharmacophore/BRAF_Pharmacophore_With_Molecule.png)
![Pharmacophore Model](02_Pharmacophore/BRAF_Pharmacophore_Model.png)

### Step 4 - Screening
I downloaded 100 similar molecules from PubChem (similar to CID 44462760).
Then I did LigPrep on them and screened with my pharmacophore model.
I kept 4 out of 6 features match. After screening, I got Top 6 hits.

### Step 5 - QikProp (ADMET)
This part was little difficult for me. First time I did QikProp, only 1 came, not 6.
Because I had selected entries but not included them in Workspace.
After I understood selected vs included difference, I did again and then 6 came.
So I learned this also.

QikProp gave full ADMET for 6 hits.

## Final Result

![Result Chart](03_Screening/Result_Chart_Pastel.png)

| Hit | PubChem CID | Fitness | #stars | RuleOfFive | QPlogPo/w | QPPCaco | QPlogHERG | Oral % |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Hit 1 | 156441743 | 2.533 | 0 | 1 | 3.006 | 45.434 | -7.351 | 61.251% |
| Hit 2 | 154954789 | 2.486 | 1 | 1 | 4.158 | 197.899 | -7.493 | 79.435% |
| Hit 3 | 146869350 | 2.481 | 1 | 1 | 2.661 | 40.207 | -7.341 | 58.284% |
| Hit 4 | 57989782 | 2.466 | 2 | 2 | 5.408 | 1122.110 | -6.778 | 87.285% |
| Hit 5 | 154954776 | 2.434 | 2 | 2 | 6.034 | 1450.922 | -7.716 | 92.947% |
| Hit 6 | 156441728 | 2.389 | 0 | 1 | 1.487 | 4.684 | -8.295 | 34.694% |

## My Best Lead - Hit 1

I selected Hit 1 as best lead.

![Hit 1 Structure](03_Screening/Hit1_2D_Structure.png)

- PubChem CID: 156441743
- Fitness: 2.533, highest among all 6
- #stars: 0, means no major problem
- RuleOfFive: 1, because MW is 546, little more than 500, but for BRAF this is okay
- QPlogPo/w: 3.006, ideal
- Oral Absorption: 61.251%
- Atoms: 59, Residues: 1
- Class: Dabrafenib Analogue, Thiazole Sulfonamide type

Why I selected Hit 1 and not Hit 5, even though Hit 5 oral is 92%?
Because Hit 5 has #stars 2 and RuleOfFive 2, and QPlogPo/w 6.034 is too high. So Hit 1 is more balanced and safe.

Full IUPAC names of all 6 hits are in 03_Screening/Hit_Molecules_IUPAC_Names.txt file.

## Files in This Project

- Workflow.png - My workflow
- 02_Pharmacophore/ - Pharmacophore model photos
- 03_Screening/Screening_Results.png - Screening table
- 03_Screening/Result_Chart_Pastel.png - Chart I made for comparison
- 03_Screening/Hit1_2D_Structure.png - Hit 1 structure
- 03_Screening/Top_6_Hits.sdfgz - Top 6 hits
- 03_Screening/QikProp_Results.csv - Full QikProp data, all columns
- 03_Screening/QikProp_Results_Clean.xlsx - Clean table, only 7 important columns, easy to read
- 03_Screening/Hit_Molecules_IUPAC_Names.txt

## What I Learned

- How to make pharmacophore model
- How screening works
- Difference between selected and included in Maestro, this was my mistake first time
- How to check ADMET with QikProp
- How to select best lead, not only by one value but by balancing all values

This project is not perfect, but I tried to do it step by step properly.

---
Ram Pandey
Bioinformatics / Computational Biology
GitHub: ram-pandey-bioinformatics
Email: ram.pandey.bioinfo@gmail.com
