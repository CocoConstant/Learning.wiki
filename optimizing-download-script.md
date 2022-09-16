# 1.introduce background
The old download script is shown below, which includes some redundant codes, invalid functions and rate-limiting steps such as importing `BeautifulSoup` library that cause waste of time and frequent checking of the running situation. I intend to write a script that has faster speed and tidier codes than the old, with a function that automatically checks for omitted data and records it. And, my ideal script is one that can automatically go through the remaining steps and outputs what I want when I provide it with the processed data. 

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
# 2. process of optimization
## 2.1 optimization of download function
There are 1,023,845 sequences that need to be downloaded, so dramatically enhancing the download speed is the most desirable optimization for me to do. However, there is a vital drawback that limited bandwidth. So, for me, having two computers working at the same time is an available approach. For script, reducing redundant codes, optimising functions and improving readability are required for this optimization.  
  
Firstly, I optimized the download function. With the feature of downloading content chunk by chunk, the function reduces 0.2-0.7s for each file including 20 sequences, which means this optimization saves 6h at least. And the next optimation is that the `BeautifulSoup` library is expurgated improving the code readability. Moreover, it is more important that I learn some konwledge about the http protocol and how to use it more efficiently. Afterwards, I demonstrate the optimized download function in the following code block.  
```python
# get id information and fasta imformation and write info to file
def get_url_info_id(segment,num):

    # Using requests function get the id from term
    term_url = 'https://eutils.ncbi.nlm.nih.gov/entrez/eutils/esearch.fcgi?db=nucleotide&api_key=6e2f58038b074d964bb8b87f43623af7b508&term=' + ",".join(segment)
    term_info = requests.get(term_url).text

    id_pattern = re.compile(r'<Id>(\d+)</Id>')
    accession_id = re.findall(id_pattern, term_info)

    # get sequencing information from id
    fasta_url = 'https://eutils.ncbi.nlm.nih.gov/entrez/eutils/efetch.fcgi?db=nucleotide&rettype=fasta&id={}&api_key=6e2f58038b074d964bb8b87f43623af7b508'.format(','.join(accession_id))
    fasta_info = requests.get(fasta_url).text
    with open('/home/bio_kang/Learning/bioinformatics/sequence_{}.fasta'.format(num),'wb') as f, requests.get(fasta_url,stream=True) as info:
        for chunk in info.iter_content(chunk_size=256*1024):
            if not chunk:
                break
            f.write(chunk)
```


## 2.2 







```bash
cat ./*fasta > merge_16000.fasta
```

```bash
seqkit stat merge_16000.fasta
file               format  type  num_seqs        sum_len  min_len   avg_len  max_len
merge_16000.fasta  FASTA   DNA    320,000  9,307,671,346       57  29,086.5   32,221
```

```bash
seqkit rmdup --by-seq --ignore-case merge_16000.fasta > merge_16000_uniq.fasta
[INFO] 76251 duplicated records removed
```

```bash
seqkit stat merge_16000_uniq.fasta
file                    format  type  num_seqs        sum_len  min_len   avg_len  max_len
merge_16000_uniq.fasta  FASTA   DNA    243,749  7,095,422,036       57  29,109.5   32,221
```

```bash
scp merge_16000_uniq.fasta ouyangkang@192.168.61.8:/jdfssz1/ST_HEALTH/P20Z10200N0206/ouyangkang/virus_host_db
Password:
Verification code:
merge_16000_uniq.fasta                                                                100% 6921MB   9.9MB/s   11:38
```