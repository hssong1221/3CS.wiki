
`docker run <옵션> <이미지이름> <컨테이너 시작시 실행할 명령어>`&nbsp;&nbsp;&nbsp;-&nbsp;&nbsp;&nbsp;이미지를 이용해 새로 컨테이너 생성하고 시작 (이름은 랜덤) 

> ### 옵션  
> --name <컨테이너 이름> : 컨테이너 이름 지정  
> 
> -i : interactive 옵션을 주지않으면 명령어를 치면 실행은되지만 사용자에겐 보여지진않음  
> -t : tty (터미널 환경) 처럼 사용하겠다  
> 
> -v /objectFile:/HostFile 
>
> bin/bash : 컨테이너가 시작할 때 마다 bash 쉘을 사용하겠다는 뜻  
> 
> 터미널 처럼 사용하려면 적어도 옵션을 이렇게 줘야한다  
> `docker run -it <이미지이름> bin/bash`  
>
`docker start <컨테이너 이름>`&nbsp;&nbsp;&nbsp;-&nbsp;&nbsp;&nbsp;컨테이너 시작  
`docker restart <컨테이너 이름>`&nbsp;&nbsp;&nbsp;-&nbsp;&nbsp;&nbsp;컨테이너 재시작  
`docker stop <컨테이너 이름>`&nbsp;&nbsp;&nbsp;-&nbsp;&nbsp;&nbsp;컨테이저 정지  
`docker rm <컨테이너 이름>`&nbsp;&nbsp;&nbsp;-&nbsp;&nbsp;&nbsp;컨테이너 삭제  
  
`docker exec <컨테이너 이름>`&nbsp;&nbsp;&nbsp;-&nbsp;&nbsp;&nbsp;컨테이너 접속   
`docker attach <컨테이너 이름>`&nbsp;&nbsp;&nbsp;-&nbsp;&nbsp;&nbsp;컨테이너 접속  
> ### exec attach 차이점  
> attach는 현재 실행중인 컨테이너에 접속 (exit하면 컨테이너가 stop된다)
> exec는 별도의 프로세스 생성 (exit해도 컨테이너가 유지된다)

`docker ps`&nbsp;&nbsp;&nbsp;-&nbsp;&nbsp;&nbsp;실행중인 컨테이너 목록   
`docker ps -a`&nbsp;&nbsp;&nbsp;-&nbsp;&nbsp;&nbsp;전체 컨테이너 목록  

`docker images`&nbsp;&nbsp;&nbsp;-&nbsp;&nbsp;&nbsp;도커 이미지 목록   
`docker rmi <이미지이름 혹은 아이디>`&nbsp;&nbsp;&nbsp;-&nbsp;&nbsp;&nbsp;도커 이미지 삭제  



`ctrl + p + q`&nbsp;&nbsp;&nbsp;-&nbsp;&nbsp;&nbsp;도커를 종료하지않고 컨테이너 나갈떄  
`exit`&nbsp;&nbsp;&nbsp;-&nbsp;&nbsp;&nbsp;도커까지종료하고 나갈때
