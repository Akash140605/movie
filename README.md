# 🎬 Movie Recommender

A **content-based movie recommendation system**: pick a movie you like and get the five most similar movies.

## How it works

1. Movie metadata (genres, keywords, cast, crew, overview) is combined into one text "tag" per movie.
2. The tags are turned into vectors and the **cosine similarity** between every pair of movies is computed (scikit-learn).
3. The movie list and the similarity matrix are saved (`m.pkl`, `similarity.pkl`) and loaded by the app.
4. The **Streamlit** app shows a dropdown; on *Recommend* it lists the 5 nearest movies.

## Run it

```bash
pip install -r requirements.txt
streamlit run app.py
```

## Built with

Python · pandas · scikit-learn · Streamlit
