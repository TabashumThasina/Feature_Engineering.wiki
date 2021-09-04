Welcome to the Feature_Engineering of Thasina's wiki!

1. Data Creation file: I have scraped 6 sites articles about Self driving cars and labeled them as Good and Bad Reviews


2. Exploration of Data: Some Data analyses are done in this notebook. For example, the frequency of each label and the frequencies of words in the articles

3. Feature Engineering: In this file, I did some text cleaning, and preparation such as removing punctuation, converting all to lowercase. Furthermore, did some feature selection process using tfidf.

4. Model Training: I only applied KNN and SVM, because of the small dataset. And also because the majority of the labels were from negative reviews, the models are predicting as negative. That's why no accuracy in the test set. That means the model is overfitting.