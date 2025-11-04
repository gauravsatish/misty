# 1. Interencdec

> Can you get the real meaning from this file. Download the file [here](https://artifacts.picoctf.net/c_titan/108/enc_flag).

## Solution:

This was a slightly more challenging solution, involving multiple algorithms that were used to encrypt it.
Running `cat enc_flag`, we get:
`YidkM0JxZGtwQlRYdHFhR3g2YUhsZmF6TnFlVGwzWVROclgyZzBOMm8yYXpZNWZRPT0nCg==`

The `==` at the end is a telltale sign of a base64 encoding, which I knew from past experience. Running it through a decoder gives us:
`b'd3BqdkpBTXtqaGx6aHlfazNqeTl3YTNrX2g0N2o2azY5fQ=='`
Looking at the `b'` at the start, I initially thought it was like a byte encoded string, but that didn't make sense in this context, only does when storing data or sending data over netcat for example. Looking at the string, we again see a `==` at the end, telling me that this was likely base64 again, so I ran it through the decoder again (after removing the `b'` and `'`, I got:
`wpjvJAM{jhlzhy_k3jy9wa3k_h47j6k69}`

Here, we can clearly see the flag format, i.e. a word followed by a string enclosed in curly braces. This told me that whatever encryption algorithm being used here did not affect special characters or numbers, only letters. Common ones include ROT13, or Caesar. ROT13 gave nothing, and after trying Caesar through an online decoder, I got:
`picoCTF{caesar_d3cr9pt3d_a47c6d69}`

## Flag:

```
picoCTF{caesar_d3cr9pt3d_a47c6d69}
```

## Concepts learnt:

- Base64
- Caesar Cipher

## Resources:

- [Base64 Decoder](https://www.base64decode.org/)
- [Caesar Cipher Decoder](https://cryptii.com/pipes/caesar-cipher)


***
