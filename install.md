> These are some records about a small program using `eutils` to install fasta files and my ideas when I confronted frustrations and challenges.
  
# Analysis
Becauce there are 260993 `fasta` files need to be downloaded, I want to use `eutils` tool, that utilizes URL to download fasta files of virus, to accomplish automatically downloaded by python program. These is a library named `requests` whose function can utilize URL to get information, so it is the basic step that understanding the URL structure can be used by `eutils` is.   
  
All E-utility calls share the same base URL: `https://eutils.ncbi.nlm.nih.gov/entrez/eutils/`, basci downlaoding: `efetch.fcgi?db=<database>&id=<uid_list>&rettype=<retrieval_type>` and basic searching: `esearch.fcgi?db=<database>&term=<query>`. Using searching URL to get downloading required information and constructing a downloading URL including id information is the first challenge for the program.

The original data consists of six columns including `Representative`, `Neighbor`, `Host`, `Selected lineage`, `Taxonomy name` and `Segment name` and two lines annotation information. I extrate `Neighbor` column is information can be seen as searching. The searching URL is shown below. `fasta` file belong to nucleotide database and the term information origins from my original data.  
```
https://eutils.ncbi.nlm.nih.gov/entrez/eutils/esearch.fcgi?db=nucleotide&term=KY549147
```
  
Using the searching URL to get id information constructs downloading URL like under.
```
https://eutils.ncbi.nlm.nih.gov/entrez/eutils/efetch.fcgi?db=nucleotide&rettype=fasta&id=1193117600
``` 
  
However, there are some question I worried. Firstly, I don't know how to sure the integrality of each downloading data. Secondly, checking its

***
***
  
  
I want to use `eutils` tool to download fasta files of virus. If I download these files one by one manually, I will crazy. Fortunately, these is a library named `requests` in python, which enable I to realize automatically downloading files. However, I need to analyze how to renew url before analyzing how to realize the automatical function.

  
The url of each `term` all has noly one discrepancy in the behind `term=` through observation, so the first step is extract the `Neighbor` column from original file.
  
`https://eutils.ncbi.nlm.nih.gov/entrez/eutils/esearch.fcgi?db=nucleotide&term=KY549147`  

***
  
  
And the url of `term` will generate a XML format information including the id, which can be used to download `fasta` file of virus when the id information added to url. So the next step is extract the id from XML format information. There is a library called `BeautifulSoup` can accomplish the XML format information.
  
`https://eutils.ncbi.nlm.nih.gov/entrez/eutils/efetch.fcgi?db=nucleotide&rettype=fasta&id=1193117600`

  
***
  
Lastly, I utilise loop statement to accomplish the automatical funtion, which is the last step.   
The work is simplified to three steps. 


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