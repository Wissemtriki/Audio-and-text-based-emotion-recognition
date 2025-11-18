# Audio-and-Text-Based Emotion Recognition

A multimodal approach for emotion recognition using audio and text. This project implements PyTorch models based on several research papers:
- Attention Based Fully Convolutional Network for Speech Emotion Recognition
- Multimodal Speech Emotion Recognition using Audio and Text
- Emotion Recognition from Speech

The system uses audio spectrograms and text embeddings (BERT) to classify emotions. Audio and text models are trained separately, embeddings concatenated, and only the classification layer is trained for multimodal predictions.

---

## Objective
Recognize emotion from variable-length audio signals and text.

## Dataset
- IEMOCAP dataset (https://sail.usc.edu/iemocap/)
- One-second audio samples are omitted.

---

## Methodology
- Audio model: log and delta spectrograms, processed via modified AlexNet.
- Text model: sentences embedded via BERT.
- Multimodal approach: concatenates embeddings and trains classification layer.

---

## License
You should contact me if you want to use this project.

---

## Author
- Wissem Eddine Triki

