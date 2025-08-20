moodmelody


Why I built this

"I listen to music while studying, coding, and decompressing. The 'what should I play now?' moment—those little music slumps—kept breaking my flow. I wanted something that understood how I felt and then just played music to match it."

That became moodmelody—a small project where NLP, a lightweight classifier, and the Spotify API come together to recommend tracks based on the emotion expressed in text. 


Technical Overview

MoodMelody combines NLP with Recommender Systems to enhance music discovery. Here's how it works:

Preprocesses user text (cleaning, tokenization, embeddings).

Uses a BiLSTM classifier to detect the underlying emotion.

Maps the detected emotion to a relevant playlist or song recommendation. 


Features

Emotion detection from free-form text prompts.

Pre-trained GloVe word embeddings for better semantic understanding.

BiLSTM classifier for accurate emotion prediction.

Recommendation engine mapping emotions to curated playlists.

Streamlit-based web app for interactive usage. 


Project Workflow

Dataset Preparation

Uses an emotion-labelled text dataset for training.

Preprocessing includes lowercasing, tokenization, stopword removal.

Embedding

GloVe vectors to represent words as dense embeddings.

Model Training

BiLSTM model is trained for multi-class emotion classification.

Prediction

User inputs a text prompt → preprocessing → embedding → model → emotion label.

Recommendation

Emotion label maps to predefined playlists (Spotify or YouTube links). 


Tech Stack

Language: Python

Libraries: TensorFlow / Keras, NLTK, NumPy, Pandas, Scikit-learn

Embeddings: GloVe

Model: BiLSTM

Deployment: Streamlit 


A General Overview

What it does:

You enter a thought, sentence, or paragraph.

The app predicts the mood or emotion behind your text.

It maps that mood to Spotify recommendations and shows playable tracks.

If you authenticate with Spotify, playback happens via your account and devices. 


How it Works

Text → Mood

Preprocessing: tokenization, lowercasing, basic cleanup.

A trained classifier (in saved_models/) predicts a mood label.

Model is designed to be lightweight for a snappy experience.

Mood → Music

Each mood is linked to specific search queries or audio feature hints.

The Spotify Web API (via spotipy) fetches tracks/playlists matching the mood.

It’s a mix of semantic nudging and API curation—lightweight but effective for version 1. 


Spotify Auth (why your Spotify opens, not mine)

Uses OAuth through spotipy.SpotifyOAuth.

You log in once → Spotify gives an access token tied to your account.

Spotipy handles token caching and refreshing.

The app client credentials identify the app, but playback happens on your end. 


App Shell

Built with Streamlit for quick UI, easy deployment, and a smooth user experience.
