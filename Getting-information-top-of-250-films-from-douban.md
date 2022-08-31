> DECLARATION: THE DOCUMENT BELONGS TO PERSONAL PROPERTY, WHICH JUST PROVIDE FOR STUDYING AND REFERENCING. WITHOUT THE PERMISSION OF AUTHOR, EVERYONE CAN NOT FORWARD AND USE IT FOR COMMERCIAL PURPOSE. VIOLATING THIS DECLARATION UNDERTAKES THE CONSEQUENCE BY YOUR OWN ACCOUNT.  
  
There are some records about infrustration when I want to get information of top 250 films on DouBan website in order to construct graph database.  
  
The first challenge is how to obtain these information I wanted using improvable tools to accomplish this task. I intent to use `requests` library and `re` library to do this. Here I defined a function to get the page information to reduce the times of repeatedly using. But, when I first used it to get information not setting the rest time, which resulted in that my IP was prohibited by DouBan website because of fast visit times being seen as a robot. I next time use url to get information will remember that.  
  
```python
import requests
from bs4 import BeautifulSoup
import pandas as pd
import random
import time
import re

# the function is designed to get url information
def get_url_info(url):
    headers = {'User-Agent':'Mozilla/5.0 (Windows NT 6.1; WOW64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/63.0.3239.132 Safari/537.36 QIHU 360SE'}
    try:
        info = requests.get(url, headers=headers).text.encode('gbk', 'ignore').decode('gbk')
        soup = BeautifulSoup(info, 'html.parser')
        return soup
    except:
        print('Sorry! The film information is not got')
```
  
I started to use the defined function to get html page information. Here, Dr.Huang told me that you should download the html page to reduce times of using `requests` library to prevent prohibition from website. I adopted his suggestion and downloaded 10 html pages information that have a similar name `film_page_num.html`, which all shown in the pathway `Learning/Python/film_project/`. And then I got `score`, `year` , `vote` and `url` information from these pages using regular expression. Here are above codes.  
  
```python
# download 10 htlm pages information store in local disk.
for i in range(10):
    time.sleep(random.randint(1,3))
    page_info = get_url_info('https://movie.douban.com/top250?start={}&filter='.format(i*25))
    with open('/home/bio_kang/Learning/Python/film_project/film_page_{}.html'.format(i), 'w') as f:
        f.write(str(page_info))
```
  
```python
# information
urls = [] # each film url
votes = [] # the vote people number
scores = [] # the score of film
names = [] # film name

for i in range(10):
    with open('/home/bio_kang/Learning/Python/film_project/film_page_{}.html'.format(i), 'r') as f:
        page_info = f.read()

        pattern_url = re.compile(r'<a class="" href="(.*?)">')
        pattern_vote = re.compile(r'<span>(\d+.*?)</span>')
        pattern_score = re.compile(r'<span class="rating_num" property="v:average">(.*?)</span>')
        pattern_name = re.compile('<span class="title">([^\s].*?)</span>')

        urls = urls + re.findall(pattern_url, page_info)
        votes = votes + re.findall(pattern_vote, page_info)
        scores = scores + re.findall(pattern_score, page_info)
        names = names + re.findall(pattern_name, page_info)
```
  
And Dr.Huang suggested that make two function, one of which specially download the page information or other information and another is special to check the information whether completely download. Consequently, though I not generated a smart idea, I planed on creating a file including the url information. If current url in the file, the function will not use the url to obtain information. If not, the function will add the url to the file and use it to get information. Here is the checking function codes.  
  
```python
def check(url):
    with open('/home/bio_kang/Learning/Python/film_project/download.csv','r') as f: # overlop write
        downloads = f.read().strip('\n').split('\n')
        if url in downloads:
            return "False"
        else:
            with open('/home/bio_kang/Learning/Python/film_project/download.csv', 'r+') as k:
                url_add = k.read().strip('\n').split('\n')
                url_add = list(set(downloads))
                url_add.append(url)
            with open('/home/bio_kang/Learning/Python/film_project/download.csv', 'w') as j:
                j.write("\n".join(url_add))
            return "True" 
```
  
The next step is use two functions to get html information of each film information, which I got identical strategy to download the html information to reduce the visit times to anti-anti-crawler mechanism. All these film html information in the path `Learning/film_project/film_info` and their name also take similar way like `film_num.html`. This step approximately consumed 12 minutes and the codes were shown below.  
  
```python
# get everyone film information of html
for url in urls:
    if check(url) == 'True':
        time.sleep(random.randint(1,3))
        print('the program have started downloading {} film'.format(urls.index(url)))
        film_info = get_url_info(url)
        with open('/home/bio_kang/Learning/Python/film_project/film_info/film_{}.html'.format(urls.index(url)), 'w') as f:
            f.write(str(film_info))
            print('the program finish downloading {} film'.format(urls.index(url)))
    else:
        continue
```
  
Here, all the needed information were got and then getting useful information from the original html files was the frustration I confronted. I intended to use `BeautifulSoup` library to realize this step, but it is unfamiliar and obscure that understanding file's attribution and taking corresponding function to find information was. Through seeking references from the Internet, I determined to take a regular expression method with `re` library to do this. In this step, the practice enhanced my capacity for using regular expression. And I have to marvel regular expression great power for its ability to extract text information.  
  
```python
uni_num = []
years = []
countries = []
directors = []
actors = []
descriptions = []
for i in range(250):
    with open('/home/bio_kang/Learning/Python/film_project/film_info/film_{}.html'.format(i), 'rb') as f:
        film_info = f.read().decode('utf-8')

        pattern_uni_num = re.compile(r'<span class="pl">IMDb:</span> (.*?)<br/>') # unique number
        pattern_year = re.compile(r'<span class="year">\((.*?)\)</span>') # year
        pattern_country = re.compile(r'<span class="pl">制片国家/地区:</span>(.*?)<br/>') # country
        pattern_director = re.compile(r'<meta content=(.*?) property="video:director"/>') # director
        pattern_actor = re.compile(r'<meta content="(.*?)" property="video:actor"/>') # actors
        pattern_description = re.compile(r'<meta content="(.*?)property="og:description">') # description

        uni_num.append(str(re.findall(pattern_uni_num, film_info)).strip("[]").strip("'"))
        years.append(str(re.findall(pattern_year, film_info)).strip("[]").strip("'"))
        countries.append(str(re.findall(pattern_country, film_info)).strip("[]").strip("'").split('/')[0])
        directors.append(re.findall(pattern_director, film_info))
        actors.append(re.findall(pattern_actor, film_info))
        descriptions.append(str(re.findall(pattern_description, film_info)).strip('[]').strip('\''))
```
  
Eventually, the last step was to convert the list data format to dataframe format and then writed the data to a file. This step was easy but important will influence the downstream analysis. The first time data file was ugly because of discrepancy between the number of actors, different data formats in one table and messy code. In order to optimate the table, I processed data again. The step all codes are in the code block below.  
  
```python
# votes
new_votes = []
for vote in votes:
    pattern = re.compile(r'\d+')
    new_votes.append(str(re.findall(pattern, vote)).strip('[]').strip('\''))

# directors
new_director = []
for director in directors:
    if len(director) > 1:
        new_director.append(str(director[0]).strip('[]').strip('\'').strip('\"'))
    else:
        new_director.append(str(director).strip('[]').strip('\'').strip('\"'))

# actors
new_actor = []
for i in range(250):
    if len(actors[i]) > 5:
        new_actor.append(str(actors[i][:5]).strip('[]').strip('\"'))
    else:
        new_actor.append(str(actors[i]).strip('[]').strip('\"'))

# create data file
raw_data = {'encoding':uni_num, 'name':names, 'description':descriptions, 'country':countries, 'director':new_director, 'actor':new_actor, 'vote':new_votes, 'score':scores, 'year':years, 'link':urls }
data = pd.DataFrame(raw_data)
data.to_csv('/home/bio_kang/Learning/Python/film_project/top250_film_info.csv', index=None, encoding='gbk')
```
  
There was a worthy error when I wanted to solve messy code problem. Using `encoding='gbk'` was useless for this problemm and, what was worse, the interapter give me a error `'gbk' codec can't encode character \u2022' in position 32: illegal multibyte sequence`. Through finding reference, I known this problem resulted from there were no some characters for 'gbk' codes relatively. So using `.encode('gbk', 'ignore').decode('gbk')` behind text data. 
