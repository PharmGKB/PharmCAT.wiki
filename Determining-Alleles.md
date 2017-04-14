PharmCAT uses different algorithms to match allele definitions to variant call data. 

By default, we use the algorithm in this codebase called [NamedAlleleMatcher](NamedAlleleMatcher-101). The `NamedAlleleMatcher` was written specifically for use in PharmCAT.

PharmCAT also depends on an external matching algorithms named [Astrolabe](http://www.childrensmercy.org/Health_Care_Professionals/Research/Pediatric_Genomic_Medicine/Software_Tools/) that was developed outside of the PharmCAT project and developed by Children's Mercy Kansas City. This tool is run separately from PharmCAT but the results of the Astrolabe algorithm can be fed into PharmCAT to help supplement the final report.

Currently, Astrolabe is used for matching the CYP2D6 diplotypes and the `NamedAlleleMatcher` is used for all other gene diplotype matching.