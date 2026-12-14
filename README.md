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
1. Open `University_FAQ_Bot.ipynb` in Google Colab.
2. Upload `intents.json` from this repo. The notebook reads it from `/content/intents.json`.
3. Run all cells and chat with the bot. Type `quit` to stop.

> **Note:** The original `intents.json` was lost. The one here is a reconstruction with 8 intents (greeting, admissions, courses, fees, exams, hostel, placements, goodbye). Where the notebook's saved output shows a bot reply, that reply is reused word for word. The training questions were written new, so retraining will give results close to, but not exactly the same as, the original run.
```bash
pip install nltk tensorflow scikit-learn pandas numpy
```
