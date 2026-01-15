🗑️ Waste Segregation Using Convolutional Neural Networks (CNN)
📌 Project Overview

This project focuses on building a Convolutional Neural Network (CNN)–based image classification system to automatically classify waste materials into different categories. The goal is to support automated waste segregation, reduce manual sorting effort, and improve recycling efficiency.

🎯 Objective

Develop and train a CNN model to classify waste images into multiple categories

Perform data preprocessing, visualization, and analysis

Evaluate model performance using standard classification metrics

Demonstrate the applicability of deep learning in sustainable waste management

📂 Dataset Description

The dataset consists of images grouped into seven waste categories:

Cardboard

Food_Waste

Glass

Metal

Paper

Plastic

Other

Images vary in size and resolution

The dataset shows moderate class imbalance

Source: Publicly available Kaggle dataset

⚙️ Data Preprocessing

Images resized to a fixed dimension for consistency

Pixel values normalized to the range [0,1]

Labels encoded using label encoding

Dataset split into training and validation sets

📊 Exploratory Data Analysis

Class distribution visualized using bar plots

Sample images displayed for each category

Analysis revealed class imbalance and visual similarity between some waste types

🧠 Model Architecture

Convolutional Neural Network with:

Multiple convolution and max-pooling layers

Fully connected dense layers

Dropout for regularization

Optimizer: Adam

Loss Function: Categorical Crossentropy

📈 Model Training & Evaluation

Model trained for multiple epochs on training data

Performance evaluated using:

Accuracy

Precision

Recall

F1-score

Achieved 61% overall accuracy on validation data

Best performance observed for Plastic and Cardboard

Lower recall observed for Glass and Other due to visual overlap

🧾 Key Results

Overall Accuracy: 61%

Weighted F1-score: 0.61

Model successfully learns meaningful visual features from waste images

Provides a strong baseline for automated waste classification

🏁 Conclusion

The CNN-based model demonstrates the feasibility of using deep learning for automated waste segregation. While the model achieves reasonable performance, improvements such as data augmentation, increased dataset size, and advanced architectures could further enhance classification accuracy. This project highlights the potential of AI-driven solutions in promoting efficient and sustainable waste management systems.
