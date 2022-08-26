> These are some records about a small program using `eutils` to install fasta files and my ideas when I confronted frustrations and challenges.
  
# Analysis
My original data is shown in the figure below. It consists of six columns including `Representative`, `Neighbor`, `Host`, `Selected lineage`, `Taxonomy name` and `Segment name` and two lines annotation information.

  
![original data](https://user-images.githubusercontent.com/110228235/186876038-2971ca99-e890-447c-b972-bbc5b2c2da2a.png)
  
  
***
  
  
I want to use `eutils` tool to download fasta files of virus. If I download these files one by one manually, I will crazy. Fortunately, these is a library named `requests` in python, which enable I to realize automatically downloading files. However, I need to analyze how to renew url before analyzing how to realize the automatical function.

  
The url of each `term` all has noly one discrepancy in the behind `term=` through observation, so the first step is extract the `Neighbor` column from original file.
  
`https://eutils.ncbi.nlm.nih.gov/entrez/eutils/esearch.fcgi?db=nucleotide&term=KY549147`  

***
  
  
And the url of `term` will generate a XML format information including the id, which can be used to download `fasta` file of virus when the id information added to url. So I need to extract the id from XML format. We can use `BeautifulSoup` to accomplish the step. 
  
`https://eutils.ncbi.nlm.nih.gov/entrez/eutils/efetch.fcgi?db=nucleotide&rettype=fasta&id=1193117600`
  
![image](https://user-images.githubusercontent.com/110228235/186882762-5fe2d7cf-cf8e-4469-b811-a856d11939ce.png)
  
  
***
  
Lastly, I utilise cycle to accomplish the automatical funtion. The whole through is displayed in here.


***
  
  
# Process
## data process
Firstly, I processed original file with `pandas` to get its `Neighbor` column. The **regular expression (RegExp)** emerged in my mind firstly, however, I just konwn using RegExp on `Linux` environment with `grep` and resulted in this idea died on the vine. I need to improve capacity on RegExp aspect. Fortunately, my colleagues zirui provided a good approach for me.  
    
I used `data = pd.read_table('taxid10239.nbr')` to process data, which generate the data including annotation information started with character `#`. I couldn't use the data as a normal dataframe. zirui told me that I can use the `comment` parameters of `pd.read_table()`, which can filter the line start with specified characters like `#`. After using codes below, I got a normal dataframe.
 ```
data = pd.read_table('taxid10239.nbr', comment='#', header=None, names=["Representative","Neighbor","Host","Selected lineage","Taxonomy name","Segment name"])
```
  
***

## extract information 
The dataframe format data was pretty easy to hand with just using `accession = list(data['Neighbor'])`.  
  
Extracting url information was unfamilar, finishing which comsume a lot time. I found relevant konwledge form Google and Baidu in order to finish simple sub-function of the automatical function like extracting id from XML data format.
  
This step is not difficult but need to improve.




```python
# Complete code

import pandas as pd
from bs4 import BeautifulSoup
import requests

data = pd.read_table('taxid10239.nbr', comment='#', header=None, names=["Representative","Neighbor","Host","Selected lineage","Taxonomy name","Segment name"]) # get information
accession = list(data['Neighbor']) # extract 'Neighbor' information

# Becauce the RetMax is 20, I slices their length with 20 and the last length is 13
for i in range(1,13051):
    segment = accession[(i-1)*20:i*20]
    
    # Using requests function get the id of term
    term_url = 'https://eutils.ncbi.nlm.nih.gov/entrez/eutils/esearch.fcgi?db=nucleotide&api_key=f7aed0f55f83d46ff0249e3e1830661bef08&term=' + ",".join(segment)
    term_info = requests.get(term_url).text
    soup = BeautifulSoup(term_info, 'html.parser')

    accession_id = [k.text for k in soup.find_all('id')] # get id

    # get sequencing information from id
    fasta_url = 'https://eutils.ncbi.nlm.nih.gov/entrez/eutils/efetch.fcgi?db=nucleotide&rettype=fasta&id={}&api_key=f7aed0f55f83d46ff0249e3e1830661bef08'.format(','.join(accession_id))
    fasta_info = requests.get(fasta_url).text

    # get fasta file
    with open("/home/bio_kang/Learning/Python/requests/data/sequence_{}.fasta".format(i), 'w') as f:
        f.write(fasta_info)
```

```python
# Complete code

import pandas as pd
from bs4 import BeautifulSoup
import requests

def info(segment):
    # Using requests function get the id of term
    term_url = 'https://eutils.ncbi.nlm.nih.gov/entrez/eutils/esearch.fcgi?db=nucleotide&api_key=f7aed0f55f83d46ff0249e3e1830661bef08&term=' + ",".join(segment)
    term_info = requests.get(term_url).text
    soup = BeautifulSoup(term_info, 'html.parser')

    accession_id = [k.text for k in soup.find_all('id')] # get id

    # get sequencing information from id
    fasta_url = 'https://eutils.ncbi.nlm.nih.gov/entrez/eutils/efetch.fcgi?db=nucleotide&rettype=fasta&id={}&api_key=f7aed0f55f83d46ff0249e3e1830661bef08'.format(','.join(accession_id))
    fasta_info = requests.get(fasta_url).text
    return fasta_info

def write_file(fasta_info,i):
    with open("/home/bio_kang/Learning/Python/requests/data/sequence_{}.fasta".format(i), 'w') as f:
        f.write(fasta_info)

# read information from taxid10239.nbr file
data = pd.read_table('taxid10239.nbr', comment='#', header=None, names=["Representative","Neighbor","Host","Selected lineage","Taxonomy name","Segment name"])

# extract 'Neighbor' information
accession = list(data['Neighbor']) 

for i in range(1,13051):
    segment = accession[(i-1)*20:i*20]
    fasta_info = info(segment)
    write_file(fasta_info, i)
```