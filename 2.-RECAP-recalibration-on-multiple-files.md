**Problem: You have original and re-mixed peak calling summary files lumped into a single directory. You want to recalibrate the *p*-values of every dataset with matching original and re-mixed summary files.**   
**Solution:**

Create a table (table2.txt) of matching original and re-mixed summary files and save it somewhere, like the directory containing the summary files. 

Original | Re-Mixed
------------ | -------------
MACS.ENCFF000aaa.Original.txt | MACS.ENCFF000aab.Re-Mixed.txt 
MACS.ENCFF000bbb.Original.txt | MACS.ENCFF000bbc.Re-Mixed.txt  
MACS.ENCFF001ccc.Original.txt | MACS.ENCFF001ccd.Re-Mixed.txt 

Read the table entries into two arrays. '-F,' specifies comma delimiter.  
> cd ~/ChIP-Seq/files \# directory containing your table  
> treatmentArray=($(awk -F, 'FNR > 1 {print $1}' table2.txt))  
> controlArray=($(awk -F, 'FNR > 1 {print $2}' table2.txt))  

