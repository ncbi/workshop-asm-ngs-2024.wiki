In this exercise, we will take a look at the genomes available for the Dengue virus. 

Dengue Virus (taxid 12637; ~ 50k genomes)

- Download all genomes

```
datasets download virus genome taxon 12637 --filename dengue-all.zip
```

- Download reference (4 genomes, Dengue virus 1-4)

```
datasets download virus genome taxon 12637 --refseq --filename dengue-all-ref.zip
```

#### Filtering download based on metadata information

- Look at the first record and all the fields with `jq`

```
datasets summary virus genome taxon 12637 --limit 1 | jq
```

- Use dataformat to pull metadata information. Let's look at unique entries for the geo-location field. 
   - `datasets` will retrieve the metadata;
   - `dataformat` will pull the information from the metadata field `geo-location`
   - `sort` will sort all the `geo-location` entries in alphabetical order
   - `uniq -c` will count the number of each unique entry

```
datasets summary virus genome taxon 12637 --as-json-lines | \
dataformat tsv virus-genome --fields geo-location | sort | uniq -c

```


- Let's look at all genomes filtered by geo-location (Brazil)

```
datasets summary virus genome taxon 12637 --geo-location Brazil | jq .total_count
3721
```

- We have a new field to filter by US state that's separate from the `--geo-location` flag. Let's take a look at how many genomes we have from Florida using the `summary` subcommand and `jq`:

```
datasets summary virus genome taxon 12637 --usa-state FL | jq .total_count
526
```
