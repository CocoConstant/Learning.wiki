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
There are 1,023,845 sequences that need to be downloaded, so dramatically enhancing the download speed is the most desirable optimization for me to do. However, there is a vital drawback that limited bandwidth. So, for me, having two computers working at the same time is an available approach. For script, reducing redundant codes, optimising functions and improving readability and speed as much as possible are required for this optimization.  
  
Firstly, I optimized the download function. With the feature of downloading content chunk by chunk, the function reduces 0.2-0.7s for each file including 20 sequences, which means this optimization saves 6h at least. And the next optimation is that the `BeautifulSoup` library is expurgated improving the code readability. Moreover, it is more important that I learn some konwledge about the http protocol and how to use it more efficiently. Afterwards, I demonstrate the optimized download function in the following code block.  
```python
# get id information and fasta imformation and write info to file
def get_url_info_id(segment,num):

    # Using requests function get the id from term
    term_url = 'https://eutils.ncbi.nlm.nih.gov/entrez/eutils/esearch.fcgi?db=nucleotide&api_key=YOUR_API&term=' + ",".join(segment)
    term_info = requests.get(term_url).text

    id_pattern = re.compile(r'<Id>(\d+)</Id>')
    accession_id = re.findall(id_pattern, term_info)

    # get sequencing information from id
    fasta_url = 'https://eutils.ncbi.nlm.nih.gov/entrez/eutils/efetch.fcgi?db=nucleotide&rettype=fasta&id={}&api_key=YOUR_API'.format(','.join(accession_id))
    fasta_info = requests.get(fasta_url).text
    with open('/YOUR_WORKPATH/sequence_{}.fasta'.format(num),'wb') as f, requests.get(fasta_url,stream=True) as info:
        for chunk in info.iter_content(chunk_size=256*1024):
            if not chunk:
                break
            f.write(chunk)
```
And, I tried this script downloading data with the above optimization impetuously. Emerging a few questions and drawbacks, the script couldn't check and record these incomplete data, and avoided duplicately downloading data.  Fortunately, I learned a few lessons from it. (1) using set is more efficient than list, (2) before running script, deal with the data appropriately, (3) using python does not mean every step use python, with the feature of faster and tidier code in bash environment processing text information.  

I total downloaded 16,000 fasta file consisting of 320,000 sequences and 76251 duplicated sequences were removed using `seqkit` with paramater `--by-seq`. And, the basic situation of sequences was exhibited in following. 
```bash
cat ./*fasta > merge_16000.fasta

seqkit stat merge_16000.fasta
file               format  type  num_seqs        sum_len  min_len   avg_len  max_len
merge_16000.fasta  FASTA   DNA    320,000  9,307,671,346       57  29,086.5   32,221

seqkit rmdup --by-seq --ignore-case merge_16000.fasta > merge_16000_uniq.fasta
[INFO] 76251 duplicated records removed

seqkit stat merge_16000_uniq.fasta
file                    format  type  num_seqs        sum_len  min_len   avg_len  max_len
merge_16000_uniq.fasta  FASTA   DNA    243,749  7,095,422,036       57  29,109.5   32,221

scp merge_16000_uniq.fasta virus_host_db
Password:
Verification code:
merge_16000_uniq.fasta                                                                100% 6921MB   9.9MB/s   11:38
```
## 2.2 optimization of recording function
Using above mentioned lessons, I aim to supplement recording function of this script. Primarily, the checking intergrity of each downloaded file is nesserary. Because the incomplete file means that there are a number of ineffective accessions, which need people check its manually to comfirm what cause this, the function is vital in my perspective.
```python
def check_intergrity(num):
    with open('{}/sequence_{}.fasta'.format(location, num), 'r') as seq:
        info = seq.read()

    pattern_len = re.compile(r'>')
    len_num = len(re.findall(pattern_len, info))

    if len_num != 20:
        with open('/home/bio_kang/train/install/check_record.txt', 'a') as rec:
            rec.write(str(num)+'\n')
```

Next, to avert duplicately downloading, it is appropriate that to record downloaded accessions is an approach. This function has realized in previous downloading task, thus it is not difficult.
```python
def record_download(num):
    with open('{}/sequence_{}.fasta'.format(location, num), 'r') as seq:
        info = seq.read()
    pattern_accession_record = re.compile(r'>[A-Z]{1,2}\d+')
    download_record = re.findall(pattern_accession_record, info)
    with open('/home/bio_kang/train/install/download_record.txt', 'a') as download:
        download.writelines(list(map(lambda x:x.strip('>')+'\n', download_record)))
```

```python
#!/home/bio_kang/software/anaconda3/bin/python


# import essential library
import re
import requests
import sys


# data storage location
location = sys.argv[1]

# circular number
circular_num = int(sys.argv[2])

# this function is designed to get sequence information
def get_info_from_url(segment, num):

    # Using requests function get the id from term url
    term_url = 'https://eutils.ncbi.nlm.nih.gov/entrez/eutils/esearch.fcgi?db=nucleotide&api_key=6e2f58038b074d964bb8b87f43623af7b508&term=' + ",".join(segment)
    term_info = requests.get(term_url,timeout=(6,60)).text # to avoid script running but ineffective

    id_pattern = re.compile(r'<Id>(\d+)</Id>')
    accession_id = re.findall(id_pattern, term_info)

    # get sequencing information from id
    fasta_url = 'https://eutils.ncbi.nlm.nih.gov/entrez/eutils/efetch.fcgi?db=nucleotide&rettype=fasta&id={}&api_key=6e2f58038b074d964bb8b87f43623af7b508'.format(','.join(accession_id))
    with open('{}/sequence_{}.fasta'.format(location, num),'wb') as f, requests.get(fasta_url,stream=True, timeout=(6,60)) as info:
        for chunk in info.iter_content(chunk_size=256*1024):
            if not chunk:
                break
            f.write(chunk)


# this function is designed to check whether the file includes 20 sequences
def check_intergrity(num):
    with open('{}/sequence_{}.fasta'.format(location, num), 'r') as seq:
        info = seq.read()

    pattern_len = re.compile(r'>')
    len_num = len(re.findall(pattern_len, info))

    if len_num != 20:
        with open('/home/bio_kang/train/install/check_record.txt', 'a') as rec:
            rec.write(str(num)+'\n')
    
# this function is designed to record downloaded accession
def record_download(num):
    with open('{}/sequence_{}.fasta'.format(location, num), 'r') as seq:
        info = seq.read()
    pattern_accession_record = re.compile(r'>[A-Z]{1,2}\d+')
    download_record = re.findall(pattern_accession_record, info)
    with open('/home/bio_kang/train/install/download_record.txt', 'a') as download:
        download.writelines(list(map(lambda x:x.strip('>')+'\n', download_record)))

# accomplish the download function

with open('/home/bio_kang/train/install/remain_data.txt', 'r') as rem:
    data = rem.read().strip('\n').split('\n')

for num in range(circular_num):
    segment = data[num*20:(num+1)*20]

    with open('/home/bio_kang/train/install/download_record.txt', 'a+') as download:
        download_data = download.read().strip('\n').split('\n')


    try:
        if set(download_data) > set(segment):
            continue
        else:
            get_info_from_url(segment, num)
            check_intergrity(num)
            record_download(num)
    except:
        with open('/home/bio_kang/train/install/error_record.txt', 'a') as err:
            err.write(str(num)+'\n')
```