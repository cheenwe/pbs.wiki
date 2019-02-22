 
1.下载python并安装 => https://www.python.org/downloads/

2.下载谷歌浏览器并安装 => http://www.ubuntuchrome.com/

3.下载谷歌驱chromedriever => https://chromedriver.storage.googleapis.com/index.html

4.配置chromedriever

    4.1 ububtu 把下载的chromedriver放到/usr/local/bin/ => sudo mv chromedriver /usr/local/bin/  

    4.2 windows下放入谷歌浏览器的Application目录下，并把此目录添加到环境变量path中

5.安装selenium => pip install selenium

6.打开pythonIDLE测试环境是否配置成功 =>
```
from selenium import webdriver;
browser = webdriver.Chrome();
browser.get("http://www.baidu.com")
```

7.其他：

pip install bs4 pyquery selenium -i http://pypi.douban.com/simple  --trusted-host pypi.douban.com

注意可能会有pip与pip3区别
