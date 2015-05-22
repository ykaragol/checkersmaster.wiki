Welcome to the checkersmaster wiki!

This project is an implementation of a turn-based game, Checkers.
To get information about Checkers Game, please refer to [Wikipedia](http://en.wikipedia.org/wiki/Draughts)

This implementation includes the following algorithms' implementations:
* [Greedy Algorithm](http://en.wikipedia.org/wiki/Greedy_algorithm)
* [Min-Max Algorithm](http://en.wikipedia.org/wiki/Minimax)
* [Alpha-Beta Pruning](http://en.wikipedia.org/wiki/Alpha%E2%80%93beta_pruning)


Various evaluation functions used in the game are:

* **Men Count Evaluation:** This evaluation type basically evaluates which player has most men and kings regardless of man or king difference.
* **Weightened Men Count Evaluation:** Men and kings have different weights.
* **Playable Weightened Men Count Evaluation:** Enhanced version of Weightened Men Count Evaluation. If a man or king cannot play, it is not counted.
* **Ratio Weightened Men Count Evaluation:** Compares not the count of men or kings, but the ratio of count regardless of man or king difference.
