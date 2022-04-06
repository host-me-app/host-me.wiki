## Step 1:

Download ans install Node.js on your computer : https://nodejs.org/en/download/

## Step 2:

Open your terminal and execute the following command : `npm install -g firebase-tools`

## Step 3:

- Open your terminal on Android Studio at your project root path and execute `firebase login`
- Follow the link and log in with our email address : host.me.app2022@gmail.com

## Step 4:

Run `firebase init` on your terminal

- Press Y and press ↵ Enter
- Select our firebase project (host-me-9072b) and press ↵ Enter
- Select (by using the keyboard arrows and pressing space to select) Firestore, Storage and Emulators and press ↵ Enter
- Accept the default settings until you reach Emulators Setup by pressing ↵ Enter
- Select (by using the keyboard arrows and pressing space to select) Authentication, Firestore and Storage emulators and press ↵ Enter
- Accept the default settings until you reach the end of the procedure

## Step 5:

- Run `firebase emulators:start` to simply start the emulator.
- If you want to import the data saved in the directory `emulated-firebase`, add the flag `--import ./emulated-firebase` to the previous command
- If you want to save data when you exit the emulator add the flag `--export-on-exit` to the previous command (be careful if you want to run `gradlew connectedCheck` when using this flag, the data tested will be saved and the continuous integration will fail)

## Additional support:

https://firebase.google.com/docs/emulator-suite/install_and_configure