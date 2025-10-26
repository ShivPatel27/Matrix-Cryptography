🔐 Matrix Cryptography - 1

This project was done by me in the first year of my undergrad that demonstrates a simple implementation of matrix-based encryption and decryption using Python and NumPy.
It is inspired by classical cryptographic systems like the Hill Cipher, but extended to operate on arbitrary matrix sizes with random key matrices.

📘 Overview

The program performs two main operations:

Encryption — Converts a plaintext message into a numeric matrix, multiplies it by a random key matrix, and produces an encrypted ciphertext matrix.

Decryption — Takes the ciphertext and key matrix, computes the inverse key matrix, and reconstructs the original message.

⚙️ Working Principle

Alphabet Mapping:

Characters are mapped to numeric values:
' ' → 0, 'a' → 1, 'b' → 2, ..., 'z' → 26.

Message Matrix Formation:

The plaintext is reshaped into a square matrix (matsize × matsize).

If the message length is not a perfect square, the matrix is padded with zeros.

Key Matrix Generation:

A random square matrix is generated using integers between 1 and 100.

The determinant of the key matrix is checked to ensure it is invertible (non-zero determinant).

Encryption:

Ciphertext matrix C is computed as:

𝐶
=
𝑃
×
𝐾
C=P×K

where P is the plaintext matrix and K is the key matrix.

Decryption:

The key matrix inverse is calculated:

𝐾
−
1
=
inv
(
𝐾
)
K
−1
=inv(K)

The message matrix is recovered:

𝑀
=
𝐶
×
𝐾
−
1
M=C×K
−1

The resulting numbers are rounded to the nearest integers and converted back to characters.

🧩 Example Usage
🔸 Encryption Phase
Enter your message: hello
Matrix size: 3

Plaintext matrix:
 [[8, 5, 12],
  [12, 15, 0],
  [0, 0, 0]]

Sender's Key (Encryption Key):
 [[92, 63, 80],
  [70, 48, 10],
  [91, 29, 47]]

Ciphertext matrix (Send this to the receiver):
 [[1546, 1085, 1210],
  [1770, 1200, 1460],
  [0, 0, 0]]

🔸 Decryption Phase
Enter the ciphertext matrix: [[1546,1085,1210],[1770,1200,1460],[0,0,0]]
Enter the sender's key matrix: [[92,63,80],[70,48,10],[91,29,47]]

Receiver's Key (Decryption Key):
 [[...inverse matrix values...]]

Decrypted plaintext matrix:
 [[8, 5, 12],
  [12, 15, 0],
  [0, 0, 0]]

Decrypted message:
 hello

🧠 Concepts Demonstrated

Matrix operations: multiplication, determinant, inverse

Encoding/decoding messages using numeric mappings

Random key generation and validation

Modular design for encryption and decryption

Handling non-square message lengths

🧰 Requirements

Python 3.8+

NumPy

Install dependencies (if not already installed):

pip install numpy

🚀 Running the Program

You can run the notebook in Google Colab or any Python environment.

Option 1: Google Colab

Upload the .ipynb file to Colab and run all cells sequentially.

Option 2: Local Execution

Save the script as matrix_cryptography.py and run it:

python matrix_cryptography.py

⚠️ Notes

Since the key matrix is generated randomly, encryption results differ every time.

The ciphertext and key matrix must be shared securely with the receiver for successful decryption.

This implementation is for educational purposes only and is not secure for real-world cryptography — floating-point precision and lack of modular arithmetic make it vulnerable.

✨ Future Improvements

Use modular arithmetic (e.g., mod 26) for character wrapping.

Allow support for uppercase letters, digits, and punctuation.

Implement padding schemes for non-square messages.

Build a GUI or CLI tool for easy interaction.

Author: Shiv Patel
Institution: MIT-WPU, Pune
Subject: Computational Physics / Matrix Cryptography Project
Language: Python
