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


