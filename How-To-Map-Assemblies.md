## Converting CPIC guideline grc38 positions to grc37.d5 (as used by our pipeline):

1. In the CPIC translation table row four needs converting into into HGSV format for transition - for instance  g.94938683A>G should be NC_000010.11:g.94938683A>G.
 This can be achieved using Excel cut and paste (transpose) + concatenate:
 ![Excel cut paste and transpose](images/Concatenate.png)

2. Copy and paste column into http://www.ncbi.nlm.nih.gov/genome/tools/remap. Select grc38 as input build, and grc37.5 as output build and submit:
  ![NCBI Remap](images/Remapping.png)

3. Download annotation file and paste-transpose back into table. In order to correct format you will need to replace the duplicate strings by replacing .*?_ with a blank:
![Replace duplicate strings](images/Replace.png)

4. The new table now has grc37d5 positions (Note mapping must be checked!):
![Final table](images/Final_conversion.png)

5. Additionally a vcf can be produced, though the chr column will need editing to be completely compliant:
![Vcf](images/Vcf.png)