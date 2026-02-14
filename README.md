# Auto Tagging Support Tickets Using LLM


Project Overview
This project demonstrates how to automatically tag support tickets into predefined categories using a Large Language Model (LLM). The goal is to streamline ticket management, improve response efficiency, and explore the capabilities of modern LLMs in text classification tasks.

Objective
-Automatically classify support tickets based on their content.
-Compare zero-shot and fine-tuned approaches for multi-class prediction.
-Apply few-shot learning to improve tagging accuracy.
-Output the top 3 most probable tags per ticket.

Dataset
-Source: Free-text Support Ticket Dataset
-Content: Each entry contains a ticket description in natural language.
-Format: CSV/JSON with columns such as Ticket Description and Category (for labeled data if available).-

Tools & Frameworks
-Hugging Face Transformers: For LLM model implementation and fine-tuning
-Datasets (Hugging Face): Loading and preprocessing ticket data
-PyTorch / TensorFlow: Backend for model training
-Scikit-learn / Pandas: Evaluation and data manipulation

Implementation Steps
1.Data Preprocessing
-Load the support ticket dataset using pandas or datasets.
-Clean text (remove special characters, normalize case, etc.).
-Split data into train, validation, and test sets.

2.LLM Selection
-Used Hugging Face models (e.g., bert-base-uncased, distilbert-base-uncased) for classification tasks.
-Considered both zero-shot and fine-tuned approaches.

3. Zero-Shot Classification
-Provide model with a ticket description and a list of potential tags.
-Model predicts the likelihood of each tag without prior training on the dataset.

4. Fine-Tuning (Optional)
-Train the LLM on labeled support tickets for better performance.
-Output top 3 tags using model probabilities.

5. Few-Shot Learning
-Include a few labeled examples in the prompt to guide predictions.
-Helps the LLM generalize better without full fine-tuning.

6. Evaluation
-Metrics: Accuracy, F1-Score, Precision, Recall.
-Compare zero-shot vs fine-tuned performance.

Skills Gained
-Prompt engineering for LLMs
-Text classification using zero-shot, few-shot, and fine-tuned methods
-Multi-class prediction and ranking
-Handling free-text data and preprocessing for LLMs
