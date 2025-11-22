#include <Wire.h>
#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>

#define SCREEN_WIDTH 128
#define SCREEN_HEIGHT 64
#define OLED_RESET -1
#define SCREEN_ADDRESS 0x3D
Adafruit_SSD1306 display(SCREEN_WIDTH, SCREEN_HEIGHT, &Wire, OLED_RESET);

unsigned long previousWaterCycle = 0;
const unsigned long toggleWaterCycle = 20000;  // 30 minutes in ms (example)
bool waterCycleActive = false;

// --- Moisture Variables ---
int thresholds[3] = { 200, 300, 400 };
int curthreshold = thresholds[0];


unsigned long pumpStartTime = 0;
unsigned long pumpDuration = 0;


const unsigned long rotationDelay1 = 600;  // ms between valid Quantity encoder updates
const unsigned long rotationDelay2 = 600;  // ms between valid Frequency encoder updates
unsigned long lastRotationTime1 = 0;
unsigned long lastRotationTime2 = 0;
// --Moisture Amount ---

// --- ENCODER VARIABLES ---
int counter = 0;
int counter2 = 0;
String dir = ".";
String dir2 = ".";
unsigned long last_run = 0;
unsigned long last_run2 = 0;
unsigned long button_time = 500;  // hold time (2 seconds)
unsigned long lastPrintTime = 0;

// --- BUTTON VARIABLES ---
const unsigned long debounceDelay = 50;     // debounce delay
const unsigned long encoderDebounce = 100;  // encoder debounce (ms)

// button 1
bool buttonHeld = false;
bool buttonState = HIGH;
bool lastButtonState = HIGH;
unsigned long lastDebounceTime = 0;
unsigned long buttonPressStartTime = 0;

// button 2
bool buttonHeld2 = false;
bool buttonState2 = HIGH;
bool lastButtonState2 = HIGH;
unsigned long lastDebounceTime2 = 0;
unsigned long buttonPressStartTime2 = 0;

// Soil Moisture
// --- Timing for sensor reading ---
int x = 0;
unsigned long moistPer = 0;
const unsigned long onTime = 250UL;   // sensor enable (or LED/pin 10) ON time
const unsigned long offTime = 250UL;  // sensor disable (or LED/pin 10) OFF time

unsigned long previousMillis = 0;
bool pin10State = false;

int time[3] = {2300, 3000, 4000};
bool timerActive = false;
int lastTime = 0;

// --- STATES ---
enum State { IDLE, FREQUENCY, QUANTITY };
State currentState = IDLE;

// --- FUNCTION DECLARATION ---
void updateDisplay(String line1, String line2 = "", String line3 = "");

void setup() {
  Serial.begin(9600);
    startPump(2300);
  currentState = IDLE;

  if (!display.begin(SSD1306_SWITCHCAPVCC, SCREEN_ADDRESS)) {
    Serial.println(F("SSD1306 allocation failed"));
    for (;;);
  }

  display.clearDisplay();
  display.setTextSize(2);
  display.setTextColor(SSD1306_WHITE);

  // Encoder pins
  pinMode(3, INPUT_PULLUP);
  pinMode(4, INPUT_PULLUP);
  pinMode(8, INPUT_PULLUP);
  pinMode(2, INPUT_PULLUP);

  // Buttons
  pinMode(9, INPUT_PULLUP);
  pinMode(11, INPUT_PULLUP);

  // Soil sensor & control pin
  pinMode(A0, INPUT);
  pinMode(10, OUTPUT);

  // Pump
  pinMode(6, OUTPUT);


  attachInterrupt(digitalPinToInterrupt(3), shaft_moved, FALLING);
  attachInterrupt(digitalPinToInterrupt(2), shaft_moved2, FALLING);
}

void loop() {

  unsigned long now = millis();

  if (currentState == IDLE && buttonState == HIGH && buttonState2 == HIGH) {
    static bool sensorEnabled = false;
    static unsigned long toggleTime = 0;
    const unsigned long ON_DURATION  = onTime;
    const unsigned long OFF_DURATION = offTime;

    if (!sensorEnabled) {
      // sensor is currently OFF
      if (now - toggleTime >= OFF_DURATION) {
        // Turn sensor ON
        digitalWrite(10, HIGH);  // enable sensor
        sensorEnabled = true;
        toggleTime = now;
        Serial.println("Sensor ENABLED");  // debug
      }
    } else {
      // sensor is currently ON
      if (now - toggleTime >= ON_DURATION) {
        // Time to read and then turn sensor OFF
        x = analogRead(A0);
        moistPer = (x * 100UL) / 1023UL;
        Serial.print("Read x = ");
        Serial.print(x);
        Serial.print("   moistPer = ");
        Serial.println(moistPer);

        updateDisplay("Moisture  Level:" + String(moistPer) + "%");

        digitalWrite(10, LOW);  // disable sensor
        sensorEnabled = false;
        toggleTime = now;
        Serial.println("Sensor DISABLED");  // debug
      }
    }
  }

if (x <= curthreshold && !waterCycleActive && (now - previousWaterCycle >= toggleWaterCycle)) {
  startPump(time[counter]);            // Start pump for duration based on mode
  previousWaterCycle = now;            // Reset interval timer
}

  // -------- BUTTON 1 --------
  int reading = digitalRead(9);
  if (reading != lastButtonState) lastDebounceTime = now;

  if ((now - lastDebounceTime) > debounceDelay) {
    if (reading != buttonState) {
      buttonState = reading;
      if (buttonState == LOW) {
        buttonPressStartTime = now;
        updateDisplay("Button 2  Pressed", "Hold for  0.5s");
      } else {
        buttonHeld = false;
      }
    }
  }

  if (buttonState == LOW && (now - buttonPressStartTime >= button_time)) {
    if (!buttonHeld) {
      buttonHeld = true;
      if (currentState == IDLE) {
        currentState = QUANTITY;
        updateDisplay("Quantity", "Mode:" + String(counter));
      } else if (currentState == QUANTITY || currentState == FREQUENCY) {
        updateDisplay("Moisture  Level:" + String(moistPer) + "%");
        currentState = IDLE;
      }
    }
  }

  lastButtonState = reading;

  // -------- BUTTON 2 --------
  int reading2 = digitalRead(11);
  if (reading2 != lastButtonState2) lastDebounceTime2 = now;

  if ((now - lastDebounceTime2) > debounceDelay) {
    if (reading2 != buttonState2) {
      buttonState2 = reading2;
      if (buttonState2 == LOW) {
        buttonPressStartTime2 = now;
        updateDisplay("Button 2  Pressed", "Hold for  0.5s");
      } else {
        buttonHeld2 = false;
      }
    }
  }

  if (buttonState2 == LOW && (now - buttonPressStartTime2 >= button_time)) {
    if (!buttonHeld2) {
      buttonHeld2 = true;
      if (currentState == IDLE) {
        currentState = FREQUENCY;
        updateDisplay("Frequency", "Mode:" + String(counter2));
      } else if (currentState == QUANTITY || currentState == FREQUENCY) {
        currentState = IDLE;
        updateDisplay("Moisture  Level:" + String(moistPer) + "%");
      }
    }
  }

  lastButtonState2 = reading2;

  // --- DISPLAY UPDATES ---
  if (currentState == QUANTITY && (now - lastPrintTime >= 200) && buttonState == HIGH) {
    updateDisplay("Quantity", "Mode:" + String(counter));
    lastPrintTime = now;
  }

  if (currentState == FREQUENCY && (now - lastPrintTime >= 200) && buttonState2 == HIGH) {
    updateDisplay("Frequency", "Mode:" + String(counter2));
    lastPrintTime = now;
  }
  managePump();
}

// --- ENCODER INTERRUPTS ---
void shaft_moved() {
  unsigned long now = millis();
  if (currentState == QUANTITY && (now - lastRotationTime1 > rotationDelay1)) {
    if (digitalRead(4) == HIGH && counter < 2) {
      counter++;
      dir = "CW";
    } else if (digitalRead(4) == LOW && counter > 0) {
      counter--;
      dir = "CCW";
    }
    lastRotationTime1 = now;
  }
}

void shaft_moved2() {
  unsigned long now = millis();
  if (currentState == FREQUENCY && (now - lastRotationTime2 > rotationDelay2)) {
    if (digitalRead(8) == HIGH && counter2 < 2) {
      counter2++;
      dir2 = "CW";
    } else if (digitalRead(8) == LOW && counter2 > 0) {
      counter2--;
      dir2 = "CCW";
    }
    lastRotationTime2 = now;
    curthreshold = thresholds[counter2];
  }
}

// --- DISPLAY HELPER ---
void updateDisplay(String line1, String line2, String line3) {
  display.clearDisplay();
  display.setCursor(0, 0);
  display.println(line1);
  if (line2 != "") display.println(line2);
  if (line3 != "") display.println(line3);
  display.display();
}


void startPump(int duration) {
  if (!waterCycleActive) {
    digitalWrite(6, HIGH);
    pumpStartTime = millis();
    pumpDuration = duration;
    waterCycleActive = true;
    Serial.println("Pump started");
  }
}

void managePump() {
  if (waterCycleActive && millis() - pumpStartTime >= pumpDuration) {
    digitalWrite(6, LOW);
    waterCycleActive = false;
    Serial.println("Pump stopped");
  }
}
    
