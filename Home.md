***
                JSP Servlet 을 이용한 홈페이지 사용자등록 및 로그인기능 구현

***
# 개요
1. 프로그램 구현
2. 동작 순서에 따라서 실행되는 코드설명
3. MVC 모델 설명 

***

## 1. 프로그램 구현  
1.1 홈페이지에 접속한다.  

![](https://github.com/wlstn900/homework1/blob/master/image/index.PNG)
---
1.2 사용자 등록을 누르면 회원가입 페이지가 나오게된다 입력양식 기입후 register버튼을 누른다.  

![](https://github.com/wlstn900/homework1/blob/master/image/registerForm.PNG)  
---
1.3 회원가입이 완료되고 기입한 정보가 보여진다.  

![](https://github.com/wlstn900/homework1/blob/master/image/registerSuccess.PNG)  
---
1.4 다시 첫 페이지 화면으로 돌아가서 go to login page를 누른다.  

![](https://github.com/wlstn900/homework1/blob/master/image/index.PNG)  
---
1.5 로그인 화면이 나타나게되고 아이디와 비밀번호를 입력한다. 

![](https://github.com/wlstn900/homework1/blob/master/image/loginForm.PNG)  
---
1.6 등록된 사용자이고 비밀번호가 일치할경우 로그인에 성공하게된다.

![](https://github.com/wlstn900/homework1/blob/master/image/loginSuccess.PNG)  
---
1.7 만일 비밀번호를 틀리게 입력하였거나 등록된 사용자가 아닐경우 로그인에 실패하게된다.  

![](https://github.com/wlstn900/homework1/blob/master/image/loginFail_unregisterID.PNG)
---
##2. 동작 순서에 따라서 실행되는 코드설명

2.1 홈페이지에 접속한다 => 맨처음 index.jsp파일이 실행되어 로그인화면