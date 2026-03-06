# Password Generator

A simple and secure password generator web application that creates strong random passwords with customizable options.

## Features

- Adjustable password length
- Include or exclude:
  - Lowercase letters (a–z)
  - Uppercase letters (A–Z)
  - Numbers (0–9)
  - Symbols (!@#$%^&*)
- Option to avoid ambiguous characters (l, 1, I, 0, O)
- Option to allow spaces
- Password strength indicator
- One-click copy using Clipboard API
- Download generated password as `.txt` file
- Hide / show generated password

## Concepts Used

- Arrays
- Random selection
- String manipulation
- DOM manipulation
- Clipboard API

## How It Works (Short)

The app builds a character pool based on selected options, randomly selects characters using JavaScript, and constructs a password string of the chosen length. The generated password can be copied instantly or downloaded for later use.

## Usage

1. Select password length
2. Choose required character sets
3. Click **Generate**
4. Copy or download the password

## Note

Always store passwords securely using a trusted password manager.
