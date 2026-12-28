def caesar(text, shift):
    result = ""
    for ch in text:
        if ch.isalpha():
            base = ord('A') if ch.isupper() else ord('a')
            result += chr((ord(ch) - base + shift) % 26 + base)
        else:
            result += ch
    return result
message = "Secure Communication"
encrypted = caesar(message, 3)
print("Encrypted:", encrypted)
print("Decrypted:", caesar(encrypted, -3))
