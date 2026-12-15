# Rent-A-car Chatbot

A guided web lesson for school students, based on "Application 5 – Chatbot" from the Applied AI course. Students watch a chatbot get built, trained and tested in the browser, and learn why each step exists.

## What it teaches

The 4 steps of application building, as 4 steps on the page:

1. **Understand the problem:** travellers cannot easily find rental shops, learn the rules or compare options. Can a chatbot help?
2. **Data acquisition:** the course's `intents.json` as a table (or raw JSON). Students can add their own sentence or reply.
3. **Train the model**, one stage at a time: tokenization, word roots (stemming), bag of words, the neural network, then real training with live loss and accuracy charts.
4. **Test and use:** measured training and validation accuracy, a messenger-style chat with a "How the bot decided" panel, and a continuous-improvement box (add a missed sentence, retrain, compare).

Every stage has a "What is happening and why?" box, glossary tooltips and a "Show me the code" box with the course's real Python.

## Run it

Open `index.html` in a web browser. It is one file with no install, no server and no internet needed, so it can be uploaded to an LMS as it is.

## Folder layout

```
index.html   the whole lesson (HTML, CSS and JavaScript)
README.md    this file
```

## How it relates to the Python course app

The same as the course: the `intents.json` data, NLTK-style tokenizing, Porter stemming, a bag of words, a network with two hidden layers of 8, 1000 epochs, batch size 8, Adam with learning rate 0.001, and the rule "answer only if more than 75% sure, else say `I do not understand...`".

Different (on purpose, so it can run in any browser):

- **JavaScript, not Python.** The tokenizer, stemmer and network are written in JavaScript. PyTorch and NLTK cannot run in a web page. The Python in the "Show me the code" boxes is the course's own code, for reading only.
- **`ChatBot.json`, not `ChatBot.pth`.** A web page cannot write a PyTorch file. The page keeps the same information (weights, words, tags) as JSON and offers it as a download.
- **80/20 split.** The course trains on all the data and shows no test score. This lesson holds back about 20% of each topic's sentences and reports real training and validation accuracy. The 80% figure on the course slide is about speech recognition, so it is not used. With about 20 held-out sentences, the score moves a few points between runs.
- **Extra data:** more example sentences (marked purple in Step 2), a new "bikes" topic whose reply is made up, and a hidden "not taught" topic so off-topic questions get the fallback.
- If none of the words in a question are known, the bot does not guess.
- Replies are picked at random from a topic's responses, as in the course, so "hi" may get any of the four greetings.

## Try this (5 experiments)

1. In Step 3b, type `renting, rented, rentals`. What do the roots look like?
2. In Step 3c, type a sentence with a made-up word. What happens to it?
3. Train twice. Why are the accuracy numbers a little different each time?
4. In Step 4, ask `do you sell pizza?`. The bot is often wrong. Pick "Something I was not taught" in Continuous improvement, retrain, and ask again.
5. In Step 2, add a new topic sentence, such as `do you rent scooters` under Bikes. Retrain and test it. Then try a sentence with only words the bot has never seen.

## Checks run

Run in Chrome and in Node against the page's own code: training completes (about 3 seconds), validation accuracy lands around 70-80%, there are no console errors across all 4 steps, and `hi`, `i want a rental car`, `do you have bikes?`, gibberish and a typo behave as described above.
