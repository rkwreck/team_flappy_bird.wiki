## Project Description
Physics Trivia is an educational trivia game about physics, specifically, the branch of mechanics. Players will click "Play Now!" and one question at a time will display on the screen for them. The quiz is a fixed set and order of multiple-choice questions, and their score is kept track of based on their keyboard input. Instructions will tell them to type in "a", "b", "c", or "d". Some of the questions only have two options: "a" and "b". When all 10 questions are answered, the player will be notified of the score they got out of 10. This fits the purpose of my team's project, which is to create educational minigames in order to teach users the value of computer science and learning how to code.

**Model:** The game has Java backend code that utilizes a for loop and if statements to keep track of the player's score based on a variable created of type Scanner called keyboardInput.

**View:** The game has its own HTML page and style of CSS. There is also a general style.scss page in our repository that is used for the style of all pages.

**Control:** The game has its own controller called PhysicsTriviaController.java which connects the frontend with the backend by storing the quiz questions in an ArrayList and creating a String called physicsTrivia which has its own request parameters, as well as adding an attribute for model called "answer" (referring to the answer for each question) and returning the physicsTrivia.html page from the repository's games directory.

## Code Plan
Weeks 9 and 10: Have full frontend (both HTML and CSS/SCSS) and controller work done for game page.

Week 11: Make sure to have the game frontend follow the Bootstrap layouts, scss files, and general frontend organization of the website.

## Design Wireframe
Example of quiz question being displayed:
![](https://raw.githubusercontent.com/rkwreck/team_flappy_bird/1e391cc52b7a80eeaddf86d9641a8a54e19a2efb/src/main/resources/static/images/physicsTrivia_wireframe.jpg)

## Runtime Video

[Google Drive Link](https://drive.google.com/file/d/1TEdoYqW7FQVM-FgFGwuKP5RuKqhUD6iO/view?usp=sharing)

## Final Runtime Week 11
[Google Drive Link](https://drive.google.com/file/d/1R6rOlu8beyvAywYTEREnRqIVa8cBihvt/view?usp=sharing)