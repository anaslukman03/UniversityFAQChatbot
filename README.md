# University Student FAQ Chatbot

Degree assignment: an intent-based chatbot that answers student questions about **admissions, courses, fees, exams, hostels and placements**.

## How it works
1. **Preprocessing** with NLTK: tokenizing, removing stop words, lemmatizing
2. **Encoding:** a Keras `Tokenizer` with padded sequences, plus a `LabelEncoder` for the intent tags
3. **Model:** Embedding → LSTM(64) → Dropout → Dense → Softmax, trained for 50 epochs
4. **Response:** the bot predicts the intent and picks a reply. If confidence is below **0.65**, it gives a fallback answer instead.

## Example
```
You: After graduation, is there any work placement for student
Chatbot (confidence 1.00): The university has a dedicated placement cell that assists students with internships and job placements.
```

## Tech
Python, NLTK, TensorFlow/Keras, scikit-learn, pandas, NumPy

## Run it
The notebook reads an `intents.json` file (made of tags, patterns and responses) from `/content/` in Google Colab. Upload it before running.
```bash
pip install nltk tensorflow scikit-learn pandas numpy
```
