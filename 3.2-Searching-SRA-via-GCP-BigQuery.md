# Exercise 1: Review metadata table contents and help docs

## Add nih-sra-datastore to your datasets

You will want to pin the SRA dataset to your BigQuery Console to make it easier to access and explore the available metadata. Click the “Add Data” button on the upper left side of the screen, in the Explorer panel.

![bigquery-pin](https://user-images.githubusercontent.com/33350988/195165914-3437fd5a-565f-4861-9d75-3c5aa330d19a.PNG)

Next, select “Pin a project by name”, paste “nih-sra-datastore” into the Project name box and click Pin. It will now appear on the left side of the 	page in the Explorer panel.

## Inspect table schema, details, and preview

Click the triangle ‘expand node’ next to the pinned ‘nih-sra-datastore’ entry in the left-hand Explorer panel to see the contents of the project. Then click the triangle ‘expand node’ next to the ‘sra’ entry to reveal the metadata table. Click on the metadata table to open it in the main window. 

![bq_metadata_details](https://user-images.githubusercontent.com/33350988/195166377-f680179b-397e-4212-8aaa-e43ef1ec22fb.PNG)

You may then click on the ‘Schema’, ‘Details’, and ‘Preview’ tabs to further explore the contents of the table. The Schema tab gives information about the name of each field in the table and how that field is encoded (timestamp, string, integer, etc.). The Details tab provides information about the data underlying the table, such as the last time it was updated and how many rows the table contains. Finally, the Preview tab shows the first few rows of the table so you can get a firsthand understanding of the organization and contents of the table.

## Compare BigQuery table contents to run selector

The SRA Run Selector allows users to search for SRA records via accession of Studies, Samples, Experiments, or Runs. Multiple query terms can be included by using a comma separated list of accessions. The requested records are displayed in a table format with 1 Run per row. Information common to all records in the query is displayed at the top under the 'Common Fields' section, while remaining metadata fields that vary between runs are included in the table underneath. 

Some metadata fields can be used as filters to limit your output to a subset of the full query result and once filtering and selection of your Runs of interest is complete, the dataset can be downloaded as a list of Run accessions or a table of Runs including the metadata fields. Note that this BigQuery table includes information from the SRA record as well as associated BioSample and Bioproject Records. 

Compare what you see in the BigQuery table to what is available in run selector, such as for [PRJNA839090](https://trace.ncbi.nlm.nih.gov/Traces/study/?acc=PRJNA839090&f=ww_sample_matrix_sam_s%3An%3Apost%2520grit%2520removal%3Ac&o=acc_s%3Aa). Note that there are more fields available in BigQuery than in run selector.

![run_selector](https://user-images.githubusercontent.com/33350988/195166432-99975a2a-1bc4-4058-945f-60a66777a5aa.PNG)

## Reference existing help documentation and ask any questions you might have

Looking at what is available in BigQuery, noting differences between what is available in run selector and in BigQuery, and referencing our [help documentation](https://www.ncbi.nlm.nih.gov/sra/docs/sra-cloud-based-metadata-table/), do you still have any questions?

----------------------------------------------------
# Exercise 2: Review taxonomy table and help docs

## Intro to nested interval indexing

For reference, see [Tropashko, 2004](https://arxiv.org/abs/cs/0402051). Briefly, for tree-like hierarchical structures, each node in the tree can be encode as a tuple, T1: (a, b), such that a < b. If we ensure that each child tuple, T2: (c, d), falls within the range of T1, such that a<=c<b and a<=d<b; we can use these indices to quickly and easily identify all nodes above and below a given node.

## Inspect table schema, details, and preview

Click the triangle ‘expand node’ next to the pinned ‘nih-sra-datastore’ entry in the left-hand Explorer panel to see the contents of the project. Then click the triangle ‘expand node’ next to the ‘sra_tax_analysis_tool’ entry to reveal the constituent tables. Click on the taxonomy table to open it in the main window. 

![bq_tax_schema](https://user-images.githubusercontent.com/33350988/195206582-8da58eb9-5ed2-4e8e-8cbf-d47a6052b11b.PNG)

You may then click on the ‘Schema’, ‘Details’, and ‘Preview’ tabs to further explore the contents of the table. The Schema tab gives information about the name of each field in the table and how that field is encoded (timestamp, string, integer, etc.). The Details tab provides information about the data underlying the table, such as the last time it was updated and how many rows the table contains. Finally, the Preview tab shows the first few rows of the table so you can get a firsthand understanding of the organization and contents of the table.

## Compare BigQuery table contents to the taxonomy web page

Compare what you see in the BigQuery table, to what is available in [NCBI Taxonomy](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi). Note that there is more information available on the website than in BigQuery.

![taxonomy1](https://user-images.githubusercontent.com/33350988/195207469-75721fd2-27d9-46ae-ae34-3760dc06d980.PNG)

![taxonomy2](https://user-images.githubusercontent.com/33350988/195207493-83072f6f-4a4c-494b-987f-4c5c5072653c.PNG)

## Reference existing help documentation and ask any questions you might have

Looking at what is available in BigQuery, noting differences between what is available in Taxonomy and in BigQuery, and referencing our [help documentation](https://www.ncbi.nlm.nih.gov/sra/docs/sra-cloud-based-taxonomy-table/), do you still have any questions?

----------------------------------------------------
# Exercise 3: Review STAT results table and help docs

## Inspect table schema, details, and preview 

Click the triangle ‘expand node’ next to the pinned ‘nih-sra-datastore’ entry in the left-hand Explorer panel to see the contents of the project. Then click the triangle ‘expand node’ next to the ‘sra_tax_analysis_tool’ entry to reveal the constituent tables. Click on the taxonomy table to open it in the main window. 

![bq_stat_preview](https://user-images.githubusercontent.com/33350988/195207922-5fc44f5d-fbb1-4855-948d-ffcce6b325b1.PNG)

You may then click on the ‘Schema’, ‘Details’, and ‘Preview’ tabs to further explore the contents of the table. The Schema tab gives information about the name of each field in the table and how that field is encoded (timestamp, string, integer, etc.). The Details tab provides information about the data underlying the table, such as the last time it was updated and how many rows the table contains. Finally, the Preview tab shows the first few rows of the table so you can get a firsthand understanding of the organization and contents of the table. Note that the ileft and iright values as unique per SRA record and that each record may have multiple rows, one for each taxa detected.

## Compare BigQuery table contents to the run analysis web page 

The SRA Run Analysis page allows users to see a representation of the results of STAT for each record in SRA, to assess what taxa might be present in the record. 

![analysis_tab](https://user-images.githubusercontent.com/33350988/195212521-35f55bd0-79da-4cfe-8ca5-f7022a730310.PNG)

Compare what you see in the BigQuery table, to what is exailable on the run analysis page, such as for [SRR21803617](https://trace.ncbi.nlm.nih.gov/Traces/?view=run_browser&acc=SRR21803617&display=analysis ). Note that there are more fields available in BigQuery than on the run analysis page.

## Reference existing help documentation and ask any questions you might have

Looking at what is available in BigQuery, noting differences between what is available on the run analysis web page and in BigQuery, and referencing our [help documentation](https://www.ncbi.nlm.nih.gov/sra/docs/sra-cloud-based-taxonomy-analysis-table/), do you still have any questions?

----------------------------------------------------
# Project A: Find SARS2 data with paired Illumina and ONT samples, generated using ARTICv3
## Step 1: Figuring out how to implement each filter individually

It is often useful to work out each filter individually initially to ensure they work as expected, and none return an empty result set

### Query 1: Filter by Organism

Organism contains the taxonomic name the record was submitted under and is cap-sensitive. Using <code>lower()</code> is helpful to avoid issues with capitlaization.

        select *
        from nih-sra-datastore.sra.metadata
        where lower(organism) = "severe acute respiratory syndrome coronavirus 2"

### Query 2: Filter by Platform

        select *
        from nih-sra-datastore.sra.metadata
        where lower(platform) = "illumina"

### Query 3: Find additional fields that may have primer strategy information

Some information may be entered in a variety of fields, so its useful to search for fields which might contain the information you are looking for. Note the use of <code>unnest()</code> to facilitate search against an <code>array</code> typed field. The use of <code>%</code> allows searching within strings for substrings, using it only at the start or end of a query string would mean that the result must end or start with your query. The opening <code>with</code> statement is known as a common table expression, or CTE, and is useful when constructing more complex queries.

        with runs as (
            select * 
            from nih-sra-datastore.sra.metadata 
            where lower(organism) = "severe acute respiratory syndrome coronavirus 2" 
        )
        select distinct a.k as value, "k" as field
        from runs,
        unnest(attributes) a
        where lower(a.k) like "%artic%" or lower(a.k) like "%primer%" or lower(a.v) like "%artic%" or lower(a.v) like "%primer%"

Which fields look useful to you? What do you think would happen without the CTE if we just queried directly against <code>nih-sra-datastore.sra.metadata</code>?
## Step 2: Putting it all together

Now that we know all our filters work, let try putting them all together.
    
Note the two subqueries within the CTE; we are asking for records where the associated biosample ID occurs in each (<code>and</code>) of two subqueries (one looking for Illumina and the other for ONT records)
### Query 4:

    with runs as (
        select * 
        from nih-sra-datastore.sra.metadata 
        where lower(organism) = "severe acute respiratory syndrome coronavirus 2"
            and biosample in (select distinct biosample from nih-sra-datastore.sra.metadata where lower(platform) = "illumina")
            and biosample in (select distinct biosample from nih-sra-datastore.sra.metadata where lower(platform) = "oxford_nanopore")
    )
    select *
    from runs,
    unnest(attributes) a
    where lower(a.k) in ("artic_primer_version_exp", "primers_sam", "amplicon__pcr_primer_protocol_run", "primer_design_sam", "artic_primers_sam", 
    "artic_protocol_version_exp", "artic_barcode_identifiers_sam", "amplification_method_sam", "sequencing_protocol_name_run", 
    "amplicon_pcr_primer_scheme_run") and lower(a.v) like "%3"

## Step 3: Grouping by collection date

Its often useful to look at some descriptive statistics of the data you've identified before conducting downstream analyses. Here will consider how to modify the above query to look at the distribution of collection dates among the records previously identified using <code>group by</code>. <code>group by</code> is an aggregate function, meaning it operates over the associated columns. When used, each value in the select statement must either have an aggregate function applied to it, or else be grouped by.
### Query 5:

    with runs as (
        select * 
        from nih-sra-datastore.sra.metadata 
        where lower(organism) = "severe acute respiratory syndrome coronavirus 2"
            and biosample in (select distinct biosample from nih-sra-datastore.sra.metadata where lower(platform) = "illumina")
            and biosample in (select distinct biosample from nih-sra-datastore.sra.metadata where lower(platform) = "oxford_nanopore")
    )
    select count(distinct biosample) as samples, collection_date_sam
    from runs,
    unnest(attributes) a
    where lower(a.k) in ("artic_primer_version_exp", "primers_sam", "amplicon__pcr_primer_protocol_run", "primer_design_sam", "artic_primers_sam", 
    "artic_protocol_version_exp", "artic_barcode_identifiers_sam", "amplification_method_sam", "sequencing_protocol_name_run", 
    "amplicon_pcr_primer_scheme_run") and lower(a.v) like "%3"
    group by collection_date_sam
    order by collection_date_sam desc