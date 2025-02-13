Welcome to the volcano_LTR wiki!

Some extra details of are described in this page. It contains \`preparation' and \`more precise categorisation'. If you are confused to the input of volcano, or you want the LTR-RTs be more precise classified, you may get supported here. 

If you would like to refer to the input file for the quantitative part, you can also refer here.

## Introduction of files

The `volcano.sh`, `tel.sh` are main program.

`volcano.sh` is used for classification.

`tel.sh` is used for quantification.

Scripts in `volcano/scripts/` provide necessary different calling modules for the main program.

In these scripts: `classify_clade.py` provides the main categorisation service;  `obtain_lib_list.pl` obtains the lib name and members; `fam_coverage.pl` obtains the copies numbers and coverage of each repeat element family; `extract_RT_from_blast.pl` selects the longest ORFs for each LTRs; `assign_domain_based.pl` assigns the domain-based classification to the merged the accession list with the LTR-family; `add_family_info.pl` completes the final table integration output.

`clade_plot.R` provides visualization service.


## Preparation - EDTA-dependent operation

Maybe you have some EDTA results but you are unsure of the files, or you want prepare the input files quickly. You can use the `prepare.sh` script.

```shell
prepare.sh 
Usage: prepare.sh [-d dir_prefix] [-E /path/to/EDTA e.g. ~/A_thaliana/EDTA]
       [-f /path/to/fasta(for EDTA) e.g. ~/A_thaliana/EDTA/A_thaliana.fa.mod]
```

When you have finished `EDTA`, you can use our script to get the result file of `LTR_retriver` in `EDTA` to be used as the input file for subsequent classification and quantification.

`-d` option is the name of the folder you created.

`-E` option is the location to run `EDTA`, there are usually folders such as `EDTA.raw`, `EDTA.final` under the location.

`-f` option is the genome file used to run `EDTA`, which is usually in fasta format with a 'mod' suffix.

### Outputs

The `prapare.sh` gives you a folder contains three files: `fasta`, `pass.list`, `len`. They can be used as input files to run `volcano.sh`.

```shell
volcano.sh -l pass.list -f fasta -n prefix -s len
```

## Preparation - LTR_retriever-dependent operation

If you have run the `LTR retriever` manually, the `pass.list` file required for `volcano.sh` can be found in the output directory. 

The genome size file can be obtained by fai indexing. For example

```shell
samtools faidx xxx.fasta
tail -n 1 xxx.fasta.fai|cut -f 3 > len
```

## More precise categorisation

We used a modified depth-first search algorithm to analyze the tree to determine its clade based on the closest markers. The clade names is based on 
'REXdb'. You can visualize them and proceed to the next step of your analysis.

Our annotations are only for plants of the Mesangiospermae species. If you want to study the LTR classification of Basal Angiosperms or other groups, we recommend collecting and using a wider range of reference sequences. We hereby recommend you to refer to Neumann's article: [Systematic survey of plant LTR-retrotransposons elucidates phylogenetic rela-tionships of their polyprotein domains and provides a reference for element classification](https://mobilednajournal.biomedcentral.com/articles/10.1186/s13100-018-0144-1)

## Quantification

If you can not give the right sorted sam file to `tel.sh`, you may use these code. It shows a way to compare the RNA-seq file with the reference genome.

```shell
hisat2-build -p 10 xxx.fasta.mod xxxmod
hisat2 -x xxxmod -1 xxxRNAseq1_R1.fq.gz -2 xxxRNAseq1_R2.fq.gz -S xxx1.sam -p 8
hisat2 -x xxxmod -1 xxxRNAseq2_R1.fq.gz -2 xxxRNAseq2_R2.fq.gz -S xxx2.sam -p 8
hisat2 -x xxxmod -1 xxxRNAseq3_R1.fq.gz -2 xxxRNAseq3_R2.fq.gz -S xxx2.sam -p 8
samtools view -@ 4 -b xxx1.sam |samtools sort -@ 4 -O BAM -o xxx1.st.bam
samtools view -@ 4 -b xxx2.sam |samtools sort -@ 4 -O BAM -o xxx2.st.bam
samtools view -@ 4 -b xxx3.sam |samtools sort -@ 4 -O BAM -o xxx3.st.bam
samtools merge -@ 10 -o xxx_merged.st.bam xxx1.st.bam xxx2.st.bam xxx3.st.bam
samtools sort -n -O SAM -@ 10 xxx_merged.s2.bam -o xxx_merged.st.sam
```

`merged.st.sam` can be used as the input file in `tel.sh` script for quantitative.