Movie Review Sentiment Classification
📌 Project Overview: This project applies deep learning techniques to classify IMDB movie reviews as either positive or negative. Using the IMDB dataset of 50,000 preprocessed reviews, the model demonstrates how different optimisers and regularisation methods affect performance, accuracy, and generalisation. The project was created purely for learning and educational purposes.

🗂️ Dataset
Source: IMDB Movie Review Dataset
Size: 50,000 reviews (25,000 training + 25,000 testing)

Labels:
0 → Negative review
1 → Positive review

⚙️ Methodology
- Data Preparation
- Reviews encoded as integers (word index).
- Sequences padded to equal length.
- Embedded using Keras Embedding layer.
- Model Architecture
- Input: Word-index sequences.

Layers:
Embedding layer (word vectors)
GlobalAveragePooling1D (sequence aggregation)
Dense hidden layers (ReLU activation)
Dense output layer (Sigmoid activation).
Optimisers & Regularisation
Optimisers: Adam, RMSProp, SGD.
Regularisation: Dropout, L2 weight decay.
Goal: Reduce overfitting & improve robustness.

📊 Results
Regularisation techniques helped mitigate overfitting.
Optimiser choice significantly influenced training stability.
Final model achieved strong performance in classifying sentiment.

🎯 Key Learnings
Importance of handling variable-length text inputs.
Role of optimisers in convergence speed and accuracy.
How dropout and L2 regularisation enhance generalisation.

🙏 Dedication
I dedicate this project to [Name/Person], as a small token of appreciation. This work was created solely for learning purposes and to strengthen my understanding of deep learning concepts.
