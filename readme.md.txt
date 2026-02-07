# Speech Emotion Recognition using CNN

Name: Abir Yadav  
Task: AI Club – Speech Emotion Recognition

## Dataset
RAVDESS emotional speech dataset (8 emotions)

## Preprocessing
- Silence trimming
- Log-Mel spectrogram extraction
- Padding to fixed size
- Stratified 80/10/10 split

## Model
- 2D CNN
- Batch Normalization
- Global Average Pooling
- Dropout for regularization

## Performance
- Accuracy ~60%
- Macro F1 ~0.60

## Inference
```bash
python predict.py sample.wav
