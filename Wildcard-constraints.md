As we mentioned when we learned about [wildcards](Wildcards), when using multiple wildcards within a rule, it is common to encounter "ambiguous" wildcards problems:

```python
rule first_step:
    input:
        'data/{sample}_{treatment}.tsv'
    output:
        'results/{sample}_{treatment}.txt'
    shell:
        'cp {input} {output}'
```

Imagine that we would like to apply this rule to generate the output `results/sample_1_control.txt`: Snakemake cannot determine whether the wildcards values are `sample='sample_1', treatment='control'` or `sample='sample', treatment='1_control'`.

One way to solve this issue is to use **wildcard constraints**. In short, values for wildcards can be constrained using **regular expressions**. Regular expressions are patterns defining sequences of characters; there are multiple implementations, but Snakemake is using Python's syntax (similar to Perl's if you are familiar with that one). Regular expressions are beyond the scope of this workshop, but they are very powerful tools for parsing text in general; a good place to start learning about them is [this tutorial](https://www.tutorialspoint.com/python/python_reg_expressions.htm).

By default, wildcards match the regular expression `.+`, meaning "1 or more occurences of any character except newline". Let's implement a constraint so that wildcards in the previous rules are always resolved as `sample='sample_1', treatment='control'`. There are two main ways to do that:

* Specify that the value of the `sample` wildcard always follows the pattern `sample_<number>`. This pattern would be implemented as `sample_[\d]+` ('sample' followed by any number of digits).
* Specify that the value of the `treatment` wildcard cannot contain the character **_**. This pattern would be implemented as `[^_]+` (any character except '_').

Wildcard constraints can be defined for a single rule using the directive `wildcard_constraints: <pattern>`. There can be multiple constraints for a single rule:

```python
rule first_step:
    input:
        'data/{sample}_{treatment}.tsv'
    output:
        'results/{sample}_{treatment}.txt'
    wildcard_constraints:
        sample = 'sample_[\d]+',
        treatment = '[^_]+'
    shell:
        'cp {input} {output}'
```

Constraints can also be defined for the entire snakefile using the exact same syntax:

```python
wildcard_constraints:
    sample = 'sample_[\d]+',
    treatment = '[^_]+'

rule first_step:
    input:
        'data/{sample}_{treatment}.tsv'
    output:
        'results/{sample}_{treatment}.txt'
    shell:
        'cp {input} {output}'
```

In this case, constraints will be applied to the relevant wildcards in all rules.