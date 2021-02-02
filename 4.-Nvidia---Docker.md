# 도커(docker) 란?

<img src="https://github.com/hssong1221/3CS/blob/main/img/docker_logo.png" width="150px" height="120px" title="px(픽셀) 크기 설정" alt="docker ps"></img><br/>    
  
리눅스의 응용 프로그램들을 소프트웨어 컨테이너 안에 배치시키는 일을 자동화하는 오픈 소스 프로젝트   
리눅스는 오픈소스이기 때문에 저작권이 없음  
가상머신을 실행하는 호스트 머신에 가상화된 하드웨어와 OS를 구축함으로써, 호스트와는 다른 환경을 구축하고 개발과 테스트를 비롯한 다양한 목적으로 사용할 수 있다   

**Nvidia-Docker 설치하는 방법** → [여기](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/install-guide.html#docker)를 들어가면 된다. 
  
Nvidia-Docker2 를 사용했다.  
본 필자는 Ubuntu OS 기준에서 작성하였다.   
그리고 그래픽카드는 RTX 2070를 사용하고 있다.
위 [Nvidia 공식 홈페이지](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/install-guide.html#docker)에서 Cent os 7/8 또는 RHEL 7 또는 SUSE 15 등 환경에서 설치하는 방법도 있다.  

Nvidia-Docker는 docker container 내에서 NVIDIA GPU를 이용할 수 있도록 해주는 plug-in 또는 Wrapper이다.  

**Nvidia-Docker를 사용하기 위해서는**
1. Docker가 미리 설치되있어야한다.
2. 자신의 그래픽카드에 맞는 [Nvidia Graphic Driver](https://www.nvidia.co.kr/Download/index.aspx?lang=kr)를 설치해야한다.
3. GPU가   
   [NVIDIA Volta](https://www.nvidia.com/en-us/data-center/volta-gpu-architecture/) 혹은  
   [NVIDIA Turing](https://www.nvidia.com/en-us/geforce/turing/) 혹은  
   [NVIDIA Ampere architecture](https://www.nvidia.com/en-us/data-center/nvidia-ampere-gpu-architecture/) 가 필요하다.  
## Nvidia Driver 설치  

`sudo lshw -C display`  
코드를 입력하면 설치된 그래픽카드가 뜬다.  
`ubuntu-drivers devices`  
추천드라이버 종류가 뜬다.  
`ubuntu-drivers autoinstall`  
자동설치로 최신버전을 설치해도 되고 특정 버전을 원한다면  
`sudo apt-get install nvidia-driver-430`  
이런식으로 버전이름을 찾아서 설치할수도 있다.
## Docker설치  
  
## Nvidia Docker 설치  


**사전설정**    
Nvidia-container-runtime 이라는 패키지를 설치하는 것으로 도커 컨테이너에서 nvidia-gpu 자원을 사용할 수있다.  

+ 자동 설치 스크립트 & 실행 (도커 설정)  

~~~
curl https://get.docker.com | sh \
  && sudo systemctl start docker \
  && sudo systemctl enable docker
~~~  
+ stable 저장소 및 GPG 키를 설정  (NVIDIA Container Toolkit 설정)  
~~~
distribution=$(. /etc/os-release;echo $ID$VERSION_ID) \
   && curl -s -L https://nvidia.github.io/nvidia-docker/gpgkey | sudo apt-key add - \
   && curl -s -L https://nvidia.github.io/nvidia-docker/$distribution/nvidia-docker.list | sudo tee /etc/apt/sources.list.d/nvidia-docker.list
~~~
+ nvidia-docker2패키지 목록을 업데이트 한 후 패키지 (및 종속성)를 설치  
~~~
sudo apt-get update 
sudo apt-get install -y nvidia-docker2
~~~

설치를 완료하였으면 재시작한 후 다음 명령어로 설치가 잘 된것인지 확인할수있다. 
 
`nvidia-smi`


<img src="https://github.com/hssong1221/3CS/blob/main/img/docker_ps.png" width="800px" height="400px" title="px(픽셀) 크기 설정" alt="docker ps"></img><br/>   

 



