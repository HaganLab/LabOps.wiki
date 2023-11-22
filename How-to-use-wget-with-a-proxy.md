
1-Go to home on your server or computer using cd ~

2- Create a file using vim like `nano ~/.wgetrc`

3- Paste your proxy URL inside the file using as below:


```
use_proxy = on
http_proxy =  http://IP:port
https_proxy =  http://IP:port
ftp_proxy = http://IP:port
```

4- you can downlaod data then using follwoing:

```
wget -e use_proxy=yes -e ftp_proxy=$proxy ftp://user:pass@usftp21.novogene.com:21/01.RawData/H1201358730/H1201358730_1.fq.gz
```


