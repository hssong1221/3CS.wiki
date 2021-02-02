
`docker run <옵션> <이미지이름> <컨테이너 시작시 실행할 명령어>`&nbsp;&nbsp;&nbsp;-&nbsp;&nbsp;&nbsp;이미지를 이용해 새로 컨테이너 생성하고 시작 (이름은 랜덤) 

> ### 옵션  
> --name <컨테이너 이름> : 컨테이너 이름 지정  
> 
> -i : interactive 옵션을 주지않으면 명령어를 치면 실행은되지만 사용자에겐 보여지진않음  
> -t : tty (터미널 환경) 처럼 사용하겠다  
> --rm : 컨테이너가 종료되면 삭제됨 
>
> -v /ObjectFile:/HostFile  
> ObjectFile :  호스트의 공유 디렉터리  
> HostFile : 컨테이너의 공유 디렉터리   
>> #### v옵션 
>> `docker run -it --rm --name 3cs -v /Users/bagjun-yeong:/workspace/aaa/bbb nginx /bin/bash`  
>>  
>> 호스트의 특정 디렉토리(/Users/bagjun-yeong)를 컨테이너(/workspace/aaa/bbb)에 마운트 하는것  
>> 3cs란 컨테이너 내부에 workspace/aaa/bbb 디렉토리에는 /Users/bagjun-yeong가 있다는것이다.  
>>  
>> 호스트의 Users/bagjun-yeong 안에는 이렇다  
>> <img src="https://github.com/hssong1221/3CS/blob/main/img/%E1%84%89%E1%85%B0%E1%86%AF.png" width="900px" height="120px" title="px(픽셀) 크기 설정" alt="쉘"></img><br/>  
>> 컨테이너 내부의 workspace/aaa/bbb 안에는 이렇다
>> <img src="https://github.com/hssong1221/3CS/blob/main/img/%E1%84%8F%E1%85%A5%E1%86%AB%E1%84%90%E1%85%A6%E1%84%8B%E1%85%B5%E1%84%82%E1%85%A5.png" width="900px" height="120px" title="px(픽셀) 크기 설정" alt="쉘"></img><br/> 
>>  
>> 컨테이너내의 /workspace/aaa/bbb 디렉토리는 호스트의 /Users/bagjun-yeong 디렉토리와 완전히 같은 디렉토리가 되는것
>>  
>> #### w옵션  
>> -w=""    
>> 혹은  
>> --workdir=””  
>> 컨테이너 안의 프로세스가 실행될 디렉터리를 설정한다.    
>>   
>> `docker run -it --rm --name 3cs -v /Users/bagjun-yeong:/workspace/aaa/bbb -w="/workspace/aaa/bbb" nginx /bin/bash`   
>> 컨테이너내의 /workspace/aaa/bbb 디렉토리는 호스트의 /Users/bagjun-yeong 디렉토리인데 컨테이너를 실행하면 거기서 부터 시작한다.
>>
>> v옵션이나 w옵션은 직접 해봐야 이해가 갈듯 
> 
> bin/bash : 컨테이너가 시작할 때 bash 쉘을 사용하겠다는 뜻  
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
> exec는 별도의 프로세스 생성 (exit해도 컨테이너가 유지된다) (혹은 컨테이너 내부에 명령어 실행한뒤 그 결과값 반환)  

`docker ps`&nbsp;&nbsp;&nbsp;-&nbsp;&nbsp;&nbsp;실행중인 컨테이너 목록   
`docker ps -a`&nbsp;&nbsp;&nbsp;-&nbsp;&nbsp;&nbsp;전체 컨테이너 목록  

`docker images`&nbsp;&nbsp;&nbsp;-&nbsp;&nbsp;&nbsp;도커 이미지 목록   
`docker rmi <이미지이름 혹은 아이디>`&nbsp;&nbsp;&nbsp;-&nbsp;&nbsp;&nbsp;도커 이미지 삭제  



`ctrl + p + q`&nbsp;&nbsp;&nbsp;-&nbsp;&nbsp;&nbsp;도커를 종료하지않고 컨테이너 나갈떄  
`exit`&nbsp;&nbsp;&nbsp;-&nbsp;&nbsp;&nbsp;도커까지종료하고 나갈때
