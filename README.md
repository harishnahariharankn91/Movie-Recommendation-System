# Movie-Recommendation-System

*COMPANY*: CODTECH IT SOLUTIONS

*NAME*: HARISHNA H

*INTERN ID*: CTIS5325

*DOMAIN*: ARTIFICIAL INTELLIGENCE

*DURATION*: 4 WEEKS

*MENTOR*: NEELA SANTOSH

Task Description: Movie Recommendation System

The objective of this task is to design and implement a simple yet effective Movie Recommendation System that suggests movies to users based on their preferences. The system should analyze movie information such as genres and user ratings to provide personalized recommendations. The project demonstrates the practical application of machine learning techniques such as content-based filtering and collaborative filtering.

A recommendation system is widely used in platforms like Netflix, Amazon Prime, and Spotify to enhance user experience by predicting and suggesting relevant content. In this task, the system will recommend movies either based on similarity between movie features (content-based filtering) or based on user behavior patterns (collaborative filtering).

The first approach, Content-Based Filtering, recommends movies that are similar to a given movie. It works by analyzing movie attributes such as genre, keywords, or descriptions. In this task, movie genres are converted into numerical vectors using TF-IDF (Term Frequency-Inverse Document Frequency). Then, cosine similarity is calculated to measure how closely related two movies are. When a user enters a movie name, the system computes similarity scores and displays the top recommended movies with similar genres.

The second approach, Collaborative Filtering, recommends movies based on user ratings. It uses a user-movie rating matrix where rows represent users and columns represent movies. By computing similarity between users (or items), the system identifies users with similar tastes and recommends movies liked by similar users but not yet watched by the current user. Cosine similarity is used to measure user similarity in this task.

The system should allow users to input a movie name, and it should generate a list of recommended movies. If the movie is not available in the internal dataset, the system may optionally fetch movie information from an external API (such as OMDb API) to retrieve genre data and then compare it with the dataset for generating recommendations.

The implementation will be done using Python programming language. Libraries such as pandas will be used for data handling, scikit-learn for TF-IDF vectorization and cosine similarity, and requests (optional) for fetching online movie data. The system can be executed as a simple console application, and it can be further extended into a web-based application using frameworks like Streamlit or Flask.

The expected outcome of this task is a functional recommendation system capable of suggesting relevant movies based on user input. The system should demonstrate understanding of data preprocessing, similarity measures, and recommendation algorithms. Additionally, the project may include future enhancements such as integrating a larger dataset (e.g., MovieLens), improving accuracy with hybrid filtering, adding rating prediction models, or incorporating a graphical user interface.

Overall, this task provides hands-on experience in machine learning concepts and real-world application development. It strengthens understanding of data analysis, feature extraction, similarity computation, and user personalization techniques, which are essential skills in modern data science and artificial intelligence applications.

