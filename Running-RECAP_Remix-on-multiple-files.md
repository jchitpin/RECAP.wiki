**Problem: You want to re-mix a bunch of bed files lumped into a single directory with RECAP.**   
**Solution:**

Create a table (table.txt) of matching treatment and control bed files and save it somewhere, like the directory containing the bed files to be re-mixed. 

Treatment | Control
------------ | -------------
ENCFF000aaa | ENCFF000aab  
ENCFF000bbb | ENCFF000bbc  
ENCFF001ccc | ENCFF001ccd

Read the table entries into two arrays. '-F,' specifies comma delimiter.  
> cd ~/ChIP-Seq/files \# directory containing your table  
> treatmentArray=($(awk -F, 'FNR > 1 {print $1}' table.txt))  
> controlArray=($(awk -F, 'FNR > 1 {print $2}' table.txt))  

Run RECAP_Re-Mix.sh with the saved table entries:  
> lengthArray=${#treatmentArray[@]}  
> for (( i=0; i<=${#treatmentArray[@]}; i++))  
> do  
>       treatmentFile=${treatmentArray[$i]}  
>       controlFile=${controlArray[@]}  
>       bash ~/ChIP-Seq/RECAP_Re-Mix.sh -i ~/ChIP-Seq/files/$treatmentFile -c controlFile -o ~/ChIP-Seq/files/ -m unequal -b 1  
> done  

If you're using a compute cluster and want to re-mix many datasets in parallel, remove the for loop. Replace the loop counter '$i' with the array job variable. 