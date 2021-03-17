# Pipeline used in Frontiers-Moreno-Pino-2021.

Get the list  of genomes used to generate "list_genomes" file

```
ls > list_genome
```

Use only the longest contigs >500 bp

```
for sample in `cat list_genomes`; do anvi-script-reformat-fasta $sample --output-file $sample.fix -l 500 --simplify-names;done
```

Store genomes (>500 pb contigs) in anvio-database

```
for sample in `cat list_genomes`; do anvi-gen-contigs-database -f $sample -o $sample.db -n "genomes db" ;done
```
