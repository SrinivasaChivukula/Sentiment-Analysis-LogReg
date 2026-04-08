# Sentiment Prediction with Logistic Regression 📈

Hey there! This project is a deep dive into building a **Multinomial Logistic Regression** model from the ground up to predict sentiment in tweets. Instead of just plugging in a black-box library, I decided to build the math (Softmax, Gradient Descent, etc.) myself to really understand what's happening under the hood.

## 🧐 What's the deal with this project?
The goal here is to classify tweets into different sentiment categories (Positive, Negative, Neutral). To make the model actually "smart," I integrated external **SocialSent Lexicons** which provide sentiment scores for words based on historical data and specific Reddit communities. 

### Why Lexicons?
Sometimes, a model needs a "dictionary" of sentiment to complement the patterns it learns from training data. By using Stanford's SocialSent data, the model gets a head start on understanding which words carry emotional weight.

---

## 🛠 The Technical Breakdown
- **Mathematical Core:** Implemented the **Softmax function** and **Cross-Entropy Loss** logic using NumPy.
- **Gradient Descent:** Built a custom `MultinomialLogisticRegression` class that updates weights iteratively.
- **Feature Engineering:** 
  - Extracted linguistic metrics like word counts and longest word lengths.
  - mapped tokens to sentiment scores from three different lexicons (Adjectives, Frequent words, and Subreddit-specific data).
- **Preprocessing:** Used `StandardScaler` to normalize features, ensuring the gradient descent doesn't go haywire during training.

---

## 📊 Evaluation
The model is evaluated using:
- **Accuracy:** The standard "how many did we get right?"
- **Macro F1 Score:** Essential for sentiment analysis because it treats all classes equally, even if some categories (like Neutral) have way more data than others.

---

## 🚀 How to Run
1. **Clone the Repo:**
   ```bash
   git clone https://github.com/SrinivasaChivukula/Sentiment-Analysis-LogReg.git
   cd Sentiment-Analysis-LogReg
   ```
2. **Install Dependencies:**
   ```bash
   pip install pandas numpy scikit-learn
   ```
3. **Launch the Engine:**
   Open `main.ipynb` in your favorite Jupyter environment. The script will automatically download the **TweetEval** dataset on its first run and link up with the provided lexicons in the `data/` folder.

---

## 📂 Project Structure
- `main.ipynb`: The main notebook where the preprocessing, training, and evaluation happens.
- `data/`: Contains the SocialSent lexicons utilized for feature extraction.
- `.gitignore`: Keeps the repo clean by excluding the dynamic datasets downloaded at runtime.

---

## 🧠 Lessons Learned
- **The Math Matters:** Implementing Softmax from scratch taught me more about vectorization than any tutorial ever could.
- **Data Synergy:** Integrating historical lexicons with modern tweets is a powerful way to add "domain knowledge" to a statistical model.
- **Convergence is key:** Learning how learning rates (`lr`) and epoch counts influence the loss curve in real-time.

---

## 👨‍💻 Author
**Srinivasa Chivukula**  
*Computer Science Major | AIML, CyberSecurity, and Cloud Technologies*

---
"Math + Data = Insight." 🚀
