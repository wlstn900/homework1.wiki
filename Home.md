***
                JSP Servlet 을 이용한 홈페이지 사용자 등록 및 로그인 기능 구현

***
# 개요
1. 프로그램 설명
2. 프로그램 구현 및 동작 순서에 따라서 실행되는 코드설명


***
## 1. 프로그램 설명
이 프로그램은 홈페이지를 구축하여 로그인을 할 수 있게끔 만들었다. 
또한 사용자가 등록이 안되있다면 사용자 등록을 통해서 등록된 사용자의 관리가 가능하도록 구현하였다. 

## 2. 프로그램 구현 및 동작 순서에 따라서 실행되는 코드설명  
**2.1 홈페이지에 접속한다 :**  
Tomcat에 의해 맨처음 index.jsp파일이 실행되어 로그인화면이 나타나게 된다.  
index 페이지에는 로그인을 할 수 있는 go to login page 와 사용자 등록을 할 수 있는 go to register page 태그를 통해
각각 loginForm.jsp 와  registerForm.jsp로 갈 수 있게 만들었다.

![](https://github.com/wlstn900/homework1/blob/master/image/index.PNG)
---
**2.2 사용자 등록을 누르면 회원가입 페이지가 나오게된다 입력양식 기입후 register버튼을 누른다 :**  
go to register page를 누르게되면 registerForm.jsp로 가게되고 html 로 작성된 페이지를 통해 각각의 입력양식을받게된다.

![](https://github.com/wlstn900/homework1/blob/master/image/registerForm.PNG)
---
**2.3 회원가입이 완료되고 기입한 정보가 보여진다. :**   
입력양식 값들은(id,password,name,gender,Email) post방식으로 DoRegister.java 로 보내진 후  
Customer객체 형태로 저장이 되도록 하는데 이 기능은 Customer객체에 대해서 싱글톤으로 작성된  
CustomerService.java 의 addCustomer(Customer customer) 메소드를 통해 저장처리를 하게한다.  
  
이 과정이 끝나면 DoRegister.java에서 다시 registerSuccess.jsp로 입력양식 값들(id,password,name,gender,Email)을  
RequestDispatcher 객체를 통해 보내주게 된다. 

![](https://github.com/wlstn900/homework1/blob/master/image/registerSuccess.PNG)  
---
**2.4 다시 첫 페이지 화면으로 돌아가서 go to login page를 누른다. :**  
index.jsp 에 돌아가게되어 go to login page 를 누르게 되면 loginForm.jsp으로 가게된다.  

![](https://github.com/wlstn900/homework1/blob/master/image/index.PNG)  
---
**2.5 로그인 화면이 나타나게되고 아이디와 비밀번호를 입력한다. :**    
loginForm.jsp에서 입력양식에 따라 아이디와 비밀번호를 입력하면 이 값들을 DoLogin.java 파일로 보내준다.  
![](https://github.com/wlstn900/homework1/blob/master/image/loginForm.PNG)  
---
**2.6 등록된 사용자이고 비밀번호가 일치할경우 로그인에 성공하게된다. :**  
DoLogin.java 에서 이 아이디와 비밀번호를 받아서 이 아이디가 해시맵에 저장되어있던  
Customer객체들 중 일치하는 객체의 ID가 있는지 또한 비밀번호는 맞는지 확인 할 수 있도록  
CustomerService객체의 login(String id,String password) 메소드를 통해 검사하고  
그러한 Customer 객체가 있다면 Customer 객체를 DoLogin.java로 리턴해서 보내주고 없다면  
null 값을 리턴해 보내준다.  

DoLogin.java에서는 이 결과값에 따라서  loginSuccess.jsp 또는 loginFail.jsp로 이동 할 수 있게 한다.    
![](https://github.com/wlstn900/homework1/blob/master/image/loginSuccess.PNG)  
---
**2.7 만일 비밀번호를 틀리게 입력하였거나 등록된 사용자가 아닐경우 로그인에 실패하게된다.**   

![](https://github.com/wlstn900/homework1/blob/master/image/loginFail_unregisterID.PNG)
---
