# Install Libraries
```
!pip install selenium --trusted-host pypi.python.org --trusted-host files.pythonhosted.org --trusted-host pypi.org
```

#  주유쇼 관련 정보 가져오기 
> * opinet - 유가정보 제공 | 한국석유공사 
> * https://www.opinet.co.kr/

# 오피넷 접속 
```
from selenium import webdriver
driver = webdriver.Chrome("C:/Users/Sung/Downloads/chromedriver.exe")
driver.get("http://www.opinet.co.kr")
```

***
# HEADLESS OPTION
IF BACKGROUND 에서 진행하고 싶다면 -- HEADLESS OPTION 이 필요 