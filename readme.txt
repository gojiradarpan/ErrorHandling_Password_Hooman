
Password Generator

This project is a simple password generator made with Python.

Features
- Allows the user to insert their own password.
- Checks password strength.
- Generates a new password if the entered password is not strong enough.
- Generates passwords with uppercase letters, lowercase letters, numbers and special characters.
- Allows the user to encrypt the password using Caesar Cipher.

 Files
- `main.py`: Runs the program.
- `passgen.py`: Contains the password generator, password strength checker and Caesar Cipher functions.

 How to Run
1. Make sure Python is installed.
2. Keep `main.py` and `passgen.py` in the same folder.
3. Run the following command:
bash
python main.py

MY UPDATE on error handling:
The passgen.py file could actually use numbers of error handling but I have only gone for the non-numeric  input for the character count.
I did this because it's the first thing the user sees and it's a bummer when user types anythhing other than integer to the "How many characters do you want to choose?" question and the program crashes.