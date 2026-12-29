# Data

The data files are not stored in this repository.
Running `topic09_sentiment.ipynb` downloads them into this folder.

Source: Amazon Reviews 2023 (McAuley Lab), https://amazon-reviews-2023.github.io/
Category: All_Beauty

- https://mcauleylab.ucsd.edu/public_datasets/data/amazon_2023/raw/review_categories/All_Beauty.jsonl.gz
- https://mcauleylab.ucsd.edu/public_datasets/data/amazon_2023/raw/meta_categories/meta_All_Beauty.jsonl.gz

Subset: random sample of 50,000 reviews (seed 42), 49,907 after cleaning.
The notebook also creates `reviews_scored.csv`, which the dashboard uses.
