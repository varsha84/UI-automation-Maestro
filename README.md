# Android App Automation with Maestro

This project contains automation for the Android app using Maestro. The test covers the key flows on the "Me" screen.

## Test Flow

### 1. Launch the App
- The app is started with a cleared state to remove any previous session data.

### 2. Sign In
- Tap the **Sign in** button and log in using the test account created for this challenge.

### 3. Navigate to Me Screen
- Tap the **Me** tab to open the screen.

### 4. Check Activities
- Verify that the **Activity Count** shows `"None"`.

### 5. Check My Bag
- Verify that **Add clubs** is visible under **My Bag**.

### 6. Check “Off the tee” Section
- Scroll to **Driving** and make sure all values are empty (`"-"`).  
- Scroll to **Fairways hit** and make sure all values are empty (`"-"`).
