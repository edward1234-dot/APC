
import serial
import time
import random

# Change this if your Arduino uses a different port.
PORT = "/dev/ttyACM0"
BAUD = 9600

# Color numbers:
# 0 = Red, 1 = Blue, 2 = Green, 3 = Yellow

COLORS = ["RED", "BLUE", "GREEN", "YELLOW"]

ser = serial.Serial(PORT, BAUD, timeout=0.1)

# Arduino resets when serial connection opens.
time.sleep(2)
ser.reset_input_buffer()


def send(command):
    ser.write((command + "\n").encode())


def read_line():
    line = ser.readline().decode(
        errors="ignore"
    ).strip()

    if line:
        print("Arduino:", line)

    return line


def wait_for_robot(color):
    deadline = time.time() + 4

    while time.time() < deadline:
        line = read_line()

        if line == f"ROBOT_PRESS {color}":
            return True

        if line == f"ROBOT_MISSED {color}":
            return False

    return False


def robot_turn(sequence, level):
    print("\n========== ROBOT TURN ==========")
    print("Level:", level)

    for color in sequence:
        print("Robot presses:", COLORS[color])

        # Light up the corresponding LED.
        send(f"LED {color} 1")

        # Move the matching servo.
        send(f"ROBOT {color}")

        # Wait for the ultrasonic sensor to confirm.
        success = wait_for_robot(color)

        send(f"LED {color} 0")

        if not success:
            print("Robot press was not detected!")
            print("Check the servo and sensor alignment.")
            return False

        time.sleep(0.5)

    return True


def human_turn(sequence):
    print("\n========== HUMAN TURN ==========")
    print("Repeat the robot's sequence!")
    print("Move your hand in front of the sensors.")

    send("HUMAN")

    expected_position = 0

    while expected_position < len(sequence):

        line = read_line()

        if line.startswith("HIT "):
            try:
                color = int(line.split()[1])
            except (ValueError, IndexError):
                continue

            if color not in range(4):
                continue

            print("You pressed:", COLORS[color])

            send(f"LED {color} 1")
            time.sleep(0.2)
            send(f"LED {color} 0")

            expected = sequence[expected_position]

            if color != expected:
                print("\nWRONG COLOR!")
                send("PAUSE")
                return False

            print("Correct!")
            expected_position += 1

            time.sleep(0.2)

    send("PAUSE")
    print("\nAll inputs correct!")
    return True


def main():
    level = 1
    sequence = []

    print("\n================================")
    print("       ROBOT VS HUMAN")
    print("================================")
    print("The robot goes first!")
    print("Copy its sequence to win.")

    send("ALL_OFF")

    while True:

        # Add one new color each level.
        sequence.append(random.randint(0, 3))

        print("\n********************************")
        print("LEVEL", level)
        print("Sequence length:", len(sequence))
        print("********************************")

        time.sleep(1)

        # Robot demonstrates the sequence.
        if not robot_turn(sequence, level):
            print("Robot demonstration failed.")
            print("Please check the sensor calibration.")
            break

        time.sleep(1)

        # Human repeats the sequence.
        if human_turn(sequence):
            print("\nYOU WIN LEVEL", level, "!")
            level += 1
            time.sleep(2)

        else:
            print("\n================================")
            print("          GAME OVER")
            print("       YOU REACHED LEVEL", level)
            print("================================")
            print("Restarting in 4 seconds...")

            time.sleep(4)

            level = 1
            sequence = []

    send("PAUSE")
    ser.close()


try:
    main()

except KeyboardInterrupt:
    print("\nGame stopped.")

    send("PAUSE")
    ser.close()
