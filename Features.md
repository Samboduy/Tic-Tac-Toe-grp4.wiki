# tictactoe features

## AI

If AI is enabled, randomize position for "AI" to put their piece.
```java
    public void AIMove() {
        if (currentPlayer != startingPlayer) {
            //Filter empty squares to be only the empty tiles, so that we have a list of spots to pick from
            List<Square> emptySquares = (List<Square>)
                    squares.stream().filter(square -> square.getMarker() == ' ').collect(Collectors.toList());

            Collections.shuffle(emptySquares); //Shuffle array, basically randomizes the list
            if(emptySquares.size() > 0) { //To prevent crashes, check so there are more than 0 spots
                Square randomSquare = emptySquares.get(0); //get first in array
                randomSquare.doClick(); //Fake a click
            }

        };
    }
```
- Sound on some game events