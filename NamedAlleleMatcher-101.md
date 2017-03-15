The basic process:

1. Read in named allele definitions.
   Each named allele definition has a reference allele.  By default, any non-reference named allele that does not define a genotype for a given position will default to the reference value.
2. Read in sample data (VCF file), ignoring positions that are not used in the named allele definitions.
3. For each named allele definition (i.e. gene):
    1. If data is unphased, generate all posssible combinations of genotypes for the positions of interest.
    2. Attempt to match each combination to a named allele.<sup>[1](#notes)</sup>
    3. If there are matches, and data is unphased, try to build diplotypes by making sure that the genotype combinations are possible (i.e. must be genotype combinations must be complementary).
    4. If diplotypes can be found, they are scored and only the top-scoring diplotypes are returned.<sup>[2](#notes)</sup>




### Scoring

Each named allele is given a score based on the number alleles that have been defined.  This means that the reference allele will always have the maximum score.  For example, if a named allele definition is based on 5 positions, and _*2_ only has 2 positions defined, it gets a score of 2 while _*1_ will get a score of 5.<sup>[3](#notes)</sup>

A diplotype's score is the combined score of it's component named alleles.  A _*1/*2_ from the example above would have a score of 7.


### Missing Positions

If the sample data has missing positions that are required by a named allele definition, the position will be dropped from consideration.

This is the only reason the score for a diplotype might be different between two samples.


### Example

Given the following named allele definition:

|     | rs1 | rs2 | rs3 | rs4 | rs5 | score |
| --- | --- | --- | --- | --- | --- | ----- |
| *1  | C   | C   | T   | G   | A   | 5     |
| *2  | T   | T   |     |     |     | 2     |
| *3  |     |     |     | A   |     | 1     |
| *4  |     | T   | C   | G   |     | 3     |
| *5  |     |     | C   |     | T   | 2     |

And the following (unphased) sample data:

| rs1 | rs2 | rs3 | rs4 | rs5 |
| --- | --- | --- | --- | --- |
| C/T | C/T | T/T | G/A | A/A |

Given the potential permutations of those genotypes, will match _*1_, _*2_, and _*3_.

From that, plausible diplotypes are:

| Diplotype | Score     |
| --------- | --------- |
| _*1/*2_   | 5 + 2 = 7 |
| _*1/*3_   | 5 + 1 = 6 |
| _*2/*3_   | 2 + 1 = 3 |

Which results in _*1/*2_ being returned.

#### Missing rs4

If the sample data did not have any information on rs4, then the results would be the same, except the scores would be different:

| Diplotype | Score     |
| --------- | --------- |
| _*1/*2_   | 4 + 2 = 6 |
| _*1/*3_   | 4 + 1 = 5 |
| _*2/*3_   | 2 + 1 = 3 |


#### Missing rs2

If the sample data did not have any information on rs2, then the results would be different:

| Diplotype | Score     |
| --------- | --------- |
| _*1/*2_   | 4 + 1 = 5 |
| _*1/*3_   | 4 + 1 = 5 |
| _*2/*3_   | 2 + 1 = 3 |

As such, both _*1/*2_ and _*1/*3_ would be returned.


### Notes:

<sup>1</sup>:  If sample data is not phased and we do not assume the reference for missing positions in the definition, it is possible to have multiple matches for a single named allele.

<sup>2</sup>: This behavior can be modified to return all potential diplotype matches.

<sup>3</sup>: This score is the same irregardless of whether we assume the reference for missing positions.

