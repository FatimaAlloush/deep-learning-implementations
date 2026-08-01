# Deep Learning Implementations

A curated collection of deep learning implementations developed to strengthen practical understanding of modern machine learning architectures across **Natural Language Processing (NLP)** and **Computer Vision (CV)**.

This repository contains hands-on implementations of fundamental deep learning models, training techniques, and learning pipelines using TensorFlow, Keras, Hugging Face Transformers, and related Python libraries. The projects were completed as part of my continuous learning journey in AI and complement larger engineering projects such as my MiniGPT-JAX implementation and reinforcement learning projects.

---

## Repository Structure

```text
Deep-Learning-Implementations/
│
├── Natural-Language-Processing/
├── Computer-Vision/
└── requirements.txt
```

---

# Natural Language Processing

### Named Entity Recognition (NER)

* Extracted named entities from English and Arabic text using Natural Language Processing techniques.

### Audio Silence Detection

* Detected and extracted non-silent audio segments together with their corresponding timestamps.

### Tweet Preprocessing Pipeline

* Built an NLP preprocessing pipeline for large Twitter datasets by removing punctuation, URLs, emojis, and stop words, followed by Part-of-Speech tagging to extract adjectives for downstream binary classification tasks.

### Text Summarization using T5

* Fine-tuned the **T5-small** Transformer model from Hugging Face for abstractive text summarization.

### Music Generation using LSTM

* Implemented an LSTM-based sequence generation model to generate music.
* Trained using categorical cross-entropy loss and the Adam optimizer.

### Date Translation using Attention

* Built an encoder-decoder LSTM architecture with an attention mechanism to translate human-readable dates into standardized machine-readable formats.

### Emojifier

Implemented two emotion classification models:

* Word embedding-based classifier using pretrained GloVe embeddings.
* LSTM-based sequence classifier.

### Word Embeddings

* Solved word analogy tasks using pretrained word embeddings and cosine similarity.

### Transformer Model

* Built and trained a Transformer architecture to understand self-attention, positional encoding, encoder-decoder blocks, and sequence modeling.

### Character-Level Text Generation

* Developed a recurrent neural network (RNN) for character-level language modeling and text generation.

---

# Computer Vision

### Neural Style Transfer

* Implemented artistic image generation using Neural Style Transfer with the VGG19 architecture.

### Face Recognition

* Built face verification and recognition models using TensorFlow.

### Object Detection using YOLO

* Implemented YOLO-based object detection for autonomous driving scenarios, including Non-Maximum Suppression (NMS) for prediction refinement.

### CNN Image Classification

* Designed and trained convolutional neural networks for binary and multiclass image classification tasks, including sign language digit recognition.

### Transfer Learning with MobileNetV2

* Applied transfer learning using MobileNetV2 with data augmentation techniques such as RandomFlip and RandomRotation, followed by fine-tuning to improve classification performance.

### Semantic Segmentation using U-Net

* Implemented the U-Net architecture for semantic image segmentation using sparse categorical cross-entropy for pixel-wise prediction.

---

# Topics Covered

* Deep Learning
* Neural Networks
* Natural Language Processing
* Computer Vision
* Sequence Models
* Transformers
* Attention Mechanisms
* Word Embeddings
* Transfer Learning
* Convolutional Neural Networks (CNNs)
* Recurrent Neural Networks (RNNs)
* Long Short-Term Memory (LSTM)
* Semantic Segmentation
* Object Detection
* Face Recognition
* Text Summarization

---

# Technologies

* Python
* TensorFlow
* Keras
* Hugging Face Transformers
* NumPy
* Matplotlib
* Jupyter Notebook

---

# Purpose

The objective of this repository is to document practical implementations of core deep learning architectures and algorithms while building a solid foundation in modern AI systems. These implementations complement larger end-to-end AI engineering projects by providing hands-on experience with the models and techniques that underpin today's machine learning applications.

---

## Author

**Fatima Alloush**

AI Engineer | Machine Learning | Deep Learning | Large Language Models | Reinforcement Learning
