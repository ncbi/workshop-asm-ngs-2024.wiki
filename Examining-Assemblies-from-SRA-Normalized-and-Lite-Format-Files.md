# Assemble Records using SKESA

    skesa --reads SRR9854072_1.fastq,SRR9854072_2.fastq --contigs_out SRR9854072_etl_assembly.fasta --use_paired_ends --memory 70 --cores 8

# Compare Results for Lite and Normalized File Formats

    makeblastdb -in SRR9854072_etl_assembly.fasta -dbtype nucl -out SRR9854072_etl_assembly_bastdb

    blastn -db SRR9854072_etl_assembly_bastdb -query SRR9854072_assembly.fasta -max_target_seqs 1 -outfmt "6 qacc sacc length qlen slen nident" -max_hsps 1 -num_threads 4 -out SRR9854072_el_v_lite_blast_results.tsv

    head -n35 SRR9854072_el_v_lite_blast_results.tsv

# Compare Quality Score Distributions