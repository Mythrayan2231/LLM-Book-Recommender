# 📚 LLM Book Recommender

An AI-powered Book Recommendation System built using Large Language Models (LLMs), Hugging Face Transformers, vector search, and Gradio. The application recommends books based on user preferences by combining semantic search, zero-shot classification, and sentiment analysis.

---

## 🚀 Features

- 📖 Personalized book recommendations
- 🔍 Vector similarity search for 6,000+ books
- 🤖 Zero-shot text classification using Hugging Face Transformers
- 😊 Sentiment analysis for improved recommendation quality
- 🎨 Interactive Gradio web interface
- ⚡ Fast query response time (under 3 seconds)

---

## 🛠️ Tech Stack

- Python
- Hugging Face Transformers
- Gradio
- Pandas
- NumPy
- Scikit-learn
- Jupyter Notebook

---

## 📂 Project Structure

```
LLM-Book-Recommender/
│
├── books_cleaned.csv
├── books_with_categories.csv
├── books_with_emotions.csv
├── gradio-dashboard.py
├── data_exploration.ipynb
├── text-classification.ipynb
├── sentiment-analysis.ipynb
├── vector-search.ipynb
├── tagged_description.txt
├── cover-not-found.jpg
└── README.md
```

---

## 📊 Dataset

The project uses a curated dataset containing over **6,000 books** with metadata including:

- Title
- Author
- Description
- Categories
- Emotional tags

---

## ⚙️ Installation

Clone the repository

```bash
git clone https://github.com/your-username/LLM-Book-Recommender.git
cd LLM-Book-Recommender
```

Install dependencies

```bash
pip install -r requirements.txt
```

Run the application

```bash
python gradio-dashboard.py
```

---

## 💡 How It Works

1. Preprocess book metadata.
2. Generate semantic embeddings.
3. Perform vector similarity search.
4. Apply zero-shot classification.
5. Analyze sentiment.
6. Display personalized recommendations through the Gradio interface.

---

## 📈 Results

- Supports recommendations across 6,000+ books
- Semantic search using vector embeddings
- Improved personalization through sentiment analysis
- Response time under 3 seconds

---

## 🔮 Future Improvements

- User authentication
- Personalized user profiles
- Hybrid recommendation engine
- Cloud deployment using AWS
- Integration with OpenAI and Gemini APIs

---

## 👨‍💻 Author

**Mythrayan N P**

- LinkedIn: https://www.linkedin.com/in/mythrayan-n-p-37576a229
- GitHub: https://github.com/Mythrayan2231

---

## ⭐ If you found this project useful, consider giving it a Star!
