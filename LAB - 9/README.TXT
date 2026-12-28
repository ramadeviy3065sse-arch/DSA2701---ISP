import hashlib
def sha256_text(text):
    return hashlib.sha256(text.encode()).hexdigest()
original = "Approved course content"
modified = "Approved course contents"
h1, h2 = sha256_text(original), sha256_text(modified)
print("Original:", h1)
print("Modified:", h2)
print("Integrity:", "MATCH" if h1 == h2 else "CHANGED")
