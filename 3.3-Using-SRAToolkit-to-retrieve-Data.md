# Using SRAToolkit to get a FASTQ file

    prefetch SRR9854072 

    fasterq-dump SRR9854072

## What File Format was retrieved?

    head SRR9854072_1.fastq

# Using the SDL Service to Find Locations for File-Types for an Accession

    wget -q "https://locate.ncbi.nlm.nih.gov/sdl/2/retrieve?acc=SRR9854072&accept-alternate-locations=yes" -O - | jq -r '.result[].files[].locations[] | [.service, .region, .link] | @tsv' | column -t

# Using toolkit to retrieve data from a specific location

    prefetch https://sra-download-internal.ncbi.nlm.nih.gov/sos5/sra-pub-zq-16/SRR009/854/SRR9854072.sralite.1

    fasterq-dump SRR9854072

# Using CSP CLI to copy data

    gcp cp https://storage.googleapis.com/sra-pub-zq-102/SRR9854072/SRR9854072.zq.1

-----------------------------------
# Generally for most machines where fastq is the expected output we would recommend using prefetch then fasterq-dump.
prefetch <accession>
- if wanting to force a specific version of the run you can configure the toolkit to prefer full quality or reduced quality with vdb-config
vdb-config -Q <yes|no> yes = lite  no = normalized
and prefetch can be asked to force lite and fail if lite is not available
prefetch --eliminate-quals <accession>

# using sdl to find file locations
- SDL can be used to locate and download SRA data directly. This is most useful for when downloading data with a tool like a commercial cloud provider's CLI.
- The base URL with documentation for using the service is here.
https://www.ncbi.nlm.nih.gov/Traces/sdl/2/
- To see all types and locations of files available for an accession, the locality function is used with at least one accession.
https://www.ncbi.nlm.nih.gov/Traces/sdl/2/locality?acc=SRR24727461
- To get a URL to a data file the retrieve function is used with at least one accession and often with additional options specified to ensure the correct type and location of file is returned in the URL.
https://www.ncbi.nlm.nih.gov/Traces/sdl/2/retrieve?acc=SRR24727461&zqa=zr&location=gs.us-east1&capability=can-pay:gs

# The zqa option is used to specify preferences or requirements for the type of data file returned. All options are listed in the documentation page for SDL, in this case we are using 'zr' which with prefer SRA Lite but accept Normalized depending on availability.
- We are specifying the location of Google cloud services with a location of us-east1 and because there may be overhead charges from Google we also need to indication to SDL that we are able to pay for those charges using the capability option.
# using toolkit to fetch from a specific location
- Toolkit is designed to configure the options and preferences that would be provided to SDL to give a single best URL for accessing data. You can use the vdb-configure tool either in the interactive gui mode (-i) or as a command line tool to specify which format of data if preferred and provide the billing credentials to be passed along to the cloud service providers to be charged for fees like egress or other overhead charges.  However the SRA Toolkit prefetch tool can also be used by providing a URL or will accept the --location option that uses the same format as SDL to specify a specific provider and region to access data from.
- prefetch SRR24727461 --location gs.us-east1
# using toolkit to dump a local file
- If a run was downloaded using prefetch then toolkit will be able to locate and access the run automatically. However if the run was downloaded manually using a cloud platform CLI or was moved after download you will likely need to provide the local location of the run to the toolkit. In this case a path can be provided to prefetch.
fasterq-dump /path/to/run/SRR24727461