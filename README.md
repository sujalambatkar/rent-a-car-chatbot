# Rent-A-car Chatbot

A small web lesson for school students: teach a car and bike rental chatbot, then test it.

## Run it

Open `index.html` in a web browser. Nothing to install, and it works offline.

## Use it

1. **Train:** tick at least 2 topics, then press **Train the bot**. The page then explains what happened.
2. **Test:** type a question or tap an example. Under the answer, a three-box picture shows how the bot decided. Type `quit` to end the chat.

## Same as the Python chatbot

The data from `intents.json`, the word steps (NLTK-style tokenizing, Porter stemming, bag of words), the network (two hidden layers of 8), the training settings (1000 rounds, batch size 8, Adam, learning rate 0.001) and the 75% confidence rule.

## Different from the Python chatbot

- Extra example sentences, listed in `ADDED` in `index.html`.
- A new bikes topic. Its reply is made up for the lesson.
- A hidden "not taught" topic, so off-topic questions get "I do not understand...".
- If none of the words are known, the bot does not guess.
