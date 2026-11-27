Hey guys, first draft of our Book Recommendation System (Project 8) is done. I've attached the notebook plus the two datasets it uses, ratings.csv and books.csv.

WHAT IT DOES
It predicts how a user would rate books they haven't read, then recommends the top 10. We used the Goodbooks-10k dataset (about 5.6 million ratings, 1 to 5 stars, of 10,000 books).

HOW THE NOTEBOOK WORKS
1. Load and clean: ratings.csv has rows like "user 42738 gave book 327 a 5", and books.csv maps book IDs to titles and authors. I removed rows with missing values and duplicates, because they broke the model (every prediction came out as 5).
2. Split: 80% of the ratings are used for training and 20% are hidden as a test set. We check the model by asking it to predict ratings it has never seen, like an exam on unseen questions.
3. Metrics: RMSE is the typical gap between predicted and real ratings (lower is better). Precision@10 is, of the 10 books ranked highest, the share the user really liked (rated 4 or more). Recall@10 is, of all the books the user liked, the share the model got into its top 10.
4. Baseline: predicts a rating from the user's average and the book's average. It's the simple thing to beat.
5. SVD (matrix factorization): finds hidden patterns in who likes what (like a "fantasy lover" pattern) without being told the categories. n_factors is how many patterns it looks for. I tried 20, 50 and 100.
6. Demo: top_n_for_user(user_id) shows 10 recommended books for a user, and liked_by_user(user_id) shows what they rated 5 stars so we can compare by eye.

RESULTS
Baseline: RMSE 0.856, precision@10 0.725, recall@10 0.337
SVD (100 factors, best): RMSE 0.831, precision@10 0.773, recall@10 0.372
SVD beat the baseline on every measure.

LIMITATIONS
Only one random split, I picked the best setting using the test results, and the recommendations lean towards popular books and include some duplicate editions of the same title.

TO RUN IT
Put the notebook and both CSVs in the same folder, then run the cells top to bottom. You'll need these libraries: pandas, scikit-learn, scipy and scikit-surprise. Colab is the easiest way, just upload the three files there. The tuning cell takes 10+ minutes.

TWO THINGS I NEED FROM YOU
1. Test the model with different user IDs. Use top_n_for_user(user_id) and liked_by_user(user_id) in the last cells, then check whether the recommendations look like what that person actually reads, and tell me anything that looks off.
2. Someone to start on the report. I can send the results and a plain-English explanation of each step to whoever takes it.

If anyone with more ML experience can also look over my evaluation, that would help a lot. The deadline is the 29th, so let's try to get feedback in the next couple of days.