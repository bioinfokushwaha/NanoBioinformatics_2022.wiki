Homology modelling is the technique used to predict atomic structural models of a protein. The homology modelling uses the amino acid sequences of the target protein and experimentally determined the structure of a related homologous protein (termed ‘template’). The premise of homology modelling is the identification of one or more existing protein structures that are most likely to match the structure of the query sequence, as well as the creation of an alignment that correlates the residues in the query sequence to those in the template sequence. Previous studies have shown that protein structures are more conserved than protein sequences amongst homologues.

## Task I: Homology-based protein structure Modelling
Here, we taken example of an insect tubulin protein for which no experimental structure has not been determined (‘ABF21498.1’ corresponds to the protein sequence of the tubulin we will model today).

### 1.  Extraction of protein sequence from NCBI Database
a)  Go to NCBI server (https://www.ncbi.nlm.nih.gov/) → Select protein database → Search for the accession no ABF21498.1
<br>
b) Click on FASTA and copy the protein sequence.
<br>

[[ https://github.com/bioinfokushwaha/NanoBioinformatics_2022/blob/master/Image/Hfig1.png ]]
<br>


### 2. 3D structure prediction of query sequence
a) Go to SWISS-Model server (https://swissmodel.expasy.org/). 

b) Click on ‘Start Modelling’ → Paste the query protein sequence → Click on ‘Search For Templates’.  It will take sometimes
c) Select the best template → Click on ‘Build Models’
<br>
<br>
[[https://github.com/bioinfokushwaha/NanoBioinformatics_2022/blob/master/Image/Hfig3.png]]
<br>
<br>
[[https://github.com/bioinfokushwaha/NanoBioinformatics_2022/blob/master/Image/Hfig4.png]]

```
Note: It will take sometimes. SWISS-Model will predict structure of query protein sequence, based on the structure of selected template sequence. 
```
d) Download the predicted model in PDB format by clicking on ‘Model 01’

e) Click on ‘Structure Assessment’ for the evaluation of the predicted model
<br>

[[https://github.com/bioinfokushwaha/NanoBioinformatics_2022/blob/master/Image/Hfig6.png]]

<br>

f) Evaluated the predicted structure with standard indicator of MolProbity results.

[[https://github.com/bioinfokushwaha/NanoBioinformatics_2022/blob/master/Image/Hfig8.png]]


## Task 2: Protein-Ligand docking using HDOCK server

In this exercise, HDOCK server will be used to predict the binding complexes between two molecules.

### 1. Retrieve  the ligand structure
1. Download the ligand structure file in PDB format from the following link 
https://drive.google.com/file/d/1CpoeozDJ1r45JBMPzdcAVC7ZBsH0iIxV/view?usp=sharing

2. Go to HDOCK server (http://hdock.phys.hust.edu.cn/)

3. Upload the predicted protein structure (Receptor) and ligand molecule in PDB format and click on submit button

[[https://github.com/bioinfokushwaha/NanoBioinformatics_2022/blob/master/Image/Hfig9.png]]

4. HDOCK server will take a few minutes and produce the docking results. As results, HDOCK server will provide top 10 predictions for the binding between the ligand and the protein. The first model represents the best model of binding between the two molecules we provided, as predicted by HDOCK

[[https://github.com/bioinfokushwaha/NanoBioinformatics_2022/blob/master/Image/Hfig10.png]]


