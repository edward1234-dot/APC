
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

BACKGROUND = (10, 14, 25)
PANEL = (22, 30, 48)
WHITE = (255, 255, 255)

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
    font_small = ImageFont.truetype(font_path, 15)
except:
    font_title = ImageFont.load_default()
    font_text = ImageFont.load_default()
    font_small = ImageFont.load_default()


def convert_rgb565(image):
    image = image.convert("RGB")
    output = bytearray()

    for r, g, b in image.getdata():
        value = ((r >> 3) << 11) | ((g >> 2) << 5) | (b >> 3)
        output.append(value & 255)
        output.append((value >> 8) & 255)

    return bytes(output)


def display(title, lines, color=(60, 150, 255)):
    image = Image.new("RGB", (WIDTH, HEIGHT), BACKGROUND)
    draw = ImageDraw.Draw(image)

    draw.rounded_rectangle(
        (5, 5, WIDTH - 5, HEIGHT - 5),
        radius=12,
        fill=PANEL,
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
            fill=WHITE,
            font=font_text,
            anchor="mt"
        )
        y += 32

    board.draw_image(
        0,
        0,
        WIDTH,
        HEIGHT,
        convert_rgb565(image)
    )


def send(command):
    ser.write((command + "\n").encode())


def read_line():
    line = ser.readline().decode(errors="ignore").strip()

    if line:
        print("Arduino:", line)

    return line


def wait_for_robot(color):
    deadline = time.time() + 6

    while time.time() < deadline:
        line = read_line()

        if line == f"ROBOT_PRESS {color}":
            return True

        if line == f"ROBOT_MISSED {color}":
            return False

    return False


def wait_for_human_ready():
    deadline = time.time() + 5

    while time.time() < deadline:
        if read_line() == "HUMAN_READY":
            return True

    return False


def robot_turn(sequence, level, score):
    display(
        "ROBOT'S TURN",
        [
            f"LEVEL: {level}",
            f"SCORE: {score}",
            "Watch carefully!"
        ],
        (60, 150, 255)
    )

    send("PAUSE")
    send("ALL_OFF")

    for color in sequence:
        display(
            "ROBOT PRESSES",
            [
                f"LEVEL: {level}",
                color
            ],
            COLOR_RGB[color]
        )

        send(f"LED {color} 1")
        send(f"ROBOT {color}")

        success = wait_for_robot(color)

        send(f"LED {color} 0")

        if not success:
            return False

        time.sleep(0.3)

    return True


def human_turn(sequence, level, score):
    display(
        "YOUR TURN!",
        [
            f"LEVEL: {level}",
            f"SCORE: {score}",
            "Repeat the colors!",
            "Move your hand."
        ],
        (45, 210, 110)
    )

    send("HUMAN")

    if not wait_for_human_ready():
        send("PAUSE")
        return False

    position = 0
    deadline = time.time() + 60

    while position < len(sequence):

        if time.time() > deadline:
            send("PAUSE")
            return False

        line = read_line()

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
            display(
                "WRONG COLOR!",
                [
                    "GAME OVER",
                    f"LEVEL: {level}",
                    f"SCORE: {score}"
                ],
                (240, 55, 65)
            )

            send("PAUSE")
            return False

        send(f"LED {color} 1")

        display(
            "CORRECT!",
            [
                color,
                f"{position + 1}/{len(sequence)}"
            ],
            COLOR_RGB[color]
        )

        time.sleep(0.4)

        send(f"LED {color} 0")

        position += 1

    send("PAUSE")
    return True


def main():
    level = 1
    score = 0
    sequence = []

    send("ALL_OFF")

    display(
        "ROBOT VS HUMAN",
        [
            "MEMORY CHALLENGE",
            "Robot goes first!",
            "Get ready!"
        ]
    )

    time.sleep(3)

    while True:

        sequence.append(random.choice(COLORS))

        display(
            "NEW LEVEL",
            [
                f"LEVEL: {level}",
                f"SCORE: {score}"
            ]
        )

        time.sleep(1)

        if not robot_turn(sequence, level, score):

            display(
                "ROBOT ERROR",
                [
                    "Press not detected",
                    "Restarting..."
                ],
                (240, 55, 65)
            )

            time.sleep(3)

            level = 1
            score = 0
            sequence = []

            continue

        if human_turn(sequence, level, score):

            score += len(sequence)

            display(
                "LEVEL COMPLETE!",
                [
                    f"LEVEL: {level}",
                    f"SCORE: {score}",
                    "Well done!"
                ],
                (45, 210, 110)
            )

            level += 1

            time.sleep(2)

        else:

            display(
                "GAME OVER",
                [
                    f"REACHED LEVEL: {level}",
                    f"FINAL SCORE: {score}",
                    "Restarting..."
                ],
                (240, 55, 65)
            )

            time.sleep(4)

            level = 1
            score = 0
            sequence = []

        send("ALL_OFF")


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
