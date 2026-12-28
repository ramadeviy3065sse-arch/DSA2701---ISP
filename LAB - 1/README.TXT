incidents = {"Unauthorized reading of a student rescord" : "Confidentiality",
            "Changing a mark without permission" : "Integrity",
            "A portal outage during registration" : "Availability"
            }
for incident, goal in incidents.items():
    print(f"{incident} -> {goal}")
