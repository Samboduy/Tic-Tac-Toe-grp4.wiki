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
## Sound
When a player moves their piece, someone wins, a tie happens, or the game is restarted, play a sound.

```java
    public void loadSound() { // Creating a method to download the file, doing it in a try/catch so that the game does not crash
        Path path = FileSystems.getDefault().getPath("").toAbsolutePath();
        try {
            AudioInputStream audioInputStream = AudioSystem.getAudioInputStream(new File(path+ "/src/Ball_Drops.wav"));
            clip = AudioSystem.getClip();
            clip.open(audioInputStream);

        } catch (UnsupportedAudioFileException | IOException | LineUnavailableException e) {
            e.printStackTrace();
        }
    }
    public void playSound() {
        // if so that it only plays if victoryClip has something in it
        if (clip != null) {
            clip.setFramePosition(0); // So the audio always plays from the beggining
            clip.start();
        }
    }
```