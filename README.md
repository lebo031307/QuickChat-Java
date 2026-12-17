# QuickChat

A Java console messaging app built for the PROG5121 module at The Independent Institute of Education (IIE). A user registers, logs in, then sends or stores messages and finally searches, deletes and reports on the stored messages.

**Author:** Lebogang Mphahlele

## What this project shows
- Object-oriented design with separate Login, Message and StoredMessages classes
- Input validation with Java regular expressions
- Menus, loops and arrays
- Reading and writing JSON files with json-simple
- Unit testing with JUnit 4, run automatically on every push with GitHub Actions

## Features

### 1. Registration and login
- The user enters a first name, last name, username, password and cell number.
- The username must contain an underscore and be no more than five characters long. Success message: "Username successfully captured."
- The password must have at least eight characters, a capital letter, a number and a special character. Success message: "Password successfully captured."
- The cell number must be +27 followed by nine digits, checked with a regex (for example +27838968976). Success message: "Cell number successfully captured."
- After registering, the user logs in. A correct login shows a personalised welcome message. A wrong login shows "Username or password incorrect, please try again".

### 2. QuickChat messaging
- QuickChat only starts after a successful login and shows "Welcome to QuickChat."
- The user says once how many messages they want to enter.
- A numeric menu keeps running until the user chooses Quit: 1 Send messages, 2 Show recently sent messages, 3 Quit (a fourth option, Stored Messages, is described below).
- For each message the program checks the recipient number, checks the message is not longer than 250 characters, and creates a random ten-digit message ID and a message hash such as 00:0:HITONIGHT.
- The user can send, disregard or store each message.
- After a message is sent, the program shows the message ID, hash, recipient and message, and the total number of messages sent.
- Messages that are stored are saved in a JSON file (messages.json, see below).

### 3. Stored messages (main menu option 4)
When this menu opens, messages.json is read into the stored messages array and shown. The user can then:
1. Display the sender and recipient of all stored messages
2. Display the longest stored message
3. Search for a message ID and show the recipient and message
4. Search for all sent or stored messages for a recipient
5. Delete a stored message using its message hash
6. Display a report of all stored messages
7. Go back to the main menu

## About messages.json
QuickChat saves every message you choose to **store** in a file called `messages.json`, so stored messages are still there after you close the program and open it again.
- Each stored message is saved with its message ID, message hash, recipient and message text. Sent and disregarded messages are not saved in this file.
- The file is created on your own computer the first time you store a message.
- It is read back when QuickChat starts and when the Stored Messages menu opens. Deleting a message from the menu also updates the file.
- The file is **not part of this repository**. It is listed in `.gitignore`, so the messages you type while testing are never uploaded. Anyone who runs the project starts with no stored messages and only sees the messages they store themselves.

## How the project grew
The project was built in three parts. Each part added to the same code.

- **Part 1:** registration and login with validation and unit tests (LoginTest).
- **Part 2:** the QuickChat messaging feature (Message class, MessageTest, JSON storage and GitHub Actions).
- **Part 3:** arrays, the Stored Messages menu, reading the JSON file back, and reports. Part 1 was not changed. What changed in Part 3, and why:
  - **Where messages are kept:** the Message class used to have its own lists and a counter. A new StoredMessages class now keeps parallel arrays (ID, hash, recipient, text, flag) plus sent, disregarded and stored arrays. This gives one place for the data, so searching and deleting never leave a second copy behind.
  - **Main menu option 2:** it used to show "Coming Soon." It now shows a report of all sent messages.
  - **Main menu option 4:** new Stored Messages menu with six actions.
  - **JSON file:** it used to be write-only, and each run saved only that run's stored messages. It is now read back when QuickChat starts and when the Stored Messages menu opens, and deleting a message updates the file. Stored messages now survive a restart.
  - **Disregarded messages:** these used to only show "Press 0 to delete the message." They are now also kept in a disregarded array for the session.
  - **Recipient check:** it used to accept +27 followed by nine digits only. It now also accepts 0 followed by nine digits, because the test data includes a local number (0838884567).
  - **Unit tests:** LoginTest and MessageTest still pass, and StoredMessagesTest now checks the arrays, JSON reading, searches, delete and reports.
  - **GitHub Actions:** it now runs all three test classes. The lib folder also holds the json-simple jar needed to read the JSON file.
  - **Comments:** every class and method has a comment, and sources are listed.

## Message class methods
- checkMessageID() checks the ID is not longer than ten characters
- checkRecipientCell() checks the recipient number format and international code
- createMessageHash() builds the hash from the ID, message number, and the first and last word
- SentMessage() lets the user send, disregard or store a message
- printMessages() returns all messages sent while the program is running
- returnTotalMessages() returns the total number of messages sent
- storeMessage() stores messages in the JSON file

## Sample test data
These five messages are used to test the program. The names and numbers are made up.
1. +27834557896, "Did you get the cake?", Sent
2. +27838884567, "Where are you? You are late! I have asked you to be on time.", Stored
3. +27834484567, "Yohoooo, I am at your gate.", Disregarded
4. 0838884567, "It is dinner time!", Sent
5. +27838884567, "Ok, I am leaving without you.", Stored

## Project structure
- `src/lebogangmphahlele_part1`: LebogangMphahlele_Part1.java (main class), Login.java, Message.java, StoredMessages.java
- `test/lebogangmphahlele_part1`: LoginTest.java, MessageTest.java, StoredMessagesTest.java
- `lib`: junit-4.12.jar, hamcrest-core-1.3.jar, json-simple-1.1.jar
- `.github/workflows/TestJava.yml`: runs all the tests on every push
- `.gitignore`: keeps messages.json out of the repository

## How to run
1. Open the project in NetBeans (JDK 1.8). Make sure json-simple-1.1.jar is in the project Libraries.
2. Run LebogangMphahlele_Part1.java.
3. Register, log in, then use the QuickChat menu. Store a message to see messages.json being created.
4. To run the tests, right-click a test file and choose Test File.

## Testing
The unit tests cover username, password and cell number validation, registration and login, message length and recipient number (success and failure), the message hash and message ID, send, disregard and store, the total number of messages, printing sent messages, and the stored messages arrays, JSON reading, searches, delete and reports. The tests also run automatically on GitHub through GitHub Actions every time code is pushed.

## Assumptions
- The sender of a message is the logged-in user's full name.
- The recipient search covers sent and stored messages, not disregarded ones.
- Only stored messages can be deleted by hash. The success message leaves out the final full stop, to match the example in the brief.
- The unit tests use 0838884567 as the recipient of message 4 and a placeholder for the ID, because the brief gives no recipient for that message.

## Technologies
Java (JDK 1.8), NetBeans IDE, JUnit 4.12, json-simple 1.1, Git and GitHub, GitHub Actions

## References
- Farrell, J. (2019) *Java Programming*. 9th edn. Boston: Cengage Learning.
- W3Schools (n.d.) *Java Tutorial*. Available at: https://www.w3schools.com/java/ (Accessed: 17 September 2026).
- W3Schools (n.d.) *Java Regular Expressions*. Available at: https://www.w3schools.com/java/java_regex.asp (Accessed: 17 September 2026).
- W3Schools (n.d.) *Java ArrayList*. Available at: https://www.w3schools.com/java/java_arraylist.asp (Accessed: 17 October 2026).
- W3Schools (n.d.) *Java Create and Write To Files*. Available at: https://www.w3schools.com/java/java_files_create.asp (Accessed: 28 October 2026).
- json-simple (n.d.) *json-simple library*. Available at: https://github.com/fangyidong/json-simple (Accessed: 03 November 2026).

## License
This project is released under the MIT License. See the LICENSE file.
