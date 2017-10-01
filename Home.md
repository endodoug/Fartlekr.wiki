# Watch OS Notes

- WatchKit uses .setText `textLabel.setText("🏃💨")` Watch OS general rule is properties are read-only, you cannot set them. Many properties can only be changed on the storyboard -> check the documentation.
- Contexts are how you pass values from one interface to another.
- WatchKit has no properties for controls. Everything is controlled programmatically with methods.
- awakeWithContext is where you set up the interface before launching
