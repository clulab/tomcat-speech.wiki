Wav2Vec tools:

1. Huggingface
>* Advantage: compatible with other huggingface layers
>* Disadvantage: currently not supporting language model for decoding, will be updated someday. 
>* Good resource to take a look at: [Fine-Tune Wav2Vec for English ASR with Huggingface Transformers](https://huggingface.co/blog/fine-tune-wav2vec2-english)
>>* If you want to follow the provided resource with your custom dataset, take a look at [this notebook](https://github.com/clulab/tomcat-speech/blob/sjp/speech_recognition/speech_recognition_wiki/huggingface_example.ipynb).

2. Fairseq
>* Advantage: support language model for decoding. YAML file for all hyperparameters. 
>* Disadvantage: requires large computation power (original study used 24 gpu, and it shows OOM error when running on Google Colab)
>* TODO: Upload custom scripts that wrote to preprocess the data structure.  
>* Install flashlight:
>>* How to fix CANNOT FIND FFTW3LibraryDependency error?: [github issue](https://github.com/FFTW/fftw3/issues/130#issuecomment-774812027)
>>* export MKLROOT path: [github issue](https://github.com/flashlight/flashlight/issues/470)

3. SpeechBrain
>* Advantage: compatible with huggingface. Support language model. Good documentation
>* Disadvantage: requires python >= 3.8. need to understand the structure of yaml files and custom functions. 
>* TODO:
>>* Wav2Vec2.0 with huggingface and fairseq using SpeechBrain [HERE](https://colab.research.google.com/drive/17Hu1pxqhfMisjkSgmM2CnZxfqDyn2hSY?usp=sharing)
>>* Pretrain and finetune the model using huggingface [HERE](https://colab.research.google.com/drive/1LN7R3U3xneDgDRK2gC5MzGkLysCWxuC3?usp=sharing)