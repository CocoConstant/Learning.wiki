There are some records about infrustration when I want to get information of top 250 films in order to construct graph database.
  
The first challenge is how to obtain these information I wanted using improvable tools to accomplish this task. I intent to use `requests` library and `re` library to do this. Here I defined a function to get the page information to reduce the times of repeatedly using. But, when I first used it to get information not setting the rest time, which resulted in that my IP was prohibited by DouBan website because of fast visit times being seen as a robot. I next time use url to get information will remember that.
  
```python
import requests
from bs4 import BeautifulSoup
import pandas as pd
import random
import time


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

# get useful information from 10 pages
urls = []
votes = []
scores = []
names = []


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

And Dr.Huang suggested that make two function, one of which specially download the page information or other information and another is special to check the information whether completely download. Consequently, though I not generated a smart idea, I planed on setting a file including the url information. If current url in the file, the function will not use the url to obtain information. If not, the function will add the url to the file and use it to get information. Here is the checking function codes.
```python
def check(url):
    with open('/home/bio_kang/Learning/Python/film_project/download.csv','r') as f: # overlop write
        downloads = f.read().strip('\n').split('\n')
    if set(downloads) > set(url):
        return "False"
    else:
        downloads = list(set(downloads))
        downloads.append(url)
        with open('/home/bio_kang/Learning/Python/film_project/download.csv', 'w') as f:
            f.write("\n".join(downloads))
        return "True" 

```

The second challenge is getting information from complex html page, which include many blank and useless information. In this step, the practice enhanced my capacity of using regular expression. 