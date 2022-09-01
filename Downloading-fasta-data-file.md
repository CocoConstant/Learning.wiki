> DECLARATION: THE DOCUMENT BELONGS TO PERSONAL PROPERTY, WHICH JUST PROVIDE FOR STUDYING AND REFERENCING. WITHOUT THE PERMISSION OF AUTHOR, EVERYONE CAN NOT FORWARD AND USE IT FOR COMMERCIAL PURPOSE. VIOLATING THIS DECLARATION UNDERTAKES THE CONSEQUENCE BY YOUR OWN ACCOUNT.
  
There are some records about downloading data through `eutils` tool, which including experences, frustrations and questions. 

Firstly, becauce there are 260993 `fasta` sequences need to be downloaded, I want to use `eutils` tool, that utilizes URL to download `fasta` files of virus, to accomplish automatically downloaded by python program. These is a library named `requests` whose function can utilize URL to get information, so it is the first step that understanding the URL structure is.   
  
All E-utility calls share the same base URL: `https://eutils.ncbi.nlm.nih.gov/entrez/eutils/`  
basci downlaoding url: `efetch.fcgi?db=<database>&id=<uid_list>&rettype=<retrieval_type>`  
basic searching url: `esearch.fcgi?db=<database>&term=<query>`.  
Here, the query information was downloaded but needed to filter. Using basic searching url to get information including id, and then extracted id information of it. Eventually, using id constructed a basci downloading information url to download.

The original data consists of six columns including `Representative`, `Neighbor`, `Host`, `Selected lineage`, `Taxonomy name` and `Segment name` and two lines annotation information started with `#`. I extrate `Neighbor` column information can be constructed basic searching url. The fasta file is nucleotide data stored in nucleotide database, so there should be `db=nucleotide`. The basic searching url is shown below. `fasta` file belongs to nucleotide database and the term information origins from my original data.  
```
https://eutils.ncbi.nlm.nih.gov/entrez/eutils/esearch.fcgi?db=nucleotide&term=KY549147
```
  
Using the basic searching url to get id information so that constructs basic downloading url like under.
```
https://eutils.ncbi.nlm.nih.gov/entrez/eutils/efetch.fcgi?db=nucleotide&rettype=fasta&id=1193117600
``` 
  
However, the second challenge is that how to check the integrality of data and I not take any measure to sure that. From August 26 to August 29, I don't have any approaches or ideas. My schoolmate, Chenchen, provided a possible approach that check the MD5 of every files, but I known few it.  
  
The third challege is how to guarantee 260993 all be downloaded. There was a strategy that extracts `term` information from each fasta file you downloaded and then compares with the raw data to get undownloaded `term`
  
***
  
  
# Process
## data process
Firstly, I processed original file with `pandas` to get its `Neighbor` column. The **regular expression (RegExp)** emerged in my mind firstly, however, I just konwn using RegExp on `Linux` environment with `grep` and resulted in this idea died on the vine. I need to improve capacity on RegExp aspect. Fortunately, my colleagues zirui provided a good approach for me.  
    
I used `data = pd.read_table('taxid10239.nbr')` to process data, which generate the data including annotation information started with character `#`. I couldn't use the data as a normal dataframe. zirui told me that I can use the `comment` parameters of `pd.read_table()`, which can filter the line start with specified characters like `#`. After using codes below, I got a normal dataframe.
  
In this step, I know it is essential that the tool of data processing like `pandas` library. So I need to intensively learn this aspect.
 ```
data = pd.read_table('taxid10239.nbr', comment='#', header=None, names=["Representative","Neighbor","Host","Selected lineage","Taxonomy name","Segment name"])
```
  
## extract information 
The dataframe format data was pretty easy to hand with just using `accession = list(data['Neighbor'])`.  
  
Extracting url information was unfamilar, finishing which comsume a lot time. I found relevant konwledge form Google and Baidu in order to finish simple sub-function of the automatical function like extracting id from XML data format.
  
This step is not difficult but need to being familar.

## loop statement
I make a logical error, when I written the loop statement, that the outer loop statement must do next step after the nested loop statement had accomplished.     
  
And I got some experiences that reducing loop statements or using the simple format of loop statements like `k.text for k in soup.find_all('id')` will 
dramastically improve your program speed.  
  
The complete codes are here.   
  
```python
# Complete code

import pandas as pd
from bs4 import BeautifulSoup
import requests
import re


# the function is designed to get fasta format information
def get_url_info(segment):

    # Using requests function get the id from term
    term_url = 'https://eutils.ncbi.nlm.nih.gov/entrez/eutils/esearch.fcgi?db=nucleotide&api_key=f7aed0f55f83d46ff0249e3e1830661bef08&term=' + ",".join(segment)
    term_info = requests.get(term_url).text
    soup = BeautifulSoup(term_info, 'html.parser')

    # get id
    accession_id = [k.text for k in soup.find_all('id')]

    # get sequencing information from id
    fasta_url = 'https://eutils.ncbi.nlm.nih.gov/entrez/eutils/efetch.fcgi?db=nucleotide&rettype=fasta&id={}&api_key=f7aed0f55f83d46ff0249e3e1830661bef08'.format(','.join(accession_id))
    fasta_info = requests.get(fasta_url).text
    return fasta_info


# this function is designed to write files
def write_file(fasta_info,name_num):
    with open("/home/bio_kang/data/virus_data/sequence_{}.fasta".format(name_num), 'w') as f:
        f.write(fasta_info)


# read information from taxid10239.nbr file
data = pd.read_table('/home/bio_kang/data/virus_data/taxid10239.nbr', comment='#', header=None, names=["Representative","Neighbor","Host","Selected lineage","Taxonomy name","Segment name"])

# extract 'Neighbor' information
accession = list(data['Neighbor']) 

undownloaded_term = []

for i in range(1,13051):
    segment = accession[(i-1)*20:i*20]
    try:
        fasta_info = get_url_info(segment)
        write_file(fasta_info, i)
    except:
        pattern = re.compile(r'[A-Z]{1,2}\d{5,6}')
        undownloaded_term = undownloaded_term + re.findall(pattern, fasta_info)

```

# result
Using grep command below show that there are totle 260785 data successfully downloaded but 208 data are not downloaded. And I noticed that I not use print statement. There is no any information when the program end of run.
```bash
grep -P '>(\w{1,2}\d+)' ./*.fasta | wc -l
```

I want to firstly find the files with flaws and then to find the specific data.  
The script is designed to find the omitted data files and the `/home/bio_kang/data/virus_data/sequence_13050.fasta` file is including 13 lines started with '>', which is right. I can utilize the serial number to find the specific data. 

```shell
#!/usr/bin/bash

location=$1

for fasta_file in $( ls $1/*.fasta )
do
	if [ $( grep -oP '^(>)[A-Z]{1,2}\d{5,6}' $fasta_file | wc -l ) -eq 20 ]
	then
		continue
	else
		echo $fasta_file
	fi
done
```

```
/home/bio_kang/data/virus_data/sequence_10884.fasta
/home/bio_kang/data/virus_data/sequence_11093.fasta
/home/bio_kang/data/virus_data/sequence_11185.fasta
/home/bio_kang/data/virus_data/sequence_11445.fasta
/home/bio_kang/data/virus_data/sequence_11561.fasta
/home/bio_kang/data/virus_data/sequence_11562.fasta
/home/bio_kang/data/virus_data/sequence_12163.fasta
/home/bio_kang/data/virus_data/sequence_12252.fasta
/home/bio_kang/data/virus_data/sequence_12456.fasta
/home/bio_kang/data/virus_data/sequence_12475.fasta
/home/bio_kang/data/virus_data/sequence_12569.fasta
/home/bio_kang/data/virus_data/sequence_12572.fasta
/home/bio_kang/data/virus_data/sequence_12607.fasta
/home/bio_kang/data/virus_data/sequence_12833.fasta
/home/bio_kang/data/virus_data/sequence_12850.fasta
/home/bio_kang/data/virus_data/sequence_12913.fasta
/home/bio_kang/data/virus_data/sequence_12974.fasta
/home/bio_kang/data/virus_data/sequence_12996.fasta
/home/bio_kang/data/virus_data/sequence_13001.fasta
/home/bio_kang/data/virus_data/sequence_13004.fasta
/home/bio_kang/data/virus_data/sequence_13050.fasta  # this file should include 13 lines
/home/bio_kang/data/virus_data/sequence_3210.fasta
/home/bio_kang/data/virus_data/sequence_3307.fasta
/home/bio_kang/data/virus_data/sequence_5224.fasta
/home/bio_kang/data/virus_data/sequence_5851.fasta
```
  
I intend to use the whole order number to download these files again, but primary program can't accomplish the task. Here is my another idea for ensuring all the data can be downloaded. Using `grep` command on Linux environment or regular expression in Python to match the accessions, its results contrast with raw data to get the accessions of omitted data. But, this step tentatively not is finished.(August 28)  
 
There is a intersting phenomenon. Through checking, there is a special `term` extracted by me named NCBI_GENOMES, which including a 10 ids. Other `term` all just have one id and its data size total is about 1G is greatly bigger than others.   
  
September 1st, Dr.HUANG asked me how many the downloaded sequence, I told him there are 260785 sequence had downloaded. However, I found a error or not took the repeated `term` into account. If took it into account, there should include 248779 sequence rather than 260785.