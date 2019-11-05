This is the last series of exercises, in which we will take our workflow to the next level to make it entirely reproducible by anyone. This section will have a bit more freedom than the previous one, as the goal is for you to experiment with different ways to organize your workflow and develop your own opinions.

***

### Exercise 1

**Context**

Although our workflow does not implement many rules, we can break it down in modules so that maintaining and extending the workflow is easier in the future. 

**Task**

Break down the workflow in modules in a way that makes sense to you.

**Details**

* Think of the best way to group rules in modules
* Update the Snakefile to use your new modules

**Hints**

<details>
  <summary>Suggested organization</summary>
  <br/>You could group together rules related to alignment and handling of BAM files in one snakefile, and rules related to variant calling and post-processing in another snakefile.
</details>

***

### Exercise 2

**Context**

To make our workflow reproducible, we will make use of the Conda integration feature of Snakemake, so that users do not need to manually manage software dependencies. **Note: the first execution of the workflow after adding Conda environments will take some time, because Conda will have to install all the software**.

**Task**

Update the workflow to make use of Conda environments. You can decide how to organize these environments (single environment for the entire workflow, one environment per rule, ...).

**Details**

* Create one or several conda environment files for your workflow
* Add a conda directive to all rules that make use of these environments

***

### Exercise 3

**Context**

After adding conda environments, we now have the definitive 

**Task**

Generalize the alignment rule to handle any reads file present in `data`. From now on, rules should always be written to handle any relevant input from previous rules.

**Hint**

<details>
  <summary>Click to expand</summary>
  <br/>Use a wildcard to specify the reads file name.
</details>

***

### Exercise 4

**Context**

We aligned the reads to the reference and generated BAM files. Many analyses assume that BAM files are sorted by genomic coordinates, because sorted BAM files can be processed much more easily than unsorted ones.

**Task**

Implement a rule to sort the BAM files with [Samtools](http://www.htslib.org/doc/samtools.html).

**Details**

* The command to sort BAM files with Samtools is `samtools sort -O bam <alignment_file> > <output_file>`
* The **-O** parameter specify the output format. By default, the results are output to `stdout`, which we redirect to the output file with `>`. 

***

### Exercise 5

**Context**

Just like we did with the reference assembly, it is common to index alignment files to speed up access to specific regions in the alignment.

**Task**

Implement a rule to index the sorted BAM files with [Samtools](http://www.htslib.org/doc/samtools.html).

**Details**

* The command to index BAM files with Samtools is `samtools index <alignment_file>`

***

### Exercise 6

**Context**

We have now implement the first steps of our pipeline. We would like to visualize the process with Snakemake's built-in DAG visualization feature.

**Task**

Visualize the resulting workflow’s Directed Acyclic Graph.

**Details**

* Save the results as a PNG or SVG picture.

**Hint**

<details>
  <summary>Click to expand</summary>
  <br/> Command: snakemake --dag | dot -Tpng > dag.png
</details>

***

**If you followed the workshop to this point, you’ll have a good example of Snakemake workflow that you can use as reference to build your own workflows. Hopefully, you are now familiar with the proper practices to organize, implement, and run a solid Snakemake workflow. There are several additional advanced concepts, and we cannot cover them all. In the next section, we will present the ones we thought are the most important most users.**

**If you are seriously interested in using Snakemake in your own work, it is advised to read the entire documentation once to learn about all the features of Snakemake.**

**Finally, feel free to contact us with any questions about Snakemake. Although we are not official experts and we may not be able to answer your question, we have been using it for some time and we may save you a day or two of head scratching, just because we encountered the exact same problem as you and spent a day scratching our own head ;)**