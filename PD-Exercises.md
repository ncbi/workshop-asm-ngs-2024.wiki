# Run some queries using the web interface

These are live data, so the numbers here will be approximate.

# How many _Acinetobacter baumannii_ are there in the Isolates Browser

```
select count(1) 
from `ncbi-pathogen-detect.pdbrowser.isolates`
where taxgroup_name = 'Acinetobacter baumannii'
```

You should get a number ~ 36,000

# How many have assemblies?

# How many have AST results for tobramycin that conflict?

# In the AST browser what are the MICs for the isolates that have tobramycin results that conflict?

# 
