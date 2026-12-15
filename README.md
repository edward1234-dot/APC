
#include <Wire.h>
#include <Adafruit_PWMServoDriver.h>

Adafruit_PWMServoDriver pwm =
  Adafruit_PWMServoDriver();

const int trigPins[4] = {A0, A2, 13, 13};
const int echoPins[4] = {A1, A3, 7, 12};

const int ledPins[4] = {2, 4, 3, 5};

// Color order: RED, BLUE, GREEN, YELLOW
const char* names[4] = {
  "RED", "BLUE", "GREEN", "YELLOW"
};

const int servoMin = 150;
const int servoMax = 600;

const int REST_ANGLE = 0;
const int PRESS_ANGLE = 45;

const float ROBOT_CHANGE = 5.0;
const float HUMAN_CHANGE = 8.0;

float baseline[4] = {-1, -1, -1, -1};
bool humanMode = false;
bool sensorLatched[4] = {false, false, false, false};

float readDistance(int sensor) {
  digitalWrite(trigPins[sensor], LOW);
  delayMicroseconds(3);

  digitalWrite(trigPins[sensor], HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPins[sensor], LOW);

  long duration =
    pulseIn(echoPins[sensor], HIGH, 25000);

  if (duration == 0) return -1;

  return duration * 0.0343 / 2.0;
}

void moveServo(int channel, int angle) {
  int pulse = map(
    angle, 0, 180, servoMin, servoMax
  );

  pwm.setPWM(channel, 0, pulse);
}

void setLED(int color, bool state) {
  if (color >= 0 && color < 4) {
    digitalWrite(ledPins[color], state);
  }
}

void allLEDsOff() {
  for (int i = 0; i < 4; i++) {
    setLED(i, false);
  }
}

void calibrateSensor(int i) {
  float total = 0;
  int count = 0;

  for (int j = 0; j < 3; j++) {
    float d = readDistance(i);

    if (d > 0) {
      total += d;
      count++;
    }

    delay(60);
  }

  baseline[i] = count > 0 ? total / count : -1;
}

void robotPress(int color) {
  humanMode = false;

  Serial.print("ROBOT_MOVING ");
  Serial.println(color);

  // Record the sensor distance with servo at rest.
  float before = readDistance(color);

  // Move the servo into the sensor's detection area.
  moveServo(color, PRESS_ANGLE);
  delay(500);

  float after = readDistance(color);

  bool detected =
    before > 0 &&
    after > 0 &&
    abs(after - before) >= ROBOT_CHANGE;

  // Return the servo to rest.
  moveServo(color, REST_ANGLE);
  delay(600);

  // Refresh the resting distance.
  calibrateSensor(color);

  if (detected) {
    Serial.print("ROBOT_PRESS ");
    Serial.println(color);
  } else {
    Serial.print("ROBOT_MISSED ");
    Serial.println(color);
  }
}

void handleCommand(String command) {
  command.trim();

  if (command == "HUMAN") {
    humanMode = true;

    for (int i = 0; i < 4; i++) {
      sensorLatched[i] = false;
    }

    Serial.println("HUMAN_READY");
    return;
  }

  if (command == "PAUSE") {
    humanMode = false;
    allLEDsOff();
    return;
  }

  if (command == "ALL_OFF") {
    allLEDsOff();
    return;
  }

  if (command.startsWith("ROBOT ")) {
    int color = command.substring(6).toInt();

    if (color >= 0 && color < 4) {
      robotPress(color);
    }

    return;
  }

  if (command.startsWith("LED ")) {
    int color, state;

    if (sscanf(command.c_str(),
        "LED %d %d", &color, &state) == 2) {
      setLED(color, state == 1);
    }
  }
}

void checkHumanSensors() {
  if (!humanMode) return;

  for (int i = 0; i < 4; i++) {
    float d = readDistance(i);

    if (baseline[i] > 0 && d > 0) {

      // Detect a hand approaching the sensor.
      if (!sensorLatched[i] &&
          d < baseline[i] - HUMAN_CHANGE) {

        sensorLatched[i] = true;

        Serial.print("HIT ");
        Serial.println(i);
      }

      // Wait until the hand moves away.
      if (sensorLatched[i] &&
          d > baseline[i] - 4) {

        sensorLatched[i] = false;
      }
    }

    delay(60);
  }
}

void setup() {
  Serial.begin(9600);

  for (int i = 0; i < 4; i++) {
    pinMode(trigPins[i], OUTPUT);
    pinMode(echoPins[i], INPUT);
    pinMode(ledPins[i], OUTPUT);

    digitalWrite(trigPins[i], LOW);
  }

  allLEDsOff();

  pwm.begin();
  pwm.setPWMFreq(50);

  delay(500);

  // Move all servos to their resting positions.
  for (int i = 0; i < 4; i++) {
    moveServo(i, REST_ANGLE);
  }

  delay(1000);

  // Calibrate with all servo arms resting.
  for (int i = 0; i < 4; i++) {
    calibrateSensor(i);
  }

  Serial.println("READY");
}

void loop() {
  if (Serial.available()) {
    String command = Serial.readStringUntil('\n');
    handleCommand(command);
  }

  checkHumanSensors();
}
