If the user formatted their data correctly, almost everything can be run with default. If the scripts do not work, the user should format their data correctly according to formats delineated [here](https://github.com/aandaleon/Ad_PX_pipe/wiki/Data-Formats). All data folders/hierarchies, as well as file names, should be formatted **exactly** like those in `/home/angela/Ad_PX_pipe/`. ***Look in there and in the wiki before asking me what the input/output should look like.***

### 00_simulate_pheno_covar.R
* **Purpose**: make randomized phenotypes and covariates
* **Simple input**: PLINK binary genotype file
* **Output**: phenotype file, with IDs, phenotype file, without IDs, covariate file, with IDs, covariate file, without IDs, and phenotype names
* **Example**: `Rscript 00_simulate_pheno_covar.R --bfile AMR`
* **Options**:
   * (--bfile) PLINK binary genotype file

### 02_related_matrix_PCs.R
* **Purpose**: make relatedness matrix and calculate principal components
* **Simple input**: PLINK binary genotype file
* **Output**: relatedness matrix, without IDs and principal components
* **Example**: `Rscript 02_relate_matrix_PCs.R --bfile AMR`
* **Options**:
  * (--bfile) PLINK binary genotype file
  * (--king; default = /home/angela/px_his_chol/KING_LAPACK/king-offline) KING executable

### 05a_PrediXcan_dosages_to_GEMMA.py
* **Purpose**: convert PrediXcan dosages to GEMMA BIMBAM genotypes
* **Simple input**: PrediXcan dosages, in the folder `dosages/`
* **Output**: GEMMA BIMBAM, in the folder `BIMBAM/`, and GEMMA SNP annotation, in the folder `anno/`
* **Example**: `python 05a_PrediXcan_dosages_to_GEMMA.py --dosage_suffix .txt.gz`
* **Options**:
  * (--dosage_suffix; default = .maf0.01.r20.8.dosage.txt.gz) Suffix of dosages

### 05b_make_GEMMA_covars.R
* **Purpose**: make covariance file from known covariate and KING PCs
* **Simple input**: Number of principal components to include
* **Output**: GEMMA covariates
* **Example**: `Rscript 05b_make_GEMMA_covars.R --pcs_num 5`
* **Options**:
  * (--covar) Covariance file (w/o IDs)
  * (--pcs_file; default = kingpc.ped) Principal components file created by KING
  * (--pcs_num; default = 5) Number of principal components to include in covariates file
  * (--output; default = GEMMA_covars.txt) Name of output file to be used in GEMMA

### 05c_GEMMA_wrapper.py
* **Purpose**: run GEMMA in either a loop of chromosomes (SNPs, --GWAS) or tissues (genes, --pred_exp)
* **Simple input**: GEMMA BIMBAM in `BIMBAM/` or PrediXcan pseudo-genotype in `pred_exp_GEMMA/`, GEMMA SNP annotation in `anno/`, relatedness matrix without IDs, phenotypes without IDs, GEMMA covariates, phenotype names, and flag for GWAS or predicted expression analysis 
* **Output**: Linear mixed model output in `output/`
* **Examples**: 
  * `python 05c_GEMMA_wrapper.py --GWAS`
  * `python 05c_GEMMA_wrapper.py --pred_exp`
* **Options**: 
  * (--GWAS) For GWAS-GEMMA
  * (--pred_exp) For “hacked” GEMMA; run only one of these two flags at a time

### 06_make_pred_exp.py
* **Purpose**: calculate predicted gene expressions in PrediXcan using GTEx and MESA models
* **Simple input**: PrediXcan dosages in `dosages/`
* **Output**: Predicted expression files in `pred_exp/`
* **Example**: `python 06_make_pred_exp.py`
* **Options**:
  * (--PrediXcan_path; default = /usr/local/bin/PrediXcan.py) Path to PrediXcan executable
  * (--dosages_path; default = dosages/) Path to PrediXcan dosages
  * (--MESA_prefix; default = /home/lauren/files_for_revisions_plosgen/en_v7/dbs/) Prefix of all MESA models
  * (--MESA_suffix; default = _imputed_10_peer_3_pcs_2.db) Suffix of all MESA models
  * (--GTEx_prefix; default = /home/wheelerlab3/Data/PrediXcan_db/GTEx-V6p-HapMap-2016-09-08/TW_) Prefix of all GTEx models
  * (--GTEx_suffix; default = _0.5.db) Suffix of all GTEx models 

### 07a_convert_PrediXcan_to_GEMMA.py
* **Purpose**: convert predicted expression to GEMMA-style pseudo-genotypes
* **Input**: Predicted expression in `pred_exp/`
* **Output**: PrediXcan pseudo-genotype in `pred_exp_GEMMA/`
* **Example**: `python 07a_convert_PrediXcan_to_GEMMA.py`
* **Options**:
  * (--pred_exp_prefix; default = pred_exp/)  Prefix of PrediXcan predicted expression
  * (--output_prefix; default = pred_exp_GEMMA/) Prefix of pseudo-genotypes

### 08_sig_SNP_sig_gene.py
* **Purpose**: find significant SNPs from PrediXcan in R
* **Input**: Phenotype names and GEMMA GWAS output in `output/`
* **Output**: Significant SNPs and significant genes
* **Example**: `python 08_sig_SNP_sig_gene.py --SNP_sig 5e-4 --gene_sig 0.05 --input_prefix AMR --pheno_names pheno_names.txt`
* **Options**:
  * (--SNP_sig; default = 5e-8) Significance threshold for SNPs
  * (--gene_sig; default = 9.654e-6) Significance threshold for genes
  * (--pheno_names; default = “pheno_names.txt”) File containing names of phenotypes 

### 09a_GEMMA_to_GCTA-COJO.py
* **Purpose**: make GWAS output into GCTA-COJO format
* **Input**: PLINK binary genotype .fam file and phenotype names
* **Output**: GCTA-COJO .ma for each phenotype
* **Example**: `python 09a_GEMMA_to_GCTA-COJO.py --fam AMR.fam`
* **Options**:
  * (--fam) .fam file path
  * (--GWAS_prefix) Prefix of GWAS results files (not including output/)
  * (--output_prefix) Prefix of output file for GCTA-COJO input
  * (--pheno_names; default = “pheno_names.txt”) File containing names of phenotypes 

### 10a_make_COLOC_input.R
* **Purpose**: put GWAS and eQTL data into COLOC input format
* **Simple input**: phenotype names and sample size of GWAS cohort
* **Output**: COLOC GWAS and eQTL in `COLOC_input/`
* **Example**: `python 09a_GEMMA_to_GCTA-COJO.py --fam AMR.fam`
* **Options**:





