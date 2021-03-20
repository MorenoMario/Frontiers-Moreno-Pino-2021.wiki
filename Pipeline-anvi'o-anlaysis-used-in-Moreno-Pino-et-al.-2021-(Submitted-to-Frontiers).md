# Pipeline used in Frontiers-Moreno-Pino-2021.

- Get the list  of genomes used to generate "list_genomes" file

```
ls > list_genome
```

- Use only the longest contigs >500 bp

```
for sample in `cat list_genomes`; do anvi-script-reformat-fasta $sample --output-file $sample.fix -l 500 --simplify-names;done
```

- Set genomes (>500 pb contigs) for anvi'o-database

```
for sample in `cat list_genomes`; do anvi-gen-contigs-database -f $sample -o $sample.db -n "genomes db" ;done
```
- Generate an anvi’o genomes storage

```
anvi-gen-genomes-storage --external-genomes genome_path --gene-caller prodigal -o all_bact-GENOMES.db
```
### Results summary

<details><summary>anvi-gen-genomes-storage output</summary>

* C1 is stored with 4,287 genes (1 of which were partial)
* C10 is stored with 3,499 genes (1 of which were partial)                         
* C11 is stored with 3,424 genes (1 of which were partial)                         
* C12 is stored with 3,360 genes (27 of which were partial)                        
* C13 is stored with 4,218 genes (50 of which were partial)                        
* C14 is stored with 3,464 genes (22 of which were partial)                        
* C15 is stored with 3,174 genes (8 of which were partial)                         
* C16 is stored with 3,389 genes (86 of which were partial)                        
* C2 is stored with 3,300 genes (2 of which were partial)                          
* C3 is stored with 4,106 genes (51 of which were partial)                         
* C4 is stored with 3,991 genes (42 of which were partial)                         
* C5 is stored with 3,989 genes (1 of which were partial)                          
* C6 is stored with 4,008 genes (1 of which were partial)                          
* C7 is stored with 3,518 genes (84 of which were partial)                         
* C8 is stored with 3,327 genes (0 of which were partial)                          
* C9 is stored with 3,900 genes (64 of which were partial)                         
* N1 is stored with 2,578 genes (184 of which were partial)                        
* N10 is stored with 2,686 genes (26 of which were partial)                        
* N2 is stored with 2,370 genes (52 of which were partial)                         
* N3 is stored with 2,556 genes (238 of which were partial)                        
* N5 is stored with 2,673 genes (6 of which were partial)                          
* N6 is stored with 3,715 genes (187 of which were partial)                        
* N7 is stored with 3,015 genes (64 of which were partial)                         
* N8 is stored with 2,303 genes (9 of which were partial)                          
* N9 is stored with 3,480 genes (58 of which were partial)                         
* S1 is stored with 3,715 genes (129 of which were partial)                        
* S10 is stored with 4,359 genes (1 of which were partial)                         
* S11 is stored with 3,148 genes (1 of which were partial)                         
* S12 is stored with 3,329 genes (1 of which were partial)                         
* S13 is stored with 3,329 genes (1 of which were partial)                         
* S14 is stored with 3,280 genes (1 of which were partial)                         
* S15 is stored with 3,311 genes (1 of which were partial)                         
* S16 is stored with 3,270 genes (1 of which were partial)                         
* S17 is stored with 3,461 genes (24 of which were partial)                        
* S18 is stored with 3,461 genes (23 of which were partial)                        
* S19 is stored with 3,345 genes (56 of which were partial)                        
* S2 is stored with 3,323 genes (43 of which were partial)                         
* S20 is stored with 3,367 genes (22 of which were partial)                        
* S21 is stored with 3,292 genes (15 of which were partial)                        
* S22 is stored with 3,432 genes (23 of which were partial)                        
* S23 is stored with 3,250 genes (11 of which were partial)                        
* S24 is stored with 3,296 genes (17 of which were partial)                        
* S25 is stored with 3,296 genes (15 of which were partial)                        
* S26 is stored with 3,320 genes (12 of which were partial)                        
* S27 is stored with 3,396 genes (17 of which were partial)                        
* S28 is stored with 3,286 genes (21 of which were partial)                        
* S29 is stored with 3,342 genes (33 of which were partial)                        
* S3 is stored with 3,437 genes (14 of which were partial)                         
* S30 is stored with 3,316 genes (13 of which were partial)                        
* S31 is stored with 3,309 genes (34 of which were partial)                        
* S32 is stored with 3,281 genes (29 of which were partial)                        
* S33 is stored with 3,287 genes (26 of which were partial)                        
* S34 is stored with 3,287 genes (30 of which were partial)                        
* S35 is stored with 3,312 genes (14 of which were partial)                        
* S36 is stored with 3,279 genes (34 of which were partial)                        
* S37 is stored with 3,344 genes (24 of which were partial)                        
* S38 is stored with 3,151 genes (22 of which were partial)                        
* S39 is stored with 3,403 genes (2 of which were partial)                         
* S4 is stored with 3,628 genes (19 of which were partial)                         
* S40 is stored with 3,482 genes (9 of which were partial)                         
* S41 is stored with 3,086 genes (2 of which were partial)                         
* S42 is stored with 3,147 genes (2 of which were partial)                         
* S5 is stored with 3,483 genes (26 of which were partial)                         
* S6 is stored with 2,908 genes (0 of which were partial)                          
* S7 is stored with 5,674 genes (12 of which were partial)                         
* S8 is stored with 4,497 genes (299 of which were partial)                        
* S9 is stored with 3,004 genes (14 of which were partial)                         
* e16_10 is stored with 3,058 genes (56 of which were partial)                     
* e16_2 is stored with 4,430 genes (148 of which were partial)                     
* e16_3 is stored with 3,864 genes (62 of which were partial)                      
* e16_7 is stored with 3,080 genes (107 of which were partial)                     
* e16_8 is stored with 4,270 genes (85 of which were partial)                      

The new genomes storage ......................: all_bact-GENOMES.db (v7, signature:
                                                hashe71e141e)
Number of genomes ............................: 72 (internal: 0, external: 72)
Number of gene calls .........................: 246,955
Number of partial gene calls .................: 2,816")")
</details>

- Export the sequences of the gene calls from a contigs-db

```
for sample in `cat genome_list`; do anvi-get-sequences-for-gene-calls -c $sample --get-aa-sequences -o $sample.fa; done
```
- Substitute > por >g (Anvi'o things jejeje)
```
for sample in `cat genome_list`; do sed 's/>/>g/gi' $sample > $sample.fix.fasta; done
```
- Functional annotation with `eggnog-mapper` (emapper-2.0.1b-2-g816e190) and diamond (v0.9.24.125)
```
for sample in `cat genome_call_list`; do /media/disk2/software/eggnog-mapper/emapper.py -i $sample --output $sample.eggnog -m diamond --cpu 32 ; done
```
- Download and reformat. cogs db for anvio

```
 anvi-setup-ncbi-cogs --reset  --just-do-it -T 40
```
- Run "anvi-script-run-eggnog-mapper.sh" 

```
nano anvi-script-run-eggnog-mapper.sh

#!/bin/sh
anvi-script-run-eggnog-mapper -c ../02_contig_db/C10.fasta.fix.db --annotation C10_call_fix.fasta.eggnog.emapper.annotations --use-version 2.0.1

sh anvi-script-run-eggnog-mapper.sh
```
- Run "anvi-gen-genomes-storage" using

```
head genome_path_all
name	contigs_db_path
C10	/media/disk1/1_data_tesis/2_genomas/02_anvio/02_contig_db/C10.fasta.fix.db
.
.
.
anvi-gen-genomes-storage --external-genomes genome_path_all --gene-caller prodigal -o all_bact-GENOMES.db
anvi-gen-genomes-storage --external-genomes ../06_anvi_gen_genome_storage_cat/genome_path_spo --gene-caller prodigal -o spo_bact-GENOMES.db
anvi-gen-genomes-storage --external-genomes ../06_anvi_gen_genome_storage_cat/genome_path_nes --gene-caller prodigal -o nest_bact-GENOMES.db
anvi-gen-genomes-storage --external-genomes ../06_anvi_gen_genome_storage_cat/genome_path_cel --gene-caller prodigal -o cel_bact-GENOMES.db
```
- Run "anvi-pan-genome " to perform pangenome analysis
```

- anvi-pan-genome -g /media/disk1/1_data_tesis/2_genomas/02_anvio/06_anvi_gen_genome_storage_cat/all_bact-GENOMES.db --project-name "all_genome_pan" --output-dir all_pan_blast  --num-threads 60 --minbit 0.5 --mcl-inflation 0.1 --use-ncbi-blast
- anvi-pan-genome -g /media/disk1/1_data_tesis/2_genomas/02_anvio/07_anvi_pan_genome/nest_bact-GENOMES.db --project-name "nest_genome_pan" --output-dir neste_pan_blast  --num-threads 60 --minbit 0.5 --mcl-inflation 0.1 --use-ncbi-blast
- anvi-pan-genome -g /media/disk1/1_data_tesis/2_genomas/02_anvio/07_anvi_pan_genome/cel_bact-GENOMES.db --project-name "cel_genome_pan" --output-dir cell_pan_blast  --num-threads 60 --minbit 0.5 --mcl-inflation 0.1 --use-ncbi-blast
- anvi-pan-genome -g /media/disk1/1_data_tesis/2_genomas/02_anvio/07_anvi_pan_genome/spo_bact-GENOMES.db --project-name "spo_genome_pan" --output-dir spor_pan_blast  --num-threads 60 --minbit 0.5 --mcl-inflation 0.1 --use-ncbi-blast

```
- Run ANIb

```
#!/bin/sh
anvi-compute-genome-similarity -e ../06_anvi_gen_genome_storage_cat/genome_path_cel --output-dir ./ANI_cel --num-threads 3 --pan-db ../07_anvi_pan_genome/cell_pan_blast/cel_genome_pan-PAN.db --method ANIb
anvi-compute-genome-similarity -e ../06_anvi_gen_genome_storage_cat/genome_path_nes --output-dir ./ANI_nes --num-threads 3 --pan-db ../07_anvi_pan_genome/neste_pan_blast/nest_genome_pan-PAN.db --method ANIb
anvi-compute-genome-similarity -e ../06_anvi_gen_genome_storage_cat/genome_path_spo --output-dir ./ANI_spo --num-threads 3 --pan-db ../07_anvi_pan_genome/spor_pan_blast/spo_genome_pan-PAN.db --method ANIb

```
- Add layers for subgroups
```
#!/bin/sh

anvi-import-misc-data -p ../07_anvi_pan_genome/all_pan_blast/all_genome_pan-PAN.db -t layers --just-do-it /media/disk1/1_data_tesis/2_genomas/02_anvio/09_funct-enrich/layers_all
anvi-import-misc-data -p ../07_anvi_pan_genome/spor_pan_blast/spo_genome_pan-PAN.db -t layers --just-do-it /media/disk1/1_data_tesis/2_genomas/02_anvio/09_funct-enrich/layers_spor
anvi-import-misc-data -p ../07_anvi_pan_genome/neste_pan_blast/nest_genome_pan-PAN.db -t layers --just-do-it /media/disk1/1_data_tesis/2_genomas/02_anvio/09_funct-enrich/layers_nest
anvi-import-misc-data -p ../07_anvi_pan_genome/cell_pan_blast/cel_genome_pan-PAN.db -t layers --just-do-it /media/disk1/1_data_tesis/2_genomas/02_anvio/09_funct-enrich/layers_cell

```
- Compute functional enrichment

```
anvi-compute-functional-enrichment -p ../07_anvi_pan_genome/all_pan_blast/all_genome_pan-PAN.db -g ../06_anvi_gen_genome_storage_cat/all_bact-GENOMES.db --category lifestyle --annotation-source EGGNOG_BACT --output-file all-pan-enriched-functions-associated-three_VF.txt --functional-occurrence-table-output all_pan-enriched-functions

<details>
  <summary>Summary of checkM output</summary>
Config Error: Your favorite functional annotation source 'EGGNOG_BACTa' does not seem to be   
              among one of the sources that are available to you. Here are the ones you should
              choose from: EGGNOG_BiGG_REACTIONS, EGGNOG_BACT, EGGNOG_EC_NUMBER, EGGNOG_BRITE,
              EGGNOG_GENE_FUNCTION_NAME, EGGNOG_CAZy, EGGNOG_GO_TERMS, EGGNOG_BEST_TAX,       
              EGGNOG_KEGG_TC, EGGNOG_KEGG_KO, EGGNOG_KEGG_MODULE, EGGNOG_KEGG_PATHWAYS. 
</details>


```
- Run CheckM to estimate the Completeness and Contamination of genomes.

```
checkm lineage_wf -t 20 -x fasta ./ ./genomes_checkm
```
### Output checkM?

<details>
  <summary>Summary of checkM output</summary>

| Bin Id | Marker<br />lineage | genomes | markers | marker<br />sets | 0 | 1 | 2 |3 | 4 | 5+ | Completeness | Contamination | Strain<br />heterogeneity |
| :---  | :---  | :--- | :--- | :--- | :---  | :---  | :--- | :--- | :--- |:--- |:--- |:--- |:--- |
| E16_2|s__algicola (UID2846)|47|571|303|2|563|6|0|0|0|99.50|1.48|0.00|
| E16_7|f__Micrococcaceae (UID1623)|39|457|218|7|446|4|0|0|0|98.88|1.44|0.00|
| E16_8|c__Bacilli (UID259)|750|275|151|2|268|5|0|0|0|98.68|2.54|0.00|
| E16_3|c__Bacilli (UID259)|750|275|151|2|268|5|0|0|0|98.68|2.21|0.00|
|E16_10|f__Micrococcaceae (UID1623)|39|457|218|8|445|4|0|0|0|98.42|1.44|0.00|
</details>
 