risks = [
    ("Phishing", 4, 5),
    ("Power failure", 2, 4),
    ("Lost laptop", 3, 4)
]
for name, likelihood, impact in risks:
    score = likelihood * impact
    level = "High" if score >= 15 else "Medium" if score >= 8 else "Low"
    print(f"{name}: score={score}, level={level}")
