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

After adding conda environments, we now have all the files that will be in the final version of our workflow. It's a good time to organize the directory according to the official guidelines.

**Task**

Organize the workflow directory to follow the official guidelines.

**Details**

* Implement the proper directory structure
* Name and organize files according to the guidelines; add comments if you would like

***

### Exercise 4

**Context**

With the Conda integration, we now have a perfectly reproducible workflow. To follow the official guidelines and get an even cleaner workflow, we will use official wrappers when they are available.

**Task**

Update the workflow to make use of wrappers when possible.

**Details**

* Check the [official wrapper repository](https://snakemake-wrappers.readthedocs.io/en/stable/) to find whether wrappers are available for the software used in the workflow
* Modify the rules to use wrappers when they are available

***

### Exercise 5

**Context**

This is it, the workflow is now complete ! All that's left to do is to create an archive for redistribution.

**Task**

Create an archive of your workflow using Snakemake's built-in functionality

***

**If you followed the workshop to this point, you’ll have a good example of Snakemake workflow that you can use as reference to build your own workflows. Hopefully, you are now familiar with the proper practices to organize, implement, and run a solid Snakemake workflow. There are several additional advanced concepts, and we cannot cover them all. In the next section, we will present the ones we thought are the most important most users.**

**If you are seriously interested in using Snakemake in your own work, it is advised to read the entire documentation once to learn about all the features of Snakemake.**

**Finally, feel free to contact us with any questions about Snakemake. Although we are not official experts and we may not be able to answer your question, we have been using it for some time and we may save you a day or two of head scratching, just because we encountered the exact same problem as you and spent a day scratching our own head ;)**