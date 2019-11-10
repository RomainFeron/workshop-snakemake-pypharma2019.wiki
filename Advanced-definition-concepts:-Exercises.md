In this third series of exercises, we will make use of the advanced definitions introduced in this section to improve our workflow, making it more customizable and user-friendly. The main difficulty should come from question 4. This series may not feel as exciting as the previous ones, as there are fewer concepts to master, but at the end, your workflow will be much more solid than before !

***

### Exercise 1

**Context**

When working with real data, the alignment process is computationally costly; fortunately, it can be parallelized very efficiently. We would like to make use of this property by parallelizing the alignment step in our workflow.

**Task**

Add a threads directive to the alignment rule, and test its effect.

**Details**

* The number of threads is given to *bwa mem* with the parameter `-t`
* Specify a default value of `1` for the number of threads
* If you are running Snakemake locally, test the effect of the number of threads on the job's runtime. What happens if you do not specify `--cores` when running Snakemake ?

***

### Exercise 2

**Context**

Several rules from our workflow now have parameters. It's a good time to make our workflow easily customizable by implement a config file.

**Task**

Add a config file to specify parameter values for the workflow, and use it in the workflow's definition.

**Details**

* Try to identify the parameters that can be defined in the config file; there are at least three that are listed in the hint below
* Modify the rules to make use of the config file

**Hints**

<details>
  <summary>Parameters to implement</summary>
  <br/> - Assembly file path
  <br/> - Number of threads for BWA mem
  <br/> - Prior mutation rate for bcftools call
  <br/>This is the minimum, there can be more !
</details>

***

### Exercise 3

**Context**

Let's make our workflow easier to debug and optimize with some logs and benchmarks !

**Task**

Add a log and benchmark directive to all the rules; think about how to organize this new data. You do not need to implement logs for the rule calling an external Python script.

***

### Exercise 4

**Context**

At the moment, samples are defined in a list at the top of the Snakefile (implemented in the first question of the previous [exercises series](https://github.com/RomainFeron/snakemake_workshop/wiki/Basic-concepts-II:-Exercises). To further increase our workflow's usability, we would like to define samples in the config file, so they can easily be added, removed, or modified by the user.

**Task**

Implement a parameter in the config file to specify samples and associated read files.

**Details**

* Add samples as named parameters in the config file; think about how to specify read files
* Modify the variant calling rule to make use of sample names from the config file
* Modify the alignment rule to get the reads file for a sample from the config file
* Add the sample `C` to the list of samples 

**Hints**

<details>
  <summary>Implementing samples in the config file</summary>
  <br/>There are several ways we could implement this parameter. Here, we recommend implementing samples as named parameters with the path to the reads file as value: "<sample>: <path/to/reads/file.fastq>"
</details>

<details>
  <summary>Get reads file for a sample from the config file</summary>
  <br/>For this, you will have to use an input function which returns the path to the reads file from the sample name, which is contained in the value of the wildcard "sample"
</details>

***

### Exercise 5

**Context**

Here, we are working with toy datasets, and space is not an issue. With real data, output files can easily grow very large. We would like to only keep important output files at the end of a run. 

**Task**

Modify the workflow to only retain important output files.

**Hints**

<details>
  <summary>How to remove unimportant files</summary>
  <br/>Make use of the "temporary" output decoration function
</details>

<details>
  <summary>Which files are not important ?</summary>
  <br/>Our workflow produces two BAM files per sample. We only need to keep the sorted one, we can discard the original BAM file
</details>