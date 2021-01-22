Sources : https://github.com/NVIDIA/DeepLearningExamples/tree/master/PyTorch/SpeechSynthesis/Tacotron2

## How to Start Tacotron2

1. repository 를 clone 한다.
~~~  
git clone https://github.com/NVIDIA/DeepLearningExamples.git  
cd DeepLearningExamples/PyTorch/SpeechSynthesis/Tacotron2   
~~~  

2. 데이터셋을 다운로드 받고 전처리를 진행한다.  
`./scripts/prepare_dataset.sh` script 를 사용하여 데이터셋 에 대한 학습 , 전처리 , 그리고 검증을 자동적으로 실시한다.  
다음 코드를 이용해 진행한다.
~~~
bash scripts/prepare_dataset.sh
~~~
데이터는 `./LJSpeech-1.1` 폴더에 다운받아져있다.  
`./LJSpeech-1.1` 디렉토리는  NGC container 내에서 `/workspace/tacotron2/LJSpeech-1.1` 에 위치해있다.  
  
3. Tacotron 2 and WaveGlow PyTorch NGC container를 Build 한다.

~~~
bash scripts/docker/build.sh
~~~

4. training/inference 를 작동시키기 위해 NGC container 내에 있는 interactive session을 시작한다.  
container image를 build 한 이후, 다음 명령어를 통해 interactive CLI session 을 실행시킨다.

~~~
bash scripts/docker/interactive.sh
~~~

`interactive.sh` script 는 dataset 의 위치를 요구한다.  
 Tacotron2 를 학습시키기 위해 dataset 를 전처리 해야 한다면,  `./scripts/prepare_mels.sh` script 를 사용하시면 됩니다:

~~~
bash scripts/prepare_mels.sh
~~~

전처리된 멜스펙토그램은 `./LJSpeech-1.1/mels` directory에 저장되어진다.

5. 학습을 시작합니다. 
Tacotron 2 학습을 하기 위해서는, 다음의 코드를 입력하면 됩니다:

~~~
bash scripts/train_tacotron2.sh
~~~

WaveGlow 학습을 하기 위해서는, 다음의 코드를 입력하면 됩니다:

~~~
bash scripts/train_waveglow.sh
~~~

6. validation/evaluation 을 합니다.  
손실 값이 결과 섹션의 표에 나열된 값과 비교 가능한지 확인합니다.
양측의 모델에 대해, 손실 값을 `./output/nvlog.json` log file 에 저장되어집니다.

the Tacotron 2 and WaveGlow models을 학습시킨 이후에, 당신은 샘플과 비슷한 오디오 결과를 in the `./audio` folder 에서 찾을수 있습니다.

7. inference(추론)을 시작합니다.   
the Tacotron 2 and WaveGlow models 을 학습시킨 이후에, `--tacotron2` and `--waveglow` arguments를 통해 통과된 각각의 checkpoint 를 사용해 inference를 실행할 수 있습니다.
Tacotron2 and WaveGlow checkpoints 는 NGC 에서 다운받을 수 있습니다:

https://ngc.nvidia.com/catalog/models/nvidia:tacotron2pyt_fp16/files?version=3

https://ngc.nvidia.com/catalog/models/nvidia:waveglow256pyt_fp16/files?version=2

inference를 시작하기 위해서는 다음과 같이 입력하면 됩니다:

~~~
python inference.py --tacotron2 <Tacotron2_checkpoint> --waveglow <WaveGlow_checkpoint> --wn-channels 256 -o output/ -i phrases/phrase.txt --fp16
~~~

음성은 파일 내에서 `-i` argument 를 통해 통과된 줄마다 생성된다.  line 개수에 의해 inference batch size 가 결정된다.  
mixed precision 에서 inference를 하기 위해서는, '--fp16' flag 를 사용합니다.  
결과 음성파일은 `-o` argument에 의해 적힌 경로를 통해 저장되어진다.

--cpu flag 를 추가함으로써 TorchScript 를 사용하여 CPU를 통한 inference를 실행할 수 있다.:

~~~
export CUDA_VISIBLE_DEVICES=
~~~

~~~
python inference.py --tacotron2 <Tacotron2_checkpoint> --waveglow <WaveGlow_checkpoint> --wn-channels 256 --cpu -o output/ -i phrases/phrase.txt
~~~

