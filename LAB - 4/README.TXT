policy = {"min_length": 12, "require_upper": True,
          "require_lower": True, "require_digit": True,
          "require_symbol": True}
checks = {
    "Minimum length": policy["min_length"] >= 12,
    "Uppercase required": policy["require_upper"],
    "Lowercase required": policy["require_lower"],
    "Digit required": policy["require_digit"],
    "Symbol required": policy["require_symbol"]
}
for rule, passed in checks.items():
    print(f"{rule}: {'PASS' if passed else 'FAIL'}")
