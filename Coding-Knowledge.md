## Basic Toggle Switch Using a Button
Using a Bool variable `isWorkingOut` that changes each time the button is tapped.  This method switches the button text and status label using an if statement.  WatchKit Interface controls don't have properties, methods must be used to control everything.
```
var isWorkingOut = false

func workoutButtonTapped() {
    isWorkingOut = !isWorkingOut
    if isWorkingOut {
      statusTextLabel.setText("Run!!")
      workoutButton.setTitle("Recover")
    } else {
      statusTextLabel.setText("Recover")
      workoutButton.setTitle("Run!!)
    }
  }
```