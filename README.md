
#include <Wire.h>
#include <Adafruit_PWMServoDriver.h>

Adafruit_PWMServoDriver pwm = Adafruit_PWMServoDriver();

const int trigPins[4] = {A0, A2, 6, 13};
const int echoPins[4] = {A1, A3, 7, 12};

const int ledPins[4] = {2, 4, 3, 5};
const int buttonPins[4] = {8, 10, 9, 11};

const char* names[4] = {"RED", "BLUE", "GREEN", "YELLOW"};

const int REST_ANGLE = 0;
const int PRESS_ANGLE = 45;

const int servoMin = 150;
const int servoMax = 600;

const float ROBOT_CHANGE = 0.5;

bool humanMode = false;
bool buttonLatched[4] = {false, false, false, false};

unsigned long lastButtonTime[4] = {0, 0, 0, 0};

void moveServo(int channel, int angle) {
  angle = constrain(angle, 0, 180);
  int pulse = map(angle, 0, 180, servoMin, servoMax);
  pwm.setPWM(channel, 0, pulse);
}

float readDistance(int sensor) {
  digitalWrite(trigPins[sensor], LOW);
  delayMicroseconds(3);
  digitalWrite(trigPins[sensor], HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPins[sensor], LOW);

  long duration = pulseIn(echoPins[sensor], HIGH, 30000);

  if (duration == 0) return -1;

  return duration * 0.0343 / 2.0;
}

float getDistance(int sensor) {
  float total = 0;
  int count = 0;

  for (int i = 0; i < 3; i++) {
    float d = readDistance(sensor);

    if (d > 0) {
      total += d;
      count++;
    }

    delay(60);
  }

  if (count == 0) return -1;

  return total / count;
}

int getColorIndex(String color) {
  color.trim();
  color.toUpperCase();

  for (int i = 0; i < 4; i++) {
    if (color == names[i]) return i;
  }

  return -1;
}

void allLightsOff() {
  for (int i = 0; i < 4; i++) {
    digitalWrite(ledPins[i], LOW);
  }
}

void robotPress(int color) {
  humanMode = false;

  float before = getDistance(color);

  moveServo(color, PRESS_ANGLE);
  delay(700);

  float after = getDistance(color);

  moveServo(color, REST_ANGLE);
  delay(400);

  if (before > 0 && after > 0 &&
      abs(before - after) >= ROBOT_CHANGE) {

    Serial.print("ROBOT_PRESS ");
    Serial.println(names[color]);

  } else {

    Serial.print("ROBOT_MISSED ");
    Serial.println(names[color]);
  }
}

void startHumanMode() {
  humanMode = true;

  for (int i = 0; i < 4; i++) {
    buttonLatched[i] = false;
    lastButtonTime[i] = 0;
  }

  Serial.println("HUMAN_READY");
}

void checkHumanButtons() {
  if (!humanMode) return;

  for (int i = 0; i < 4; i++) {

    bool pressed = (digitalRead(buttonPins[i]) == LOW);

    if (pressed && !buttonLatched[i]) {

      if (millis() - lastButtonTime[i] > 200) {

        buttonLatched[i] = true;
        lastButtonTime[i] = millis();

        Serial.print("HIT ");
        Serial.println(i);
      }
    }

    if (!pressed) {
      buttonLatched[i] = false;
    }
  }
}

void handleCommand(String command) {
  command.trim();

  if (command == "HUMAN") {
    startHumanMode();
    return;
  }

  if (command == "PAUSE") {
    humanMode = false;
    return;
  }

  if (command == "ALL_OFF") {
    allLightsOff();
    return;
  }

  if (command.startsWith("ROBOT ")) {
    int index = getColorIndex(command.substring(6));

    if (index >= 0) {
      robotPress(index);
    }

    return;
  }

  if (command.startsWith("LED ")) {
    int firstSpace = command.indexOf(' ');
    int secondSpace = command.indexOf(' ', firstSpace + 1);

    if (secondSpace > 0) {
      String color = command.substring(firstSpace + 1, secondSpace);
      int state = command.substring(secondSpace + 1).toInt();

      int index = getColorIndex(color);

      if (index >= 0) {
        digitalWrite(ledPins[index], state ? HIGH : LOW);
      }
    }
  }
}

void setup() {
  Serial.begin(9600);

  Wire.begin();

  pwm.begin();
  pwm.setPWMFreq(50);

  for (int i = 0; i < 4; i++) {
    pinMode(trigPins[i], OUTPUT);
    pinMode(echoPins[i], INPUT);

    pinMode(ledPins[i], OUTPUT);
    pinMode(buttonPins[i], INPUT_PULLUP);

    digitalWrite(trigPins[i], LOW);
    digitalWrite(ledPins[i], LOW);

    moveServo(i, REST_ANGLE);
  }

  delay(1000);

  Serial.println("READY");
}

void loop() {
  if (Serial.available()) {
    String command = Serial.readStringUntil('\n');
    handleCommand(command);
  }

  checkHumanButtons();
}
