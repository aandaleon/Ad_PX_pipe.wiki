This page describes and provides examples of the various data formats that are used in Ad_PX_pipe. All examples come from a randomized phenotype/covariate run of AFR, the included sample data.

### PLINK binary genotype file: bim (AMR.bim)
* **Rows**: SNPs
* **Columns** (no header): chromosome number, rs id, distance in centimorgans, base pair positions, effect allele, reference allele
* **Delimiter**: tab-delimited
```
1       rs141149254     0       54490   A       G
1       rs62637815      0       59040   C       T
1       rs3131979       0       726944  C       G
1       rs61770163      0       732032  C       A
1       rs144022023     0       732801  G       A
```

### PLINK binary genotype file: .fam (AMR.fam)
* **Rows**: individuals
* **Columns** (no header): family ID, individual ID, paternal ID, maternal ID, sex code, phenotype value
* **Delimiter**: tab-delimited
```
PR01 HG00551 0 0 0 1
PR02 HG00553 0 0 0 1
PR02 HG00554 0 0 0 1
PR03 HG00637 0 0 0 1
PR03 HG00638 0 0 0 1
```

### Phenotype file, with IDs (pheno_wIID.txt)
* **Rows**: individuals 
* **Columns** (header): family ID, individual ID, phenotypes
* **Delimiter**: tab-delimited
```
FID     IID     pheno1  pheno2
PR01    HG00551 -0.445778264836677      -0.451719863883098
PR02    HG00553 -1.2058565689643        0.686375823209339
PR02    HG00554 0.04112631384569        1.39172368680353
PR03    HG00637 0.639388407571143       -1.45020126385166
```

### Phenotype file, without IDs (pheno_wIID.txt)
* **Rows**: individuals 
* **Columns** (no header): phenotypes
* **Delimiter**: tab-delimited
```
-0.445778264836677      -0.451719863883098
-1.2058565689643        0.686375823209339
0.04112631384569        1.39172368680353
0.639388407571143       -1.45020126385166
-0.786554355912735      0.613811164016987
```

### Covariate file, with IDs (covar_wIID.txt)
* **Rows**: individuals 
* **Columns** (header): family ID, individual ID, covariates
* **Delimiter**: tab-delimited
```
FID     IID     covar
PR01    HG00551 1
PR02    HG00553 0
PR02    HG00554 0
PR03    HG00637 0
```

### Covariate file, without IDs (covar_woIID.txt)
* **Rows**: individuals 
* **Columns** (no header): covariates
  * Note, the column of 1's was added for downstream ease with GEMMA
* **Delimiter**: tab-delimited
```
1       1
1       0
1       0
1       0
1       1
```

### Phenotype names (pheno_names.txt)
* **Rows**: names of phenotypes, which are the column names for pheno_wIID.txt without FID and IID
* **Columns** (no header): NA
* **Delimiter**: NA
```
pheno1
pheno2
```

### Relatedness matrix, without IDs (relatedness_woIID.txt)
* **Rows**: individuals
* **Columns** (no header): individuals
* **Delimiter**: tab-delimited
```
0.5     -0.0035 -0.0027 -0.0021 -0.0065 
-0.0035 0.5     -0.0047 -0.0014 0.0071  
-0.0027 -0.0047 0.5     8e-04   -0.0072 
-0.0021 -0.0014 8e-04   0.5     0.0046  
-0.0065 0.0071  -0.0072 0.0046  0.5     
```

### Principal components (kingpc.ped)
* **Rows**: individuals
* **Columns** (no header): family ID, individual ID, paternal ID, maternal ID, sex code, phenotype value, PC1, PC2...
* **Delimiter**: tab-delimited
```
CLM01 HG01119 0 0 0 1 0.0470 0.0682 
CLM02 HG01121 0 0 0 1 0.0113 0.0296 
CLM02 HG01122 0 0 0 1 0.0288 0.0261 
CLM03 HG01112 0 0 0 1 0.0608 0.0789 
CLM03 HG01113 0 0 0 1 0.0134 0.0589 
```

### PrediXcan dosage (dosages/chr22.txt.gz)
* **Rows**: SNPs
* **Columns** (no header): chromosome number, rs id, base pair position, effect allele, other allele, effect allele frequency, individual 1 dosage, individual 2 dosage...
* **Delimiter**: tab-delimited
```
22 rs3001810 16058766 G A 0.3203 1 0
22 rs1807458 16071624 G A 0.2969 1 0
22 rs2334338 16143946 G A 0.0625 0 1
22 rs2019546 16155259 G A 0.1438 0 1
22 rs372779614 16212480 T C 0.04844 0 0
```

### GEMMA BIMBAM (BIMBAM/chr22.txt.gz)
* **Rows**: SNPs
* **Columns** (no header): rs id, effect allele, reference allele, individual 1, individual 2...
* **Delimiter**: tab-delimited
```
rs3001810       G       A       1       0
rs1807458       G       A       1       0
rs2334338       G       A       0       1
rs2019546       G       A       0       1
rs372779614     T       C       0       0 
```

### GEMMA SNP annotation (anno/anno22.txt)
* **Rows**: SNPs
* **Columns** (no header): rs id, base pair positions, chromosome number
* **Delimiter**: tab-delimited
```
rs3001810       16058766        22
rs1807458       16071624        22
rs2334338       16143946        22
rs2019546       16155259        22
rs372779614     16212480        22
```

### GEMMA covariate file (GEMMA_covars.txt)
* **Rows**: individuals
* **Columns** (no header): intercept, covariate 1, covariate 2...
* **Delimiter**: tab-delimited
```
1       1       0.047   0.0682  -0.0771 0.014   -0.0134
1       0       0.0113  0.0296  -0.0445 4e-04   -0.0057
1       0       0.0288  0.0261  -0.0178 -0.0206 -0.0049
1       0       0.0608  0.0789  -0.0781 0.0013  -0.0091
1       1       0.0134  0.0589  -0.086  -0.0058 -0.0038
```


