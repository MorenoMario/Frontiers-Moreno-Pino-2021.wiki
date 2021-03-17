Welcome to the Frontiers-Moreno-Pino-2021 wiki!
```
for sample in `cat list_genomes`; do anvi-script-reformat-fasta $sample --output-file $sample.fix -l 500 --simplify-names;done
```