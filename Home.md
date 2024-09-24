Welcome to the 24_HRD_Python wiki!
임기태
010-8705-4163

인터프리터 언어 python

oop
object oriented programming

파이썬은 함수가 첫번째 
함수지향적 언어 Python
kotlin도 함수지향
아규먼트 argument
print("wrqr")  <- ""포함 안에있는걸 아규먼트 -전달인자
a=1 a는 포인터  왼쪽부터 오른쪽으로 실행
1 은 int 타입인걸 알고있어서 타입선언 안해도 실행가능

중괄호가 없어서 줄을 잘맞춰야됨

"" <-주소 던져주는 연산자

print(f"ㅇㅇ ㅇㅇ ㅇㅇ {age}")  <-f는 스트링 폼

elvis연선자
walrus 연산자

LinkedList

모던랭기지
다이나믹,펑션,오오피 

리스트: 여러 개의 데이터 값을 하나의 변수에 담을 수 있는 데이터 구조
리스트명=[데이터,데이터,.....]

print(colors[0]) #get - =연산 가져오세요  (read)
colors[0] = 'yellow' #set -연산자를 통해 대입해라 (write)

2차원리스트와 이중 for 문 <=중요

numbers =[[10,20,30],[40,50,60,70,80]]

for i in range(len(numbers)):

튜플:리스트의 형태와 사용법이 거의 유사
튜플은 [] 대신 () 사용
리스트와 달리 요소 추가 수정 불가

딕셔너리: 인덱스를 의미하는 키와 자료 내용인 값을 이용하여 자료를 관리 <=서칭이 빠름



함수 -def 파이썬에서
순수함수-pure function
lambda함수

소비형 함수 consumer
return type void -> none
def function(param_name: int) -> None:


생산형 함수 supplier
def function(None)

함수형 함수 funtional
def functional_function(param: int) -> int:

# Show, display function

def show_function()

스와핑
def swapping_values(value1: int, value2:int) -> tuple:
    return (value2,value1)
result = swapping_values(1_234,4_321)
print(result)

caching 은닉화

/////////크롤 1
from urllib.request import Request, urlopen
from bs4 import BeautifulSoup
import urllib.request

dong_stores = list()

# User-Agent 헤더 추가
headers = {'User-Agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/85.0.4183.121 Safari/537.36'}

# 요청 시 헤더를 추가하여 브라우저에서 온 것처럼 설정
req = Request("https://www.melon.com/new/index.htm", headers=headers)
html = urlopen(req)

# 응답 확인
print(html)

# BeautifulSoup을 이용한 HTML 파싱
soup_dong = BeautifulSoup(html, 'html.parser')
tag_t_body = soup_dong.find('body')

for store in tag_t_body.find_all('div'):
    if len(store) <= 0:
        break
    store_td = store.find_all('ul')
    dong_stores.append([store_td])

print(f'RESULT of Crawling : \r\n{dong_stores}')
//////////////크롤2
from bs4 import BeautifulSoup
import urllib.request
Hollys_stores = list()
# for page in range(1,51):
#    Hollys_url=f"https://www.hollys.co.kr/store/korea/korStore2.do?pageNo={page}&sido=&gugun=&store="
#    print(Hollys_url)
#
# html = urllib.request.urlopen("https://www.hollys.co.kr/store/korea/korStore2.do?pageNo=7&sido=&gugun=&store=")
# print(html)
# soup_hollys = BeautifulSoup(html,'html.parser')
# print(soup_hollys)

for page in range(1,51):
    Hollys_url=f"https://www.hollys.co.kr/store/korea/korStore2.do?pageNo={page}&sido=&gugun=&store="
    html = urllib.request.urlopen(Hollys_url)
    soup_hollys = BeautifulSoup(html,"html.parser")
    tag_t_body = soup_hollys.find('tbody')
    for store in tag_t_body.find_all('tr'):
        if len(store) <= 3:
            break
        store_td = store.find_all('td')
        store_name = store_td[1].string
        store_sido = store_td[0].string
        store_address = store_td[3].string
        store_phone = store_td[4].string

        Hollys_stores.append([store_name] + [store_sido] + [store_address] + [store_phone])

print(f'RESULT of Crawling : \r\n{Hollys_stores}')

#print(Hollys_stores[0])
import pandas as pd

Hollys_tbl = pd.DataFrame(data=Hollys_stores, columns=('매장','도시','주소','전화번호'))

Hollys_tbl.to_csv("./Hollys_table_EXCEL.csv",encoding='cp949',mode ='w',index=True)
Hollys_tbl.to_csv("./Hollys_table.csv",encoding='utf-8',mode ='w',index=True)

iterator - 연속적(x)

def

