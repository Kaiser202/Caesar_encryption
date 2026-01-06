Caesar Cipher Encryption & Decryption
📌 Overview

This project implements a Caesar cipher, one of the earliest and simplest encryption techniques. The cipher works by shifting each alphabetical character in a message by a fixed number of positions down the alphabet. While not secure by modern standards, it serves as an excellent introduction to string manipulation, control flow, and input validation in Python.

The project supports both encryption and decryption using a shared core function, with thin wrapper functions to clearly distinguish each operation.

⚙️ How It Works

Each letter in the input text is shifted by a user-defined number (shift)

Uppercase and lowercase letters are preserved

Non-alphabetic characters (spaces, punctuation, numbers) remain unchanged

Decryption reverses the shift using the same key