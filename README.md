Created a simple webpage that lets you encrypt and decrypt text using the Vigenère Cipher. The whole thing is built with just HTML, CSS, and JavaScript.

How it works step by step:

1. You type your message into the input box.
2. You enter a key (which is just a word made of letters).
  Example: if the key is SECRET, the algorithm uses each letter of that word to decide how much to shift each character of your message.
3. When you press Encrypt, the script goes through your message letter by letter:
  For alphabetic characters (A–Z, a–z), it shifts them forward in the alphabet according to the matching letter in your key.
  If the key is shorter than your message, it just repeats again and again until the whole message is covered.
  Non-alphabet characters like spaces, numbers, or punctuation don’t change.
4. The encrypted text is displayed in the result box.
5. If you press Decrypt, the process is reversed:
  Instead of shifting forward, the letters are shifted backwards according to the key, and you get back your original message.
