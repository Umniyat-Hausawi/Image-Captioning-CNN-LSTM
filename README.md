# 🖼️ Image Captioning using CNN Encoder and LSTM Decoder

## 📌 Project Overview

This project explores **Image Captioning**, a deep learning task that combines **Computer Vision** and **Natural Language Processing (NLP)** to automatically generate textual descriptions for images.

The model takes an image as input, extracts visual features using a pretrained CNN encoder, and generates captions word-by-word using an LSTM decoder.

Example:

**Input:** Image of a dog running in grass  
**Output:** `"a dog running through the grass"`

---

## 🎯 Project Goal

The main objective of this project is to build an **end-to-end Image Captioning system** while deeply understanding the underlying deep learning concepts rather than only implementing pretrained solutions.

This project focuses on:

- Understanding encoder-decoder architectures
- Learning sequence generation using LSTM
- Applying computer vision with CNN feature extraction
- Understanding next-word prediction
- Evaluating generated captions using NLP metrics

---

## 🧠 Model Architecture

The project uses an **Encoder–Decoder architecture**:

### 1. CNN Encoder (Feature Extraction)

A pretrained **ResNet50** model is used to extract image features.

- Pretrained on ImageNet
- Final classification layer removed
- Output feature vector size: **2048**

The CNN transforms images into meaningful numerical representations.

---

### 2. LSTM Decoder (Caption Generation)

The decoder generates captions **word-by-word** using an LSTM network.

Pipeline:

```text
Image → CNN Features → LSTM Decoder → Generated Caption
```

The model predicts the **next word** sequentially until reaching the end token.

Example:

```text
start → a
start a → dog
start a dog → runs
```

---

## ⚙️ Technologies Used

- Python
- PyTorch
- Torchvision
- ResNet50
- LSTM
- NLTK
- NumPy
- Pandas
- Google Colab

---

## 🔄 Project Pipeline

1. Load dataset
2. Explore image-caption pairs
3. Clean captions
4. Add start/end tokens
5. Tokenization
6. Padding sequences
7. Extract image features using ResNet50
8. Train/Test split at image level (to avoid data leakage)
9. Create training samples
10. Build Dataset & DataLoader
11. Train CNN-LSTM model
12. Generate captions for unseen images
13. Evaluate model performance

---

## 📊 Model Evaluation

The model was evaluated using:

### BLEU Score

Measures word overlap between generated captions and human-written captions.

Metrics used:

- BLEU-1
- BLEU-2
- BLEU-4

### CIDEr Score

A metric specifically designed for **image captioning**, comparing generated captions against multiple human-written references.

---

## 📈 Final Results

### BLEU Scores (Best Checkpoint - Epoch 5)

```text
BLEU-1: 0.4779
BLEU-2: 0.2848
BLEU-4: 0.0821
```

### CIDEr Score

```text
CIDEr: 0.2271
```

---

## 💡 Key Learnings

Through this project, the following deep learning concepts were applied and understood:

- Encoder–Decoder Architecture
- CNN Feature Extraction
- Transfer Learning
- LSTM Sequence Modeling
- Tokenization
- Teacher Forcing
- Padding
- Next-word Prediction
- CrossEntropy Loss
- Backpropagation
- Model Evaluation for Text Generation
- Data Leakage Prevention

---

## ⚠️ Challenges & Improvements

Some limitations remained during caption generation, such as:

- Repetition in generated text
- Difficulty understanding fine-grained image details
- Occasional incorrect object descriptions

Potential future improvements:

- Add Attention Mechanism
- Replace LSTM with Transformer Decoder
- Use Beam Search for better generation
- Train on larger datasets

---

## 📝 Conclusion

This project successfully demonstrated how computer vision and sequence modeling can be combined to generate image captions automatically.

The model learned basic visual semantics such as objects, actions, and environments, while also demonstrating the challenges involved in text generation tasks.

Different training checkpoints were evaluated, and **Epoch 5 achieved the strongest performance**, outperforming later epochs and highlighting the importance of checkpoint selection during training.

---

## 👩‍💻 Author

**Umniyat Hausawi**  
AI Engineer | Machine Learning, Deep Learning & NLP Projects
