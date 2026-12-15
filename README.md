
def robot_turn(sequence):
    display(
        "ROBOT'S TURN",
        ["Watch carefully!", f"{len(sequence)} buttons"],
        (60, 150, 255)
    )

    send("PAUSE")
    send("ALL_OFF")

    results = []

    for color in sequence:
        display("ROBOT PRESSES", [color], COLOR_RGB[color])

        send(f"LED {color} 1")
        time.sleep(0.4)
        send(f"ROBOT {color}")

        deadline = time.time() + 8
        success = False

        while time.time() < deadline:
            line = read_line()

            if line == f"ROBOT_PRESS {color}":
                success = True
                break

            if line == f"ROBOT_MISSED {color}":
                break

        results.append(success)
        time.sleep(0.4)

    return all(results)


def human_turn(sequence):
    display(
        "YOUR TURN!",
        [
            f"{len(sequence)} buttons",
            "Repeat the colors!",
            "30 seconds"
        ],
        (45, 210, 110)
    )

    send("HUMAN")

    position = 0
    deadline = time.time() + 30 * len(sequence)

    while position < len(sequence):
        if time.time() > deadline:
            send("PAUSE")
            return False

        line = read_line()

        if line == "HUMAN_READY":
            continue

        if not line.startswith("HIT "):
            continue

        try:
            index = int(line.split()[1])
        except (ValueError, IndexError):
            continue

        if index < 0 or index >= 4:
            continue

        color = COLORS[index]

        if color != sequence[position]:
            send("PAUSE")
            return False

        display(
            "CORRECT!",
            [color, f"{position + 1}/{len(sequence)}"],
            COLOR_RGB[color]
        )

        time.sleep(0.4)
        position += 1

    send("PAUSE")
    return True


def main():
    score = 0
    level = 1
    sequence = []

    send("ALL_OFF")

    display(
        "ROBOT VS HUMAN",
        ["ADAPTIVE CHALLENGE", "Robot goes first!"]
    )

    time.sleep(3)

    while True:
        sequence = random.sample(COLORS, level)

        display(
            "LEVEL START",
            [
                f"LEVEL: {level}",
                f"LED COUNT: {len(sequence)}"
            ]
        )

        time.sleep(2)

        robot_success = robot_turn(sequence)

        if robot_success:
            display(
                "ROBOT SUCCEEDED!",
                ["Now repeat the LEDs!"]
            )
        else:
            display(
                "ROBOT MISSED!",
                ["Your turn!"]
            )

        time.sleep(2)

        human_success = human_turn(sequence)

        send("PAUSE")
        send("ALL_OFF")

        if robot_success and human_success:
            display(
                "TIE!",
                ["Both succeeded!", "Next level!"],
                (255, 205, 40)
            )
            score += level
            level = min(level + 1, 4)

        elif robot_success and not human_success:
            display(
                "ROBOT WINS!",
                ["You missed!", f"Score: {score}"],
                (240, 55, 65)
            )
            level = 1
            score = 0

        elif not robot_success and human_success:
            display(
                "YOU WIN!",
                ["Robot missed!", "Next level!"],
                (45, 210, 110)
            )
            score += level
            level = min(level + 1, 4)

        else:
            display(
                "BOTH MISSED!",
                ["Restarting Level 1"],
                (255, 205, 40)
            )
            level = 1
            score = 0

        time.sleep(3)
