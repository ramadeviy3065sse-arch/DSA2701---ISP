control_map = {
    "Credential theft": ["MFA", "login monitoring", "account recovery"],
    "Data loss": ["access restriction", "backup monitoring", "restore procedure"],
    "Malware": ["application allowlisting", "endpoint alerts", "isolated recovery"]
}
for risk, controls in control_map.items():
    print(risk + ":")
    for control in controls:
        print(" -", control)
