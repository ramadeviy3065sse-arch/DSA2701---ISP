files = ["notes.pdf", "marks.xlsx", "invoice.exe",
         "photo.jpg", "script.py", "setup.bat"]
risky = {".exe", ".bat", ".cmd", ".scr", ".js"}
for name in files:
    ext = "." + name.rsplit(".", 1)[-1].lower()
    if ext in risky:
        print("Review required:", name)
