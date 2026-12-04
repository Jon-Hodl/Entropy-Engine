# Entropy Engine

A simple, interactive tool that visualizes how 11 coin flips generate one Bitcoin seed phrase word using BIP39 entropy.

## What it does

Each coin flip represents **1 bit** of binary data. Flipping 11 coins creates an 11-bit binary number, which can be any value from **0 to 2047**.

The BIP39 English wordlist contains exactly **2048 words**, so each 11-bit number maps to exactly one word. A standard 12-word seed phrase needs `12 × 11 = 132` coin flips.

## How to use

1. Open `index.html` in any modern browser.
2. Click individual bit boxes to flip them, or use the buttons to flip all coins at once.
3. Watch the calculation update in real time.
4. See the resulting BIP39 word and its index.
5. Toggle between 0-based and 1-based indexing.

## Live demo

Hosted on GitHub Pages: <https://jon-hodl.github.io/entropy-engine/>

## More Bitcoin Education

This project is part of [WhatIsBitcoin.com](https://www.whatisbitcoin.com), a Bitcoin-only education site.

## License

[MIT](LICENSE)
