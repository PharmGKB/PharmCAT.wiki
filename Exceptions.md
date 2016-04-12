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


# Exceptions table and Rules

| Gene,Note,Pattern to match,Exception type,Warning                                                                                                                                                                                                                                                                                                                                                                                                                                                                                | 
|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------| 
| CYP2C19,"For calling *17, have to check for other *4B allele. If it is MISSING from file (so in reality cant tell if this is a *4 or not), then say PROBABLY *17 BUT CANT RULE OUT *4B which is no function vs. increased function (*17)","if gene name cyp2c19 potential_haplotype is *17, check whether 4B has any positions missing. If it does print exception",ambiguity,"Haplotype matches *17 (increased function), however due to the lack of coverage for *4B we can't also rule out this position (no function) .  " | 
| TPMT,"Warning on *1/*3A  in this particular case, assume variants are NOT trans (this is a big exception!) because we know odds are they are on same chromosome. But report PROBABLY *1/*3A but cant rule out *3B/*3C",if gene name is TPMT and potential diplotype is *1/*3A print warning,ambiguity,We have detected *1/*3A. Most likely the diplotype is *1/*3A but  *3B/*3C can't be ruled out.                                                                                                                            | 
| TPMT,"                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           | 
| (be sure to have footnote that table is on reverse complement)",if Gene name is TMPT,footnote,CPIC table refers to the reverse strand.                                                                                                                                                                                                                                                                                                                                                                                           | 
| CYP2C9,confirm that deletion for *25 is represented the same in the VCF and in the reference tables,"* this is more an input vcf issue, will be solved with the vcf normalizing.",,                                                                                                                                                                                                                                                                                                                                              | 
| VKORC1,"                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | 
| ONLY USE single SNP for European Americans                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       | 
| EXCEPTION on every output for this gene:                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | 
| provide caveats for AA known variants and links (this needs to be provided by scientists to programmers!)                                                                                                                                                                                                                                                                                                                                                                                                                        | 
| language for guideline being outdated",if gene name is VKORC1,footnote,"Draft (Michelle to finalize):  This haplotype only uses a single position, and may not be applicable  to all populations."                                                                                                                                                                                                                                                                                                                               | 
| UGT1A1,"Some might have the count #, some might have the TA repeat written out - need to handle each case? disclaimer on repeat in case technology is wrong                                                                                                                                                                                                                                                                                                                                                                      | 
| ",if gene name is UGT1A1,footnote,This genes relies on a multiple repeat to differentiate between several star allelles.  Some technologies may struggle to make this call accurately.                                                                                                                                                                                                                                                                                                                                           | 
| UGT1A1,"We know that *28 and *80 are typically found on the same allele, so if *28 AND *80 is seen, DO NOT go with the standard assumption that they are in trans=*28/*80. INSTEAD, assume they are both on the same allele. Breaks the trans assumption rule!",if gene name is UGT1A1 and diplotype is *28/*80.,ambiguity,"We have detected matches to *8 and *28.  These are usually seen in trans suggesting subject is *1/*8+*28, however we cannot rule out *8/*28."                                                        | 
| DPYD,"include the rs67376798T>A variant (no star-allele definition) in the CPIC gene table                                                                                                                                                                                                                                                                                                                                                                                                                                       | 
| assume different chromosomes (trans) just like all of the * alleles                                                                                                                                                                                                                                                                                                                                                                                                                                                              | 
| report it as rs67376798T>A - e.g. *1/rs67376798T>A                                                                                                                                                                                                                                                                                                                                                                                                                                                                               | 
| *2B is a *1/*2B OR *2A/*5                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        | 
| be careful with *7 - tricky indel",Can be solved with addition to table and checking *7 works in vcf normalization,,                                                                                                                                                                                                                                                                                                                                                                                                             | 
| CYP3A5,"Intronic SNPs are very important for calling this gene, but some input files may not have them if they came from exomes (theoretically we dont care how the input file was generated but we know its going to mess with the calls for this gene)                                                                                                                                                                                                                                                                       | 
| Need a default statement that says there is a functional variant in the intron that you did not provide  may want to do further testing",if gene name is CYP3A5 and rs124 is missing and rs1345 is missing or rs5678 is missing (need to provide input of rsids +-bp from snp boundary),ambiguity,There was one of more functional variants in an intron; intronic variants are important for CYP3A5 so you want to do further testing.                                                                                        | 

# Example json to encapsulate the relevant rules

{{
  "rules": {
    "rule": {
      "rule_name": "CYP2C19 *17 check for *4B",
      "version": "1.0",
      "gene": "CYP2C19",
      "matches": ["GENE_NAME==CYP2C19", "*4B_COVERAGE==INCOMPLETE"],
      "exception_type": "ambiguity",
      "message": "Haplotype matches *17 (increased function), however due to the lack of coverage for *4B we can't also rule out this position (no function)."
    }
  }
}}
