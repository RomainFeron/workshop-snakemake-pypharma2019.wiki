In this first series of exercises, we will implement the first steps of our Variant calling pipeline: aligning reads to a reference genomes, and sorting and indexing the resulting alignment files. We will use all the basic concepts introduced in this section.

***

### Exercise 1

**Context**

We will start by aligning reads to the reference assembly using the BWA mem algorithm, which is arguably the standard aligner for short reads.

**Task**

Implement a rule to align reads to the already indexed assembly using [BWA](http://bio-bwa.sourceforge.net/).

**Details**

* The reference assembly file is `data/genome.fa`
For now, your rule should align the existing reads file `data/samples/A.fastq`.
* The command to align reads to an indexed assembly with BWA is `bwa mem <assembly_file> <reads_file>`
* BWA mem outputs alignments in the SAM format; usually, it is advised to use the BAM format, which is a compressed binary version of SAM. SAM files can be converted to BAM with the software [Samtools](http://www.htslib.org/doc/samtools.html); in this case, we can pipe the output of BWA to samtools to obtain a BAM file with the following command: `bwa mem <assembly_file> <reads_file> | samtools view -b > <output_file>`
* The **-b** flag in `samtools view` specifies to output the results in BAM format. By default, the results of `samtools view` are output to `stdout`, which we redirect to the output file with `>`. 
* The output file will have the extension `.bam`.

***

### Exercise 2

**Context**

We have implemented a rule to align reads to a reference, but this rule only works for the reads file `data/samples/A.fastq`. We would like to align another reads file `data/samples/B.fastq`, and maybe even more reads files in the future.

**Task**

Generalize the alignment rule to handle any reads file present in `data`. From now on, rules should always be written to handle any relevant input from previous rules.

**Hint**

<details>
  <summary>Click to expand</summary>
  <br/>Use a wildcard to specify the reads file name.
  <br/>Don't forget the extension: '.bam'
</details>

***

### Exercise 3

**Context**

We aligned the reads to the reference and generated BAM files. Many analyses assume that BAM files are sorted by genomic coordinates, because sorted BAM files can be processed much more easily than unsorted ones.

**Task**

Implement a rule to sort the BAM files with [Samtools](http://www.htslib.org/doc/samtools.html).

**Details**

* The command to sort BAM files with Samtools is `samtools sort -O bam <alignment_file> > <output_file>`
* The **-O** parameter specify the output format. By default, the results are output to `stdout`, which we redirect to the output file with `>`. 
* The output file will have the extension `.sorted.bam`.

***

### Exercise 4

**Context**

Just like we did with the reference assembly, it is common to index alignment files to speed up access to specific regions in the alignment.

**Task**

Implement a rule to index the sorted BAM files with [Samtools](http://www.htslib.org/doc/samtools.html).

**Details**

* The command to index BAM files with Samtools is `samtools index <alignment_file>`
* For this rule, you don't have to specify the output file in the command, but it will be automatically generated. The output file will have extension `.bam.bai`.

***

### Exercise 5

**Context**

We have now implement the first steps of our pipeline. We would like to visualize the process with Snakemake's built-in DAG visualization feature.

**Task**

Visualize the entire workflow’s Directed Acyclic Graph.

**Details**

* Save the results as a PNG or SVG picture.
* Specify the right targets to visualize the entire workflow!

**Hint**

<details>
  <summary>Command</summary>
  <br/> Command: snakemake <targets> --dag | dot -Tpng > dag.png
</details>

<details>
  <summary>Targets</summary>
  <br/> To visualize the entire workflow, you need to specify the results of the indexing rule for samples A and B 
</details>
