🎬 Movie Recommendation System

An interactive Movie Recommendation System that suggests movies similar to your favorites. Built with Python, Streamlit, and Machine Learning, the system provides personalized recommendations along with movie posters for an engaging user experience.

🔹 Features

Recommend top 10 movies based on a selected title.

Display movie posters dynamically using the TMDB API.

User-friendly interface powered by Streamlit.

Uses cosine similarity for measuring movie similarity.

🔹 Project Overview

This project analyzes movie metadata and computes similarities to provide relevant recommendations. Users can select a movie from a dropdown list to receive a curated list of similar movies with posters. The project demonstrates:

Data handling: Efficient processing of movie metadata.

Machine Learning: Using similarity-based algorithms for recommendations.

API integration: TMDB API for fetching and displaying posters.

Web deployment: Interactive interface through Streamlit.

🔹 How It Works

Data Representation: Each movie is converted into a feature vector based on attributes like genres, keywords, and overview.

Similarity Calculation: Cosine similarity is computed between movie vectors.

Recommendation Generation: The system ranks movies by similarity and returns the top 10 recommendations.

Visual Output: Movie posters are fetched from TMDB API to enhance the interface.

🔹 Dataset

Contains movie metadata including titles, genres, IDs, and descriptions.

Preprocessed and stored in movie_data.pkl for efficient retrieval.

Used for computing similarity and generating recommendations.

🔹 Model

Based on cosine similarity, which measures the closeness between two movie vectors in multi-dimensional space.

Computes similarity scores to suggest the most relevant movies for a selected title.

🔹 Results

Displays a list of top 10 recommended movies for any selected movie.

Shows movie posters alongside titles for a visually appealing interface.

Provides an interactive experience for exploring movie recommendations.