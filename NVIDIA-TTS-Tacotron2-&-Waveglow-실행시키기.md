Sources : https://github.com/NVIDIA/DeepLearningExamples/tree/master/PyTorch/SpeechSynthesis/Tacotron2

※ 본 게시물은 Ubuntu OS 기반에서 nvidia-docker로 tacotron2를 실행시키는 방법이고 nvidia 홈페이지를 번역한 것에 부연설명을 붙임.

<br/>

## Requirement  
1. Ubuntu OS 가 설치 되어있어야 한다. 
2. Docker가 설치되어 있어야 하고 Docker에 [nvidia-docker](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/install-guide.html#docker)를 설치해야한다.
3. [Pytorch](https://docs.nvidia.com/deeplearning/frameworks/pytorch-release-notes/running.html#running)를 설치 해야 한다.  

<br/>

## How to Start Tacotron2  

**1. repository 를 clone 한다.**
~~~  
git clone https://github.com/NVIDIA/DeepLearningExamples.git  
cd DeepLearningExamples/PyTorch/SpeechSynthesis/Tacotron2   
~~~  

**2. 데이터셋을 다운로드 받고 전처리(데이터 파일 압축해제)를 진행한다.**  
`./scripts/prepare_dataset.sh` 파일을 사용하여 데이터셋 에 대한 학습 , 전처리 , 그리고 검증을 자동적으로 실시한다.  
~~~
bash scripts/prepare_dataset.sh
~~~
데이터는 `./LJSpeech-1.1` 폴더에 다운받아져있다.  
`./LJSpeech-1.1` 디렉토리는  NGC container 내에서 `~/Tacotron2/LJSpeech-1.1` 에 위치해있다.  
  
**3. Tacotron 2 and WaveGlow PyTorch NGC container를 Build 한다.**

~~~
bash scripts/docker/build.sh
~~~

**4. training/inference 를 작동시키기 위해 NGC container 내에 있는 interactive session을 시작한다.**  
container image를 build 한 이후, 다음 명령어를 통해 interactive CLI session 을 실행시킨다.

~~~
bash scripts/docker/interactive.sh
~~~  

<br/> 
Tacotron2 를 학습시키기 위해 dataset 를 전처리 해야 한다면 `./scripts/prepare_mels.sh` 를 사용하시면 됩니다:   
 
**데이터 전처리**    
~~~
bash scripts/prepare_mels.sh
~~~

전처리된 mel-Spectrogram 은 `./LJSpeech-1.1/mels` directory에 저장되어진다.

<br />

> ## 부연설명  
> 도커 실행 코드이다.  
> ~~~ 
> sudo docker exec -ti <컨테이너이름> bash 
> ~~~   
> 로 실행해도된다.
> 
> 권한 때문에 안되면 sudo 명령어를 앞에 붙여주면된다.
> `interactive.sh` script 는 dataset 의 위치를 요구한다.

<br /> 

**5. 학습을 시작합니다.**  
Tacotron 2 학습을 하기 위해서는, 다음의 코드를 입력하면 됩니다:

~~~
bash scripts/train_tacotron2.sh
~~~  

> ## 부연설명  
> train_tacotron2.sh 파일을 보면은 다음과 같이 작성되어있을것이다.  
>   
> ~~~ python
> mkdir -p output
> python -m multiproc train.py -m Tacotron2 -o ./output/ -lr 1e-3 --epochs 1501 -bs 48 --weight-decay 1e-6 --grad-clip-thresh 1.0 --cudnn-enabled --log-file nvlog.json --anneal-steps 500 1000 1500 --anneal-factor 0.1
> ~~~   
> 그렇지만 엔비디아에서 사용한 A100그래픽 카드는 2억원짜리고 우리는 60만원짜리 2070이다. 따라서 저 옵션을 그냥 쓸 수가 없다.
>   
> ~~~ python
> mkdir -p output
>python train.py -m Tacotron2 -o ./output/ -lr 1e-3 --epochs <학습횟수> -bs 16 --weight-decay 1e-6 --grad-clip-thresh 1.0 --cudnn-enabled --log-file nvlog.json --load-mel-from-disk --training-files=filelists/ljs_mel_text_train_subset_2500_filelist.txt --validation-files=filelists/ljs_mel_text_val_filelist.txt --dataset-path <데이터셋의 경로>
>~~~
>
> 우선 multiproc 은 gpu개수에 따라서 사용하면 된다.  
> gpu가 한개면 -m multiproc를 삭제하고 gpu가 두개 이상이면 놔두면된다.  
> 2070은 VRAM이 8GB이라 배치 사이즈가 16이 가장 적당하고 구글링하다가 발견함
>
> ### dataset-path는 dataset이 있는 경로  ( ./ : 현재디렉토리 )  
> ### /filelists 폴더에는  ljs_mel_text_train_subset_[625,1250,2500]_filelist.txt 또는 ljs_mel_text_train_filelist.txt 전체(13100)가 있는데 데이터셋 개수이다.   
> 
> ### epochs - 는 전체 데이터 셋에 대해 forward pass/backward pass 과정을 거친 것을 말함. 즉, 전체 데이터 셋에 대해 한 번 학습을 완료한 상태
> epochs가 1501이면 전체데이터를 1501번 사용해서 학습을 거치는것이기때문에 gpu가 DGX A100가 아닌이상 많이 낮춰주자 
> 2070으로 데이터셋 2500개를 250번 돌리는데 15시간 정도 걸림   
>
> ### batch size - (bs)는 한 번의 batch마다 주는 데이터 샘플의 size.
> 메모리의 한계와 속도 저하 때문에 대부분의 경우에는 한 번의 epoch에서 모든 데이터를 한꺼번에 집어넣을 수는 없다.  
> 그래서 데이터를 나누어서 주게 되는데 이때 몇 번 나누어서 주는가를 iteration, 각 iteration마다 주는 데이터 사이즈를 batch size라고 한다.  
> 가끔 CUDA out of memory 오류가 생길때도 있는데 이럴때는 batch size를 줄여본다음에 다시 돌려보자  
> <img src="https://github.com/hssong1221/3CS/blob/main/img/batch.png" width="800px" height="400px" title="px(픽셀) 크기 설정" alt="batch"></img><br/>   
>
> 출처: https://www.slideshare.net/w0ong/ss-82372826  
>  
> 
> 따라서 ljs_mel_text_train_subset_2500_filelist.txt 파일을 사용하고 batch_size는 16을 사용하고 epochs를 10 를 사용했다면   
> 2500개의 데이터셋을 한번에 학습할수가없으므로 16으로 나누어 한 epoch마다 약 156 회(iteration)를 학습하고 이것을 10번 돌린다.  
> RTX 2070기준으로 이 명령어가 약 1시간정도 걸렸다.  
>  
> (실제로 이렇게 돌리면 잡음만 나오니 값을 높게잡아서 몇일 돌려야한다)  
>  
<br/>
<br/> 

WaveGlow 학습을 하기 위해서는, 다음의 코드를 입력하면 됩니다:

~~~
bash scripts/train_waveglow.sh
~~~

**6. validation/evaluation 을 합니다.**  
손실 값이 결과 섹션의 표에 나열된 값과 비교 가능한지 확인합니다.
양측의 모델에 대해, 손실 값을 `./output/nvlog.json` log file 에 저장되어집니다.  

> ## 6. 부연설명  
> train_waveglow.sh 파일을 보면은 다음과 같이 작성되어있을것이다.  
>
> ~~~ python
> mkdir -p output  
> python -m multiproc train.py -m WaveGlow -o ./output/ -lr 1e-4 --epochs 1501 -bs 4 --segment-length  8000 --weight-decay 0 --grad-clip-  thresh 3.4028234663852886e+38 --cudnn-enabled --cudnn-benchmark --log-file nvlog.json
> ~~~  
> 마찬가지로 옵션이 더 추가된 명령어를 사용할것이다. 
> ~~~ python
> mkdir -p output  
>python train.py -m WaveGlow -o ./output/ -lr 1e-4 --epochs 250 -bs 4 --segment-length  8000 --weight-decay 0 --grad-clip-thresh 3.4028234663852886e+38 --cudnn-enabled --cudnn-benchmark --log-file nvlog.json --wn-channels 256 --training-files filelists/ljs_audio_text_train_subset_2500_filelist.txt --dataset-path ./
> ~~~   
>  
>  이 명령어 또한 CUDA out of memory error가 발생할수있다.  
>  batch_size를 수정해도 오류가 생길수있으니, 채널값을 바꿔주려한다.
>  ### wn-channels은 기울기 소실(vanishing gradients) 이나 차원의 저주 (cures of dimensionality) 같은 문제때문에 미분을 많이해서 정확도가 떨어진대나뭐래나 여튼 정확성을 위해 사용하는것이 채널개수이다.  
> (https://ganghee-lee.tistory.com/41)  
> (https://a292run.tistory.com/entry/Residual-blocks-Building-blocks-of-ResNet-1)  
> (채널 이해하다가 들른 사이트)   
>       
>     
>  우리는 채널수 512에서 256으로 낮춰줬더니 돌아갔다.

<br/>


the Tacotron 2 and WaveGlow models을 학습시킨 이후에, 당신은 샘플과 비슷한 오디오 결과를 in the `./audio` folder 에서 찾을수 있습니다.

**7. inference(추론)을 시작합니다.**   
the Tacotron 2 and WaveGlow models 을 학습시킨 이후에, `--tacotron2` and `--waveglow` arguments를 통해 통과된 각각의 checkpoint 를 사용해 inference를 실행할 수 있습니다.
Tacotron2 and WaveGlow checkpoints 는 NGC 에서 다운받을 수 있습니다:

https://ngc.nvidia.com/catalog/models/nvidia:tacotron2pyt_fp16/files?version=3

https://ngc.nvidia.com/catalog/models/nvidia:waveglow256pyt_fp16/files?version=2

inference를 시작하기 위해서는 다음과 같이 입력하면 됩니다:

~~~ python
python inference.py --tacotron2 <Tacotron2_checkpoint> --waveglow <WaveGlow_checkpoint> --wn-channels 256 -o output/ -i phrases/phrase.txt --fp16
~~~

음성은 파일 내에서 `-i` argument 를 통해 통과된 줄마다 생성된다.  line 개수에 의해 inference batch size 가 결정된다.  
mixed precision 에서 inference를 하기 위해서는, '--fp16' flag 를 사용합니다.  
결과 음성파일은 `-o` argument에 의해 적힌 경로를 통해 저장되어진다.

--cpu flag 를 추가함으로써 TorchScript 를 사용하여 CPU를 통한 inference를 실행할 수 있다.:

~~~ python
export CUDA_VISIBLE_DEVICES=
~~~

~~~ python
python inference.py --tacotron2 <Tacotron2_checkpoint> --waveglow <WaveGlow_checkpoint> --wn-channels 256 --cpu -o output/ -i phrases/phrase.txt
~~~  
> ## 7. 부연설명  
>
> tacotron2와 waveglow가 학습이 완료되었다면 다음 명령어를 통해서 TTS를 실행할수있다.
> 
> ~~~ python
> python inference.py —tacotron2 ./output/checkpoint_Tacotron2_last.pt —waveglow ./output/checkpoint_WaveGlow_last.pt —wn-channels 256 -o output/ —include-warmup -i phrases/phrase.txt
> ~~~  
> 두개의 모델을 학습하였을때 결과를 output폴더를 만들어서 저장했으므로 output폴더에는 pt 파일들이 들어가있을것이다.  
> 이 pt파일들을 이용해 inference.py를 실행시키면 png파일의 그래프와 phrase.txt 파일안의 내용이 TTS로 변환되어서 wav파일로 나올것이다.  
> 서버에서 직접 겨로가를 열어보거나 wav파일을 들을 수 없는 환경이라면 scp 명령어를 써서 로컬로 가져오자.

<br/>
<br/> 

> ## 8. 부연설명  
>
> FP16 option 과 FP32 option 의 장단점.
> |종류|FP16|FP32|
> |:---|:---:|:---:|
> |장점|자원사용이 적다|정밀도가 높다|
> |단점|정밀도가 낮다|자원사용이 높다|

<br/>
<br/> 


## 총 정리 우리가 Tacotron2를 학습한 결과  
~~~
train_tacotron 데이터셋 2500개, batch_size 16 epochs 250              을 실행하는데 약 15시간 정도가 소요되었고  
train_waveglow 데이터셋 2500개, batch_size 4  epochs 250 channels 256 을 실행하는데 약 30시간 정도가 소요되었다. 
~~~   
> 왼쪽 그래프가 우리가 45시간동안 학습한 그래프 모양이고 오른쪽그래프가 완전히 학습했을때(데이터셋 13100개 tacotron2 1501번, waveglow 1001번 돌린 그래프) 
>
> <img src="https://github.com/hssong1221/3CS/blob/main/img/result.png" width="400px" height="300px" title="결과" alt="batch"></img><img src="https://github.com/hssong1221/3CS/blob/main/img/well.png" width="400px" height="300px" title="결과" alt="batch"></img>
>