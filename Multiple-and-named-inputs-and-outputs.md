We already saw in the [Defining rules](Defining-rules) section that rules can accept multiple inputs and/or outputs. Multiple inputs and outputs are expanded when referred to in the `shell` directive, meaning they will appear as a space-separated list in the final command.

Inputs and outputs can be also be accessed by their index with the syntax `{input[N]}` or `{output[N]}`. The following example shows a rule to concatenate two inputs in a single output file with `cat` and print the content of the first one, illustrating the two ways to handle multiple inputs in the `shell` directive:

```python
rule first_step:
    input:
        'data/first_step_1.tsv',
        'data/first_step_2.tsv'
    output:
        'results/first_step.txt'
    shell:
        'cat {input} > {output};'
        'echo {input[0]}'
```

***

Inputs and outputs can be named, and later be accessed by this name in the `shell` directive. This is a good practice, especially when inputs or outputs are of different types. Named inputs and outputs are defined with the following syntax: `<name> = <value>`.

The following example adds named inputs to the `first_step` rule defined previously:

```python
rule first_step:
    input:
        sample_1 = 'data/first_step_1.tsv',
        sample_2 = 'data/first_step_2.tsv'
    output:
        'results/first_step.txt'
    shell:
        'cat {input} > {output};'
        'echo {input.sample_1}'
```