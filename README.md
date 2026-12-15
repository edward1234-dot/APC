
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

  if (count ==
