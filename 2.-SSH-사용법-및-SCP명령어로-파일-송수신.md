## SSH(Secure Shell Protocol)  
_Requirment_  
서버에는 SSH서버 프로그램이 미리 깔려있어야 한다. 22번 포트도 열려있어야 한다.  
그래야 클라이언트로 접속이 가능하다.  

SSH를 사용하면 원격으로 서버컴퓨터에 명령을 내릴 수 있다.    
ssh <서버id>@<서버IP 주소>  

윈도우 cmd창에서도 할 수 있지만 **PuTTY**를 깔아서 했다.  
**PuTTY**는 SSH를 위한 클라이언트로 동작하는 자유 및 오픈 소스 단말 에뮬레이터 응용 프로그램이다.  
https://www.putty.org/  
  
## 파일 송수신 하기 (Secure Copy)
만약에 ssh를 통해 서버와 통신한다면 터미널로만 서버컴퓨터를 제어 할수 있다.  
서버에서 직접 파일을 열어보고 수정하기 힘들수도 있다.  
이럴 때 scp 명령어를 통해 파일을 로컬과 서버랑 와리가리할 수 있다.  
 
**파일 서버에서 로컬로 가져오기**  
scp <서버id>@<서버IP 주소>:<가져오는 파일 경로> <로컬에 저장할 장소의 경로>  
ex) scp lgm@192.168.0.0:/home/lgm/Desktop:regix.txt ./Desktop/math

**파일 로컬에서 서버로 보내기**  
scp <파일명> <서버id>@<서버ip>:<보낼 위치>  
ex) scp regix.txt lgm@192.168.0.0:/home/lgm/Desktop

**파일말고 디렉토리 자체를 옮기고 싶을 때**  
scp에 -r 옵션을 주면 된다.  
ex) scp -r regix lgm@192.168.0.0:/home/lgm/Desktop
***


