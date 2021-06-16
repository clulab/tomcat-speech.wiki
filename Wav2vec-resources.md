Wav2Vec tools:

1. Huggingface
>* Advantage: compatible with other huggingface layers
>* Disadvantage: currently not supporting language model for decoding, will be updated someday. 
>* Good resource to take a look at: [Fine-Tune Wav2Vec for English ASR with Huggingface Transformers](https://huggingface.co/blog/fine-tune-wav2vec2-english)

2. Fairseq
>* Advantage: support language model for decoding. YAML file for all hyperparameters. 
>* Disadvantage: requires large computation power (original study used 24 gpu, and it shows OOM error when running on Google Colab)
>* TODO: Upload custom scripts that wrote to preprocess the data structure.  

3. SpeechBrain
  * 