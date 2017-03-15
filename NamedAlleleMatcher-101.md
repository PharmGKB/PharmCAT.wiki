The basic process:

1. Read in named allele definitions.
   Each named allele definition has a reference allele.  By default, any non-reference named allele that does not define a genotype for a given position will default to the reference value.
2. Read in sample data (VCF file), ignoring positions that are not used in the named allele definitions.
3. For each named allele definition (i.e. gene):
    1. If data is unphased, generate all posssible combinations of genotypes for the positions of interest.
    2. Attempt to match each combination to a named allele.<sup>1</sup>
    3. If there are matches, and data is unphased, try to build diplotypes by making sure that the genotype combinations are possible (i.e. must be genotype combinations must be complementary).
    4. If diplotypes can be found, they are scored and only the top-scoring diplotypes are returned.<sup>2</sup>




### Scoring

Each named allele is given a score based on the number alleles that have been defined.  This means that the reference allele will always have the maximum score.  If a named allele definition is based on 8 positions, and _*2_ only has 2 positions defined, it gets a score of 2 while _*1_ will get a score of 8.<sup>3</sup>

A diplotype's score is the combined score of it's component named alleles.  A _*1/*2_ from the example above would have a score of 10.


### Missing Positions

If the sample data has missing positions that are required by a named allele definition, the position will be dropped from consideration.

This is the only reason the score for a _*1/*2_ might be different between to samples.




Notes:

<sup>1</sup>:  If sample data is not phased and we do not assume the reference for missing positions in the definition, it is possible to have multiple matches for a single named allele.

<sup>2</sup>: This behavior can be modified to return all potential diplotype matches.

<sup>3</sup>: This score is the same irregardless of whether we assume the reference for missing positions.

