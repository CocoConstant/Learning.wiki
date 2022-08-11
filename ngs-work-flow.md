# NGS流程

## 下载数据
### 数据库介绍
Sequence Read Archive (SRA) 是NCBI旗下的数据库之一，其作用是存储包括Illumina、454、IonTorrent、Complete Genomic、PacBio和OxfordNanpores在内的二代测序技术所产生的原始序列数据。  
(1)研究内容(study)。 在 SRA 数据库中， 研究课题的检索号(accession number)以前缀 DRP，ERP或SRP开头。  
(2)样本信息(sample)。 样本的检索号以前缀 DRS， ERS 或 SRS开头。 样本信息可以包括物种信息、 菌株(品系)信息、 家系信息、 表型数据、 临床数据， 组织类型等。  
(3)实验信息(experiment)。实验的检索号以前缀DRX， ERX 或 SRX 开头。  
(4) 数据信息，包括序列及其质量信息等， 在 SRA 数据库中以run 为单元存储。 run 的检索号以前缀 DRR， ERR 或SRR 开头。  

### 软件介绍
SRA Toolkit是NCBI官方提供的用于下载GEO以及SRA等数据库中数据的下载工具。  
下载地址：[点击查看](https://github.com/ncbi/sra-tools/wiki/01.-Downloading-SRA-Toolkit)  
Aspera与SRA Toolkit连用可以将下载速度提升。NCBI的ftp目前无法下载，可通过ENA 下载数据。  
```bash
# install software
wget https://ftp-trace.ncbi.nlm.nih.gov/sra/sdk/3.0.0/sratoolkit.3.0.0-ubuntu64.tar.gz
# decompressing file
tar -zxvf sratoolkit.3.0.0-ubuntu64.tar.gz
# modifing file name
mv sratoolkit.3.0.0-ubuntu64.tar.gz sratoolkit
# add to environmental variable
echo PATH=$PATH:/home/urname/your_pathway/sratoolkit/bin >> ~/.bashrc # absulote pathway
source ~/.bashrc
```

### 软件使用
下载数据使用`prefetch`  
```
# prefetch SRR_index
prefetch SRR20648442
```
![image](https://user-images.githubusercontent.com/110228235/184106419-45a9d0ad-2216-408b-accb-d0203c36ed54.png)  
下载后的数据是`sra`格式的，需要转换为`fastq`格式，这里使用`fastq-dump`  
转换格式之前需要判断测序类型是SE(Single-read)还是PE(Paired-end)  
```
# if output is 4 SE, 8 PE
fastq-dump -X 1 --split-spot -Z SRR955386.sra | wc -l
```

```
# convert form
fastq-dump SRR20648442.sra
```
![image](https://user-images.githubusercontent.com/110228235/184106794-fc5aa380-9879-4aaf-b67e-8e28afd32b11.png)
