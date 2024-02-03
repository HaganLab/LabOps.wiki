# nf-core_fetchngs

## How to clone 

- Cloned as `git clone https://github.com/nf-core/fetchngs.git`
- renamed `mv fetchngs/ nfcore_fetchngs`

## How to run from shell in HPC using toy data

```
mkdir toyrun
echo PRJNA1068768 > ids.csv
proxy_on
module load nextflow
module load singularity/3.7.0
nextflow run ./fetchngs  --input ids.csv --input_type sra  --outdir /scratch/sid1df/PRJNA940201 --email amnah.siddiqa@cchmc.org -profile singularity
```

## How to submit as batch job

- batch command is `bsub <run-fetchngs.sh`
- and batch file (run-fetchngs.sh) is : 

```
#BSUB -W 24:00
#BSUB -n 4
#BSUB -M 10000
#BSUB -e /scratch/sid1df/logs/%J.err
#BSUB -o /scratch/sid1df/logs/%J.out

# load modules
module load nextflow/23.04.2
module load singularity/3.7.0

export http_proxy='http://sid1df:password@bmiproxyp.chmcres.cchmc.org:80'
export https_proxy='http://sid1df:password@bmiproxyp.chmcres.cchmc.org:80'

nextflow run nf-core/fetchngs \
--input /data/HaganLab/pipelines/ids.csv \
--input_type sra \
-profile singularity \
--workdir /scratch/sid1df/toydata_fetchngs \
--outdir  /scratch/sid1df/toydata \
--email amnahsiddiqa@gmail.com \
-c /data/HaganLab/pipelines/nextflow.config

```




Notes: 
- replace password and username with your own. 
- Both `nextflow run nf-core/fetchngs` or `nextflow run ./fetchngs \` would work. later being local copy. 
- For work around this: `WARNING: Could not load nf-core/config profiles: https://raw.githubusercontent.com/nf-core/configs/master/nfcore_custom.config` I created a local copy of this file and provide as custom config file  because somehow  it was not able to access the original nextflow root folder based file.
- I tried to set system vars on on local HPC environment as follows but had to incorporate them in shell batch file too.
```
unset http_proxy
export http_proxy='http://sid1df:password@bmiproxyp.chmcres.cchmc.org:80'
export https_proxy='http://sid1df:password@bmiproxyp.chmcres.cchmc.org:80'

```