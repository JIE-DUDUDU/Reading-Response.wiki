
![41431732273434_ pic](https://github.com/user-attachments/assets/0154a04d-e18d-4507-bcbe-202135e3245a)

pseudo-code。

Function setup():
  Create a canvas (900x700)
  Set background color to black


  Initialize school position:
    schoolX = width of the canvas (start from the right)
    schoolY = a random value within the lower part of the canvas height



Function draw():
  Set background color to black, clearing the previous frame

  If serial data (inData) is received:
    Map the inData value to the height of the canvas
    Update the bomb's vertical position (bombY)

  Draw the bomb symbol 💣:
    Set an appropriate text size
    Draw the bomb symbol at a fixed X position (100) and a dynamic Y position (bombY)

  Draw the school symbol 🏫:
    Set a larger text size
    Draw the school symbol at schoolX and schoolY
    Move the school symbol to the left each frame (schoolX -= 9)

  Check if the school moves off the canvas:
    If schoolX is less than -160:
      Reset schoolX to the width of the canvas (re-enter from the right)
      Randomly generate a new schoolY
      Set isExploding to false (reset explosion state)

  Detect collision between the bomb and the school:
    If the bomb and the school overlap:
      Set isExploding to true

  If a collision occurs (isExploding):
    Draw the explosion symbol 💥 at the current school position (schoolX, schoolY)
    Display the text "Holiday!" in the center of the canvas:
      Set text size, color, and bold style
      Draw the text at the center of the screen