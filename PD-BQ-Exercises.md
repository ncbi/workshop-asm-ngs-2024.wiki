# Run some queries using the web interface

These are live data, so the numbers here could change as isolates are added to the system or withdrawn by submitters.

## 1. How many _Acinetobacter baumannii_ are there in the Isolates Browser

```SQL
select count(1) 
from `ncbi-pathogen-detect.pdbrowser.isolates`
where taxgroup_name = 'Acinetobacter baumannii'
```

You should get a number ~ 36,000

## 2. How many of those _A. baumannii_ have public assemblies?

```SQL
select count(1)
from `ncbi-pathogen-detect.pdbrowser.isolates`
where taxgroup_name = 'Acinetobacter baumannii'
and asm_acc is not NULL
```

You should get a number ~ 30,000

## 3. How many have AST results for tobramycin?

```SQL
select count(1)
from `ncbi-pathogen-detect.pdbrowser.isolates` i
where taxgroup_name = 'Acinetobacter baumannii'
and asm_acc is not NULL
and (select count(1)
    from unnest(i.AST_phenotypes)
    where antibiotic like 'tobramycin' ) >=1
```

I got 811 at the time of writing this

## 4. How many have AST results for tobramycin that conflict?

** need to change the table location **

We can also search the AST data

```SQL
select count(distinct(ast1.biosample_acc))
from `ncbi-2024-amr-codeathon.pdbrowser.ast` ast1
join `ncbi-2024-amr-codeathon.pdbrowser.ast` ast2 
    on ast1.biosample_acc = ast2.biosample_acc 
    and ast1.phenotype != ast2.phenotype
    and ast1.antibiotic = 'tobramycin'
    and ast2.antibiotic = 'tobramycin'
```

148 isolates have multiple tobramycin test results that are different from each other

## 5. Take a look at the MICs for results that conflict

```SQL
select distinct ast1.target_acc, ast1.biosample_acc, ast1.phenotype, 
    ast1.mic, ast1.standard, ast1.platform
from `ncbi-2024-amr-codeathon.pdbrowser.ast` ast1
join `ncbi-2024-amr-codeathon.pdbrowser.ast` ast2
    on ast1.biosample_acc = ast2.biosample_acc
    and ast1.phenotype != ast2.phenotype
    and ast1.antibiotic = 'tobramycin'
    and ast2.antibiotic = 'tobramycin'
order by ast1.biosample_acc, ast1.mic, ast1.platform
```

![Results for MICs that conflict](bigquery-differential-results-tobramycin.png " Different platforms can give different MIC values, but also may make different SIR calls for the same MIC")

## 6. What is the distribution of MICs for tobramycin resistant _A. baumannii_?

MIC cutoffs can change, and submitters may make mistakes. As of 2023, the CLSI cutoff MIC for tobramycin resistance in Pseudomonas aeruginosa is 8 μg/mL. This means that isolates with a MIC of 8 μg/mL or higher are considered resistant to tobramycin.

```SQL
select mic, count(1), standard
from `ncbi-2024-amr-codeathon.pdbrowser.ast`
where antibiotic = 'tobramycin'
and phenotype = 'resistant'
and taxgroup_name = 'Acinetobacter baumannii'
group by mic, standard
order by mic
```

## 7. What MICs do people call susceptible and resistant for tobramycin?

```SQL
select mic, phenotype, count(1), standard
from `ncbi-2024-amr-codeathon.pdbrowser.ast`
where antibiotic = 'tobramycin'
and taxgroup_name = 'Acinetobacter baumannii'
group by mic, phenotype, standard
order by mic, phenotype
```

# Linking between tables

Above we replicated some of the things that Mike showed you how to do in the browsers. SQL has additional analysis capabilities that arent reflected in the browsers. For example we can link between tables to find isolates that are phenotypically resistant to a drug but don't have any resistance elements for that drug.

## 7. Find carbapenem resistant isolates with no carbapenem resistance elements identified by AMRFinderPlus

```SQL
SELECT isolates.target_acc,
  ARRAY(select AS STRUCT antibiotic, phenotype from UNNEST(AST_phenotypes) WHERE  antibiotic LIKE "%penem") AST
FROM `ncbi-pathogen-detect.pdbrowser.isolates` isolates
LEFT JOIN `ncbi-pathogen-detect.pdbrowser.microbigge` microbigge
  ON isolates.target_acc = microbigge.target_acc
  AND microbigge.subclass = 'CARBAPENEM' -- Only carbapenem genes / point mutations
WHERE
  (SELECT count(1) FROM unnest(AST_phenotypes) AS ast
    WHERE antibiotic like "%penem" AND phenotype = 'resistant') >= 1
  AND isolates.amrfinderplus_version IS NOT NULL -- AMRFinderPlus was run on this target
  AND isolates.asm_acc IS NOT NULL -- AMRFinderPlus results should be in MicroBIGG-E because assembly is public
  AND microbigge.subclass IS NULL -- There are no rows in MicroBIGG-E with subclass = CARBAPENEM
ORDER BY isolates.target_acc
```

