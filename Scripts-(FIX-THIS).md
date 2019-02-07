# NOTE TO SELF: include the default files that are used as input (ex. gemma uses covariates, phenotypes, bimbam, etc.), but keep the example runs the same

### 00_simulate_pheno_covar.R
* **Purpose**: make randomized phenotypes and covariates
* **Input**: PLINK binary genotype file
* **Output**: Phenotype file, covariate file, and phenotype name file
* **Example**: `Rscript 00_simulate_pheno_covar.R --bfile AMR`
* **Options**:
   * (--bfile) PLINK binary genotype file

### 02_related_matrix_PCs.R
* **Purpose**: make relatedness matrix and calculate principal components
* **Input**: PLINK binary genotype file
* **Output**: GEMMA relationship matrix and principal components file
* **Example**: `Rscript 02_relate_matrix_PCs.R --bfile AMR`
* Options:
  * (--bfile) PLINK binary genotype file
  * (--king; default = /home/angela/px_his_chol/KING_LAPACK/king-offline) KING executable

### 05a_PrediXcan_dosages_to_GEMMA.py
* **Purpose**: convert PrediXcan dosages to GEMMA BIMBAM genotypes
* **Input**: Path to PrediXcan dosages
* **Output**: 2 folders with information for 22 chromosomes: BIMBAM/ (GEMMA genotype file) and anno/ (SNP annotations)
* **Example**: `python 05a_PrediXcan_dosages_to_GEMMA.py --dosage_path dosages/ --dosage_suffix .txt.gz`
* **Options**:
  * (--dosage_path) Path to folder containing dosages and samples.txt
  * (--chr; default = 1:22) Path to chromosome to analyze. If no input, analyzes all 22 pairs of chromosomes
  * (--dosage_suffix; default = .maf0.01.r20.8.dosage.txt.gz) Suffix of dosages

### 05b_make_GEMMA_covars.R
* **Purpose**: make covariance file from known covariate and KING PCs
* **Input**: Covariate file
* **Output**: GEMMA covariate file
* **Example**: `Rscript 05b_make_GEMMA_covars.R --covar covar_woIID.txt --pcs_file kingpc.ped --pcs_num 5 --output GEMMA_covars.txt`
* **Options**:
  * (--covar) Covariance file (w/o IDs)
  * (--pcs_file; default = kingpc.ped) Principal components file created by KING
  * (--pcs_num; default = 5) Number of principal components to include in covariates file
  * (--output; default = GEMMA_covars.txt) Name of output file to be used in GEMMA

### 05c_GEMMA_wrapper.py
* **Purpose**: run GEMMA in either a loop of chromosomes (SNPs, --GWAS) or tissues (genes, --pred_exp)
* **Input**: GEMMA genotype file prefix OR predicted expression pseudo-genotype prefix, GEMMA phenotype file, phenotype names file, GEMMA relatedness matrix, output prefix
* **Output**: GEMMA LMM output
* **Examples**: 
  * `python 05c_GEMMA_wrapper.py --relatedness relatedness_woIID.txt --geno_prefix BIMBAM/chr --pheno pheno_woIID.txt --pheno_names pheno_names.txt --covariates GEMMA_covars.txt --anno anno/anno --output AMR --GWAS`
  * `python 05c_GEMMA_wrapper.py --relatedness relatedness_woIID.txt --geno_prefix pred_exp_GEMMA/ --pheno pheno_woIID.txt --pheno_names pheno_names.txt --covariates GEMMA_covars.txt --anno anno/anno --output AMR --pred_exp`
* **Options**: ADD MORE HERE
  * (--GWAS) For GWAS-GEMMA
  * (--pred_exp) For “hacked” GEMMA; run only one of these two flags at a time

### 06_make_pred_exp.py
* **Purpose**: calculate predicted gene expressions in PrediXcan using GTEx and MESA models
* **Input**: Dosages path
* **Output**: 49 predicted expression files (44 GTEx, 5 MESA)
* **Example**: `python 06_make_pred_exp.py --dosages_path dosages/ --output_prefix pred_exp/`
* **Options**:
  * (--PrediXcan_path; default = /usr/local/bin/PrediXcan.py) Path to PrediXcan executable
  * (--dosages_path; default = dosages/) Path to PrediXcan dosages
  * (--MESA_prefix; default = /home/lauren/files_for_revisions_plosgen/en_v7/dbs/) Prefix of all MESA models
  * (--MESA_suffix; default = _imputed_10_peer_3_pcs_2.db) Suffix of all MESA models
  * (--GTEx_prefix; default = /home/wheelerlab3/Data/PrediXcan_db/GTEx-V6p-HapMap-2016-09-08/TW_) Prefix of all GTEx models
  * (--GTEx_suffix; default = _0.5.db) Suffix of all GTEx models 

### 07a_convert_PrediXcan_to_GEMMA.py
* **Purpose**: convert predicted expression to GEMMA-style pseudo-genotypes
* **Input**: Predicted expression prefix
* **Output**: 49 pseudo-genotypes (44 GTEx, 5 MESA)
* **Example**: `python 07a_convert_PrediXcan_to_GEMMA.py --pred_exp_prefix pred_exp/ --output_prefix pred_exp_GEMMA/`
* **Options**:
  * (--pred_exp_prefix; default = pred_exp/)  Prefix of PrediXcan predicted expression
  * (--output_prefix; default = pred_exp_GEMMA/) Prefix of pseudo-genotypes

### 08_sig_SNP_sig_gene.py
* **Purpose**: find significant SNPs from PrediXcan in R
* **Input**: Input prefix and pheno names
* **Output**: File of significant SNPs (sig_snps.txt) and file of significant genes (sig_genes.txt)
* **Example**: `python 08_sig_SNP_sig_gene.py --SNP_sig 5e-4 --gene_sig 0.05 --input_prefix AMR --pheno_names pheno_names.txt`
* **Options**:
  * (--SNP_sig; default = 5e-8) Significance threshold for SNPs
  * (--gene_sig; default = 9.654e-6) Significance threshold for genes
  * (--input_prefix) Prefix for input, not including output/
  * (--pheno_names; default = “pheno_names.txt”) File containing names of phenotypes 

### 09a_GEMMA_to_GCTA-COJO.py
* Purpose: make GWAS output into GCTA-COJO format
* Input: PLINK binary genotype .fam file, GWAS prefix, and output prefix
* Output: GCTA-COJO input .ma (stands for meta-analysis)
* Example: `python 09a_GEMMA_to_GCTA-COJO.py --fam AMR.fam --GWAS_prefix AMR --output_prefix AMR --pheno_names pheno_names.txt`
* Options:
  * (--fam) .fam file path
  * (--GWAS_prefix) Prefix of GWAS results files (not including output/)
  * (--output_prefix) Prefix of output file for GCTA-COJO input
  * (--pheno_names; default = “pheno_names.txt”) File containing names of phenotypes 


