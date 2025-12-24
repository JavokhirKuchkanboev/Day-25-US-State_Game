Day 25: Working with CSV Data and the Pandas Library
📌 Project Overview
Today’s challenge focused on learning how to read, analyze, and manipulate data using Python. The day culminated in building a U.S. States Guessing Game, which combines data handling with the turtle graphics library to create an interactive educational tool.

🚀 Key Learning Objectives
Reading CSV Files: Transitioning from the built-in csv module to the much more powerful pandas library.

DataFrames & Series: Understanding the primary data structures in Pandas.

Data Filtering: Extracting specific rows and columns based on conditions (e.g., finding the state with the highest temperature or getting coordinates for a specific state).

List Comprehension: Applying logic to iterate through data efficiently.

🛠️ Features
Interactive Map: A GUI window using a map of the United States as the background.

Real-time Scoring: Tracks how many states the user has correctly guessed out of 50.

Data Persistence: If the user quits, the program generates a states_to_learn.csv file containing the names of all the states they missed.

Dynamic Labeling: Correctly guessed states appear automatically at their specific x/y coordinates on the map.

💻 Tech Stack
Python 3

Pandas Library: For data manipulation and analysis.

Turtle Graphics: For the visual interface and coordinate handling.

📂 Project Structure
main.py: The primary logic for the game loop and user input.

50_states.csv: The dataset containing state names and their map coordinates.

blank_states_img.gif: The background image for the game.

states_to_learn.csv: (Generated) A list of missed states for future study.
