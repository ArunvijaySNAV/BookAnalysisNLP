<h1>NLP Sentiment Analysis on Book Chapters – Summary</h1>

<b>This project applies Natural Language Processing (NLP) techniques using Python and NLTK to analyze the sentiment of each chapter in a book. The goal is to determine whether a chapter is predominantly positive or negative based on its text content.</b>

<h2>What I Did in This Project</h2>

<h3>1. Loaded and Cleaned the Book</h3>

Read the text file containing the entire book

Split the book into separate chapters

Cleaned unnecessary characters and whitespace

<h3>2. Applied NLP Techniques</h3>

Used NLTK (Natural Language Toolkit) for:

Tokenization
Splitting text into sentences and words

Stopword removal
Filtering out common words (the, is, an…)

Sentiment Analysis using VADER
Understanding emotional tone at chapter level

<h3>3. Sentiment Analysis (Main Logic)</h3>

For each chapter, sentiment score was calculated using:

<b>score = analyzer.polarity_scores(chapter)</b>


Then, I compared positive vs negative score:

<h4>
if score['pos'] > score['neg']:

    print("Positive Chapter:", chNo + 1)
else:

    print("Negative Chapter:", chNo + 1)
</h4>