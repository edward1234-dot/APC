
import os
import sys
import time
import random
import serial
from PIL import Image, ImageDraw, ImageFont

PORT = "/dev/ttyUSB0"
BAUD = 9600

COLORS = ["RED", "BLUE", "GREEN", "YELLOW"]

COLOR_RGB = {
    "RED": (240, 55, 65),
    "BLUE": (55, 120, 255),
    "GREEN": (45, 210, 100),
    "YELLOW": (255, 205, 40)
}

RUNTIME = os.path.expanduser("~/Whisplay/runtime")

if not os.path.isdir(RUNTIME):
    RUNTIME = "/home/pi/Whisplay/runtime"

sys.path.insert(0, RUNTIME)

from whisplay_client import create_whisplay_hardware

board = create_whisplay_hardware(
    app_id="robot-vs-human",
    display_name="Robot vs Human",
    icon="R",
    priority=10,
    use_daemon_default_log=True
)

board.set_backlight(85)

WIDTH = board.LCD_WIDTH
HEIGHT = board.LCD_HEIGHT

font_path = "/usr/share/fonts/truetype/dejavu/DejaVuSans.ttf"
bold_path = "/usr/share/fonts/truetype/dejavu/DejaVuSans-Bold.ttf"

try:
    font_title = ImageFont.truetype(bold_path, 25)
    font_text = ImageFont.truetype(font_path, 19)
except:
    font_title = ImageFont.load_default()
    font_text = ImageFont.load_default()


def convert_rgb565(image):
    image = image.convert("RGB")
    output = bytearray()

    for r, g, b in image.getdata():
        value = ((r >> 3) << 11) | ((g >> 2) << 5) | (b >> 3)
        output.append(value & 255)
        output.append((value >> 8) & 255)

    return bytes(output)


def display(title, lines, color=(60, 150, 255)):
    image = Image.new("RGB", (WIDTH, HEIGHT), (10, 14, 25))
    draw = ImageDraw.Draw(image)

    draw.rounded_rectangle(
        (5, 5, WIDTH - 5, HEIGHT - 5),
        radius=12,
        fill=(22, 30, 48),
        outline=color,
        width=3
    )

    draw.text(
        (WIDTH // 2, 22),
        title,
        fill=color,
        font=font_title,
        anchor="mt"
    )

    draw.line(
        (18, 60, WIDTH - 18, 60),
        fill=color,
        width=2
    )

    y = 80

    for line in lines:
        draw.text(
            (WIDTH // 2, y),
            str(line),
            fill=(255, 255, 255),
            font=font_text,
            anchor="mt"
        )
        y += 32

    board.draw_image(
        0, 0, WIDTH, HEIGHT,
        convert_rgb565(image)
    )


def send(command):
    ser.write((command + "\n").encode())


def read_line():
    line = ser.readline().decode(errors="ignore").strip()

    if line:
        print("Arduino:", line)

    return line


def robot_turn(color):
    display(
        "ROBOT'S TURN",
        ["Watch the robot!", color],
        COLOR_RGB[color]
    )

    send("PAUSE")
    send("ALL_OFF")
    send(f"LED {color} 1")

    time.sleep(0.5)

    send(f"ROBOT {color}")

    deadline = time.time() + 8

    while time.time() < deadline:
        line = read_line()

        if line == f"ROBOT_PRESS {color}":
            return True

        if line == f"ROBOT_MISSED {color}":
            return False

    return False


def human_turn(color):
    display(
        "YOUR TURN!",
        [
            "Press the same",
            color + " button!",
            "You have 30 seconds"
        ],
        (45, 210, 110)
    )

    send("HUMAN")

    deadline = time.time() + 30

    while time.time() < deadline:
        line = read_line()

        if line == "HUMAN_READY":
            continue

        if not line.startswith("HIT "):
            continue

        try:
            index = int(line.split()[1])
        except (ValueError, IndexError):
            continue

        send("PAUSE")

        if index < 0 or index >= 4:
            return False

        return COLORS[index] == color

    send("PAUSE")
    return False


def main():
    score = 0
    round_number = 1

    send("ALL_OFF")

    display(
        "ROBOT VS HUMAN",
        ["One button challenge!", "Robot goes first!", "Get ready!"]
    )

    time.sleep(3)

    while True:
        color = random.choice(COLORS)

        display(
            "ROUND START",
            [
                f"ROUND: {round_number}",
                f"SCORE: {score}",
                "Get ready!"
            ]
        )

        time.sleep(2)

        robot_success = robot_turn(color)

        if robot_success:
            display(
                "ROBOT PRESSED!",
                ["Robot succeeded!", "Now your turn!"],
                (60, 150, 255)
            )
        else:
            display(
                "ROBOT MISSED!",
                ["Robot failed!", "Now your turn!"],
                (240, 55, 65)
            )

        time.sleep(2)

        human_success = human_turn(color)

        send("PAUSE")
        send(f"LED {color} 0")

        if robot_success and human_success:
            display(
                "IT'S A TIE!",
                ["Both succeeded!", "New round!"],
                (255, 205, 40)
            )
            score += 1

        elif robot_success and not human_success:
            display(
                "ROBOT WINS!",
                ["Robot pressed!", "You missed!", f"Score: {score}"],
                (240, 55, 65)
            )
            score = 0
            round_number = 0

        elif not robot_success and human_success:
            display(
                "YOU WIN!",
                ["Robot missed!", "You pressed!", "New round!"],
                (45, 210, 110)
            )
            score += 1

        else:
            display(
                "BOTH MISSED!",
                ["Nobody wins!", "Restarting round!"],
                (255, 205, 40)
            )
            score = 0
            round_number = 0

        time.sleep(3)

        send("ALL_OFF")
        round_number += 1


ser = None

try:
    ser = serial.Serial(PORT, BAUD, timeout=0.1)
    time.sleep(2)
    ser.reset_input_buffer()
    main()

except KeyboardInterrupt:
    print("Game stopped.")

except Exception as error:
    print("ERROR:", error)

finally:
    if ser is not None:
        try:
            ser.write(b"PAUSE\n")
            ser.write(b"ALL_OFF\n")
            ser.close()
        except:
            pass

    board.cleanup()
