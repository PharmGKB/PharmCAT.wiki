We expect the incoming VCF files to have the following properties:

* Build version must be specified in VCF metadata (using the `assembly` key in the `contig` header)
* Build version must be `b38` (i.e. `GRCh38`)
* The `CHROM` field must be in the format `chr##`
* All positions must be provided.  If a required position is missing, it is assumed that the position could not be called.
* Should only have data for a single sample.  If it's a multi-sample VCF file, only the first sample is used.
* The `QUAL` and `FILTER` columns are not read or interpreted. Any data lines in the file could be used. It is left to the user to remove data not meeting quality criteria *before* using it in PharmCAT.