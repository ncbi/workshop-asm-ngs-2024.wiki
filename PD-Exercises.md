# Run some queries using the web interface

These are live data, so the numbers here will be approximate.

# How many _Acinetobacter baumannii_ are there in the Isolates Browser

```
select count(1) 
from `ncbi-pathogen-detect.pdbrowser.isolates`
where taxgroup_name = 'Acinetobacter baumannii'
```

You should get a number ~ 36,000

# How many of those _A. baumannii_ have public assemblies?

```
select count(1)
from `ncbi-pathogen-detect.pdbrowser.isolates`
where taxgroup_name = 'Acinetobacter baumannii'
and asm_acc is not NULL
```

You should get a number ~ 30,000

# How many have AST results for tobramycin?

```
select count(1)
from `ncbi-pathogen-detect.pdbrowser.isolates` i
where taxgroup_name = 'Acinetobacter baumannii'
and asm_acc is not NULL
and (select count(1)
    from unnest(i.AST_phenotypes)
    where antibiotic like 'tobramycin' ) >=1
```

I got 811 at the time of writing this

# How many have AST results for tobramycin that conflict?

** need to change the table location **

We can also search the AST data

```
select count(distinct(ast1.target_acc))
from `ncbi-2024-amr-codeathon.pdbrowser.ast` ast1
join `ncbi-2024-amr-codeathon.pdbrowser.ast` ast2 
    on ast1.target_acc = ast2.target_acc 
    and ast1.phenotype != ast2.phenotype
    and ast1.antibiotic = 'tobramycin'
    and ast2.antibiotic = 'tobramycin'
```

148 isolates have multiple tobramycin test results that are different from each other

# Take a look at the MICs for results that conflict

```
select distinct ast1.target_acc, ast1.biosample_acc, ast1.phenotype, 
    ast1.mic, ast1.standard, ast1.platform
from `ncbi-2024-amr-codeathon.pdbrowser.ast` ast1
join `ncbi-2024-amr-codeathon.pdbrowser.ast` ast2
    on ast1.target_acc = ast2.target_acc
    and ast1.phenotype != ast2.phenotype
    and ast1.antibiotic = 'tobramycin'
    and ast2.antibiotic = 'tobramycin'
order by ast1.biosample_acc, ast1.mic, ast1.platform
```

![Results for MICs that conflict](bigquery-differential-results-tobramycin.png " Different platforms can give different MIC values, but also may make different SIR calls for the same MIC")



