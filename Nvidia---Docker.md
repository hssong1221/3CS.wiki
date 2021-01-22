# 도커(docker) 란?
  
리눅스의 응용 프로그램들을 소프트웨어 컨테이너 안에 배치시키는 일을 자동화하는 오픈 소스 프로젝트   
리눅스는 오픈소스이기 때문에 저작권이 없음  
가상머신을 실행하는 호스트 머신에 가상화된 하드웨어와 OS를 구축함으로써, 호스트와는 다른 환경을 구축하고 개발과 테스트를 비롯한 다양한 목적으로 사용할 수 있다   

도커가 왜 필요하나? 
-> 리눅스 os에서 타코트론을 실행시킬수 있기때문에 리눅스 환경을 만들어줘야한다.
  
Nvidia-Docker 설치하는 방법 원본 -> https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/install-guide.html#docker  

본 필자는 우분투 환경 기준으로 작성하였다.  
위 Nvidia 공식 홈페이지에서 Cent os 7/8 또는 RHEL 7 또는 SUSE 15 등 환경에서 설치하는 방법도 있다.  

Nvidia-Docker는 docker container 내에서 NVIDIA GPU를 이용할 수 있도록 해주는 plug-in 또는 Wrapper이다.
Nvidia-Docker를 사용하기위해서는 
1. Nvidia GPU가 있어야한다.
2. Nvidia Graphic Driver를 설치해야한다.
3. GPU가   
   NVIDIA Volta 혹은  
   NVIDIA Turing 혹은  
   NVIDIA Ampere architecture 가 필요하다.  
## Nvidia Driver 설치   
## Docker설치   
`$ curl -fsSL <https://get.docker.com/> | sudo sh`

## Nvidia Docker 설치  

사전설정  
`$ distribution=$(. /etc/os-release;echo $ID$VERSION_ID) \ 
   && curl -s -L https://nvidia.github.io/nvidia-docker/gpgkey | sudo apt-key add - \  
   && curl -s -L https://nvidia.github.io/nvidia-docker/$distribution/nvidia-docker.list | sudo tee /etc/apt/sources.list.d/nvidia-docker.list`  


`$ sudo apt-get update`  
`$ sudo apt-get install -y nvidia-docker2`  

설치를 완료하였으면 다음 명령어로 기본 CUDA 컨테이너를 실행하여 작업 설정을 테스트할 수 있다.  
`$ sudo docker run --rm --gpus all nvidia/cuda:11.0-base nvidia-smi`  



<img src="https://github.com/hssong1221/3CS/blob/main/img/docker_ps.png?raw=true" width="450px" height="300px" title="px(픽셀) 크기 설정" alt="docker ps"></img><br/>  


![](img/docker_ps.png)


