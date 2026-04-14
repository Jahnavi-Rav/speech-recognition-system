# 🎤 Speech Recognition System

End-to-end speech recognition with Wav2Vec2, Whisper, and DeepSpeech. Includes acoustic modeling, language models, and real-time transcription.

## Features
- **Wav2Vec2 Integration**: Facebook's self-supervised speech model
- **Whisper Support**: OpenAI's multilingual speech recognition
- **DeepSpeech**: Mozilla's open-source STT engine
- **Real-time Transcription**: Live audio streaming and transcription
- **Language Models**: N-gram and neural LM integration
- **Audio Processing**: Noise reduction and enhancement

## Quick Start

```python
from speech_recognizer import SpeechRecognizer

# Initialize recognizer
recognizer = SpeechRecognizer(model='whisper-base')

# Transcribe audio file
text = recognizer.transcribe('audio.wav')
print(text)
```

## Installation

```bash
pip install transformers torch librosa soundfile
pip install whisper deepspeech
```

## Usage Examples

### Real-time Microphone Transcription
```python
recognizer = SpeechRecognizer(model='wav2vec2')
recognizer.transcribe_realtime(device='microphone')
```

### Batch Transcription
```python
results = recognizer.transcribe_batch(['file1.wav', 'file2.wav'])
```

## Performance
- Wav2Vec2: WER 3.5% (LibriSpeech test-clean)
- Whisper: WER 2.8% (multilingual)
- DeepSpeech: WER 6.2% (English)

## Applications
- Voice assistants and dictation
- Meeting transcription
- Subtitle generation
- Voice search

**Author**: Jahnavi Ravi
