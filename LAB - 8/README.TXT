questions = {
    "Should an OTP be shared with a caller?": "no",
    "Should unknown email attachments be opened?": "no",
    "Should software updates be installed?": "yes"
}
score = 0
for question, answer in questions.items():
    response = input(question + " (yes/no): ").strip().lower()
    score += response == answer
print("Score:", score, "/", len(questions))
