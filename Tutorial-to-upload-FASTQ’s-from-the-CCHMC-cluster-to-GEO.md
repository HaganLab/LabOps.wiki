
1)	In the CCHMC cluster use the tmux to open a new session for 120 hours (5days) depending on file size and the initiate tmux
To leave the session type tmux detach to reconnect tmux attach

```
#** alternatively, you can open a job for 5 days (120h) ** 

bsub -W 120:00 -n 1 -M 2000 -Is bash
```

Note: sending the upload as a job didn’t work for me..

2)	Login to your GEO account and get your username password 
https://www.ncbi.nlm.nih.gov/geo/info/submissionftp.html
use the command of lftp below, replace the * with the GEO generated password in step 2 (see image below)
(run: module load lftp and then the commands below)
![Screenshot 2023-11-22 at 7 35 31 AM](https://github.com/amnahsiddiqa/resource_guide/assets/28387956/da5de841-6d03-40b8-9c29-5891b4bfefc7)

3)	Create MD5 files to all FASTQ in a folder and sub folders with the command:
 `find . -type f -name \*.fastq.gz -exec md5sum-lite {} \; | tee -a md5sums.txt`

4)	Complete the “seq_template.xlsx” file, add the fastq’s and MD5 file names and supplementary files such as counts table or meta data for RAN Seq 

5)	Upload the supp files and seq_templare to GEO folder and email the GEO team when all is done, if you want a to create a super series tell GEO in the email that the folders you have uploaded are a part of a series, they will get consecutive accession numbers and the entire series will get a new accession number.


Credits: Roy Moscona