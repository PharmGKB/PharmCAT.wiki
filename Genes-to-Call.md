The following is a list of genes we will make allele calls for.

* CFTR
* CYP2C19
* CYP2C9
* CYP2D6
* CYP3A5
* DPYD
* IFNL3
* SLCO1B1
* TPMT
* UGT1A1
* VKORC1

_The following genes will **not** be called in this round._ 

* G6PD
* HLA-B


## Allele Translations

The allele translations for these genes can be found in the [cpic-data repo](https://github.com/PharmGKB/cpic-data). Genes that do not have a translation table in the cpic-data repo can use the [PharmGKB haplotype definitions](https://www.pharmgkb.org/search/browse.action?browseKey=haplotypeGenes) instead.


## Gene-specific Notes

### CYP2C19

For calling \*17, have to check for other \*4B allele.  If it is MISSING from file (so in reality can’t tell if this is a \*4 or  not), then say PROBABLY \*17 BUT CAN’T RULE OUT \*4B which is no function vs. increased function (\*17)
 
### TPMT

Warning on \*1/\*3A – in this particular case, assume variants are NOT trans (this is a big exception!) because we know odds are they are on same chromosome.  But report PROBABLY \*1/\*3A but can’t rule out \*3B/\*3C

(be sure to have footnote that table is on reverse complement)
 
### VKORC1

* ONLY USE single SNP for European Americans
* EXCEPTION on every output for this gene:
	* provide caveats for AA known variants and links (this needs to be provided by scientists to programmers!)
	* language for guideline being outdated
 
### CYP2C9

confirm that deletion for \*25 is represented the same in the VCF and in the reference tables
 
### SLCO1B1

No notes, should be straight-forward with general assumptions
 
### UGT1A1

Some might have the count #, some might have the TA repeat written out - need to handle each case?
disclaimer on repeat in case technology is wrong

We know that \*28 and \*80 are typically found on the same allele, so if \*28 AND \*80 is seen, DO NOT go with the standard assumption that they are in trans=\*28/\*80.  INSTEAD, assume they are both on the same allele.
Breaks the trans assumption rule!
 
### DPYD

* include the rs67376798T>A variant (no star-allele definition) in the CPIC gene table
* assume different chromosomes (trans) just like all of the \* alleles
* report it as rs67376798T>A - e.g. \*1/rs67376798T>A

\*2B is a \*1/\*2B OR \*2A/\*5

be careful with \*7 - tricky indel
 
### CYP3A5

Intronic SNPs are very important for calling this gene, but some input files may not have them if they came from exomes (theoretically we don’t care how the input file was generated but we know it’s going to mess with the calls for this gene) 

Need a default statement that says there is a functional variant in the intron that you did not provide – may want to do further testing
