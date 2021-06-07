# Spotanalyst
![](https://github.com/VijayasaiVS/spotanalyst/blob/master/webapp/frontend/img/spotanalyst%20-%20complete.png)
## Objective:

The main objective of our project is to anlayse the Mood of each song in the user's Spotify Account (Saved Songs/ Playlists) which is extracted using Spotify API.

***

## Dataset:
**Dataset Link:** [Click Here](https://www.kaggle.com/tomigelo/spotify-audio-features)

## Spotify Audio Features: (Mandatory Attributes)

  * **Acousticness:** A confidence measure from 0.0 to 1.0 of whether the track is acoustic. 1.0 represents high confidence the track is acoustic.
  * **Danceability:** Danceability describes how suitable a track is for dancing based on a combination of musical elements including tempo, rhythm 
                      stability, beat strength, and overall regularity. A value of 0.0 is least danceable and 1.0 is most danceable.
  * **Loudness:** The overall loudness of a track in decibels (dB).
  * **Speechiness:** Speechiness says about the amount of speech/words present in the song.
  * **Liveness:** This feature shows how much lively the song is.

❗ These audio features are _**meta data**_ of songs which is provided by Spotify itself and we are going to make use of _**Spotify API**_ to extract it from them.


***
## Tools
   
### Tools Used:

   1. **Python:** Programming language to carry this project.
   2. **Spotipy:** 
         * Spotify Library to get access to Spotify platform music data. 
         * Simple module to ease working with Spotify API: [Spotipy](https://spotipy.readthedocs.io/en/2.18.0/)
   3. **Plotly:** 
         * Used for Data Visualization. 
         * Access the resources here: [Plotly](https://plotly.com/)
   4. **Pandas, Numpy:** Used for Data Pre-processing, Data Analysis in CSV and to work with Dataframes
   5. **PyCaret:** 
         * To build the Machine Learning model (PyCaret is low code machine learning module that provides many unsupervised and supervised
                   learning algorithms.)
         * Link to this Library: [PyCaret](https://pycaret.org/)
         * **Model Used in this Project:** K Means for Clustering, Light Gradient Boosting Method for Classification afterwards.

### Advantages:
* Python provides many useful features which make it popular and valuable from the other programming languages.
* Python is easy to learn as compared to other programming languages. 
* Due to the simplicity of Python (Syntax and behaviour), developers can focus on solving the problem.
* Python can perform complex tasks using a few lines of code. 
* The advantage of being interpreted language, it makes debugging easy and portable. 
* Python is freely available for everyone and Python comes under the OSI approved open-source license.

### Some Basic Concepts:

* **Libraries:** Python Libraries are a set of useful functions that eliminate the need for writing codes from scratch. We are going to several libraries in our project like Pandas, Numpy, Matplotand etc,. Numpy is considered as one of the most popular machine learning library in Python. 

* **Dictionary:** We have dictionaries in python where keys are unique. We have so many different built-in functions and methods in the dictionaries. we can aslo access the values in the dictionary, update and delete the dictionary elements also. 

* **Modules:** A module is same as a code library which contains a set of functions of our application. We can create our own module or simply we can import built-in modules using certain commands. For our project, we are using some built-in modules for operations like Math and OS module.

* **JSON:** Since the spotify web API is made with javascript program. They also provide us the data as JSON file, JSON is text, written with JavaScript object notation. So we are going to change the format according to our needs.

* **Pandas:** Pandas is a Python library used for working with data sets. It has functions for analyzing, cleaning, exploring, and manipulating data. Pandas can clean messy data sets, and make them readable and relevant.