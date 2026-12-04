# Mancala
Luke Renner (lrenner2), Colin Sprague (cspragu5), and Erdinc Ozturk (eozturk)

**Game:** Online, one-player mancala game versus computer player.

**How it works:** User can begin and select a difficulty to play against. User will play by selecting a pit. Stones are dispersed from the selected pit, moving counter-clockwise where one stone is dropped in one pit (of twelve) consecutively; stones skip over opponent goals. Turns alternate after each move unless the "Extra Turn Rule" occurs. The winner is determined by the player who contains more stones in their goal. The game ends when all pits of a single player are empty; remaining stones go to the other player. 
* Extra Turn Rule: If the final stone ends in the player's goal, that player gets an additional turn.
* Capture Rule: If the final stone ends in an empty pit of the player AND the opponent has stones in the opposing pit, the player places all opposing and personal stones of the two pits into their goal.
Detailed instructions are also listed in the game.

**How to run online:**
Use the version hosted on GitHub Pages - https://eozturk1968.github.io/cosc303finalproject/src/index.html

**How to run locally:** Due to the nature of the javascript files it is best to run a localhost server in order for everything to function correctly.

1) In a terminal within the main project folder run *py -3 -m http.server*
2) Then to access it through your browser go to *http://localhost:8000/src/index.html*
3) Enjoy the game.

**Goals**: We met our desired goal. A functioning and browser-playable Mancala game with clear user-interface, GUI, and an AI opponent with varying difficulties was created. Given more time, next steps would include polishing aspects of the game. That would include cleaning up the GUI for a more professional look, adjusting front-end communication and back-end algorithms for more responsive gameplay, and adjusting AI play style for more variability and enjoyment. Regarding AI, even easy mode seems very challenging. Adjusting so the AI selects random moves occasionally, or randomly selects one of its top 3-4 moves would make clear improvement.

**What We Learned and Time Logs:**

Luke Renner: I learned a lot about CSS/HTML/Javascript. I am a much more comfortable web developer and better understand how to connect HTML/CSS with Javascript and how to use different aspects (such as clicking on an element) to trigger events and ultimately implement the user-controlled aspect of the game. I feel more skilled to go and learn a new programming language on my own. Additionally, I learned a lot about working on large scale projects, how to more efficiently use Git and work progressively over a project. 
LR - Time log: 16 Hours; Specifics: (https://docs.google.com/spreadsheets/d/1F6lsDpdUXJvenBKSIJOaK411_AltJuDsNsDXxpwzP4M/edit?gid=0#gid=0)

Colin Sprague: At a higher level of code, I learned about heuristic functions, minimax algorithms, pruning, and writing in JavaScript. Specifically, I built on the skill of deriving a method to evaluate a state (in this case, an evaluation of a Mancala game board), whilst assigning certain weights to certain aspects of the given state. That included understanding the Mancala game, strategizing and understanding what makes a position 'winning', and translating those ideas to code. With this, I learned how to create a recursive search tree that derives the best move (based on the evaluation function) at a certain depth. More specifically, it recursively finds the best move given who's turn it is (maximizing score for AI, minimizing score for human), and returns the highest score, representing the move that, given best moves are always played, would place the AI at the best position. Additionally, I learned another way to optimize functions; alpha / beta pruning was used to ignore useless branches of the search tree, which greatly reduced the search time (by around 14x) and allowed for greater depths. Aside from coding specifics, I took away a lot of other skills. I learned how to better use GitHub through the terminal. I learned the importance of organization and consistency in code. I learned that a large part of coding is creating something that functions, but another large part of coding (that can be overlooked) is optimizing. I improved at walking through code to understand exactly what is happening (challenging with multi-perspective algorithms like evaluation and minimax) and improved at debugging. I also learned quite a lot about working as a team; specifically, communication is required, but it is also completely fine, beneficial, and necessary to trust that teammates will get done what they need to get done, and that contribution from different people can be tied in together to create a functioning project. Time Log: 20 Hours; Specifics: "./assets/docs/milestones-CS.txt" (https://github.com/eozturk1968/cosc303finalproject/blob/main/assets/docs/milestones-CS.txt)


Erdinc Ozturk: I learned a lot about JavaScript and about turning game rules into working code. I started by getting comfortable with JavaScript and with the full rules of Mancala, including sowing, captures, extra turns, and the end game. I then developed the core game logic: the board state, checking valid moves, sowing stones, captures, extra turns, detecting game over, and deciding the winner. I wrote a test suite for this logic (run with node test_mancala.js) to make sure every rule worked, which taught me how useful tests are for catching edge cases early. I also designed the game logic as a clean set of functions (move, isValidMove, board, current) so the computer player could plug into it, which showed me how important it is to agree on an interface when different people write different parts of a project. Later, I connected the Easy, Medium, and Hard buttons to the computer player so each difficulty level actually changes how far ahead the AI searches. Overall, I became much more confident in JavaScript, Git, and working as part of a team where each person's work has to fit together into one working game. Time Log: 18 Hours; Specifics: "./assets/docs/milestones-EO.txt" (https://github.com/eozturk1968/cosc303finalproject/blob/main/assets/docs/milestones-EO.txt)

**AI Usage Statement** 

Colin Sprague: AI was used to find inspiration, clean up ideas, ensure organization of code and data structures, debug issues, and help write testbenches. Chat logs were not saved. AI was used to derive ideas to implement and optimize the AI function (learn about minimax, alpha / beta pruning, maintaining consistency across file; I strategized and wrote the core implementation of ai.js). Testbench files (bench.js, bench_2.js) were written by AI to verify ai.js. Files were analyzed and manipulated further to do as intended. 

Luke Renner: AI (Claude) was used minimally, only for debugging purposes. Relied more on testing myself and online resources.

Erdinc Ozturk: I used Claude to brainstorm ideas for the Mancala project and to help debug issues while running the game locally.
