#include <Wire.h>
#include <LiquidCrystal_I2C.h>
#include <EEPROM.h>
// PIN DEFINITIONS
#define PIR_PIN       2
#define DOOR_PIN      3

#define BUZZER_PIN    4
#define GREEN_LED     5
#define RED_LED       6

#define RELAY_PIN     7

#define TRIG_PIN      8
#define ECHO_PIN      9

#define RESET_PIN     10

#define WATER_PIN     A0
// LCD
LiquidCrystal_I2C lcd(0x27, 16, 2);
// RELAY
#define RELAY_ON  HIGH
#define RELAY_OFF LOW
// WATER LEVEL
#define WATER_EMPTY       0
#define WATER_FULL        700
#define WATER_LOW_LIMIT   20
// DUSTBIN
#define BIN_HEIGHT            30
#define DUSTBIN_FULL_LIMIT    80
// USER COUNT
int userCount = 0;
// USER DETECTION
bool personInside = false;
bool doorOpened = false;
// SETUP
void setup()
{
  Serial.begin(9600);

  // Sensors
  pinMode(PIR_PIN, INPUT);
  pinMode(DOOR_PIN, INPUT_PULLUP);

  // Outputs
  pinMode(BUZZER_PIN, OUTPUT);
  pinMode(GREEN_LED, OUTPUT);
  pinMode(RED_LED, OUTPUT);
  pinMode(RELAY_PIN, OUTPUT);

  // Ultrasonic
  pinMode(TRIG_PIN, OUTPUT);
  pinMode(ECHO_PIN, INPUT);

  // Reset button
  pinMode(RESET_PIN, INPUT_PULLUP);

  // Initial states
  digitalWrite(RELAY_PIN, RELAY_OFF);
  digitalWrite(BUZZER_PIN, LOW);
  digitalWrite(GREEN_LED, LOW);
  digitalWrite(RED_LED, LOW);

  // LCD
  lcd.init();
  lcd.backlight();

  // Read saved user count
  EEPROM.get(0, userCount);

  // Safety check
  if (userCount < 0 || userCount > 20)
  {
    userCount = 0;
    EEPROM.put(0, userCount);
  }

  // Show only required LCD information
  showDisplay();

  Serial.println("SMART WASHROOM SYSTEM");
  Serial.print("USERS: ");
  Serial.println(userCount);
}
// MAIN LOOP
void loop()
{
  // RESET BUTTON
  if (digitalRead(RESET_PIN) == LOW)
  {
    delay(50);

    if (digitalRead(RESET_PIN) == LOW)
    {
      userCount = 0;

      EEPROM.put(0, userCount);

      Serial.println("USER COUNT RESET TO 0");

      // Update LCD
      showDisplay();

      // Wait for button release
      while (digitalRead(RESET_PIN) == LOW)
      {
        delay(10);
      }
    }
  }

  // PIR DETECTION
  if (digitalRead(PIR_PIN) == HIGH)
  {
    personInside = true;
  }
  // DOOR OPEN
  // LOW = OPEN
  if (personInside && digitalRead(DOOR_PIN) == LOW)
  {
    doorOpened = true;
  }
  // USER EXIT
  // Door closed + PIR LOW
  if (personInside &&
      doorOpened &&
      digitalRead(DOOR_PIN) == HIGH &&
      digitalRead(PIR_PIN) == LOW)
  {
    delay(500);

    // Increase user count
    if (userCount < 20)
    {
      userCount++;
    }

    // Save count in EEPROM
    EEPROM.put(0, userCount);

    Serial.print("USER COUNT: ");
    Serial.println(userCount);

    // Update LCD
    showDisplay();

    // Flush automatically
    automaticFlush();

    // Reset detection
    personInside = false;
    doorOpened = false;
  }
  // CHECK WATER + DUSTBIN
  int waterLevel = getWaterLevel();
  int dustbinLevel = getDustbinLevel();
  // MAINTENANCE ALERT
  if (waterLevel < WATER_LOW_LIMIT ||
      dustbinLevel >= DUSTBIN_FULL_LIMIT ||
      userCount >= 20)
  {
    digitalWrite(GREEN_LED, LOW);
    digitalWrite(RED_LED, HIGH);
    digitalWrite(BUZZER_PIN, HIGH);
  }
  else
  {
    digitalWrite(GREEN_LED, HIGH);
    digitalWrite(RED_LED, LOW);
    digitalWrite(BUZZER_PIN, LOW);
  }

  delay(50);
}
// LCD DISPLAY
void showDisplay()
{
  lcd.clear();

  lcd.setCursor(0, 0);
  lcd.print("SMART WASHROOM");

  lcd.setCursor(0, 1);
  lcd.print("USERS: ");

  if (userCount < 10)
  {
    lcd.print("0");
  }

  lcd.print(userCount);
}
// AUTOMATIC FLUSH
void automaticFlush()
{
  int waterLevel = getWaterLevel();

  Serial.print("Water Level: ");
  Serial.print(waterLevel);
  Serial.println("%");

  // Do not flush if water is low
  if (waterLevel < WATER_LOW_LIMIT)
  {
    Serial.println("Water low - Flush skipped");
    return;
  }

  Serial.println("Automatic flushing...");

  // Pump ON
  digitalWrite(RELAY_PIN, RELAY_ON);

  delay(3000);

  // Pump OFF
  digitalWrite(RELAY_PIN, RELAY_OFF);

  Serial.println("Flush completed");
}
// WATER LEVEL
int getWaterLevel()
{
  int rawValue = analogRead(WATER_PIN);

  int level = map(
    rawValue,
    WATER_EMPTY,
    WATER_FULL,
    0,
    100
  );

  level = constrain(level, 0, 100);

  return level;
}
// ULTRASONIC DISTANCE
long getDistance()
{
  digitalWrite(TRIG_PIN, LOW);
  delayMicroseconds(2);

  digitalWrite(TRIG_PIN, HIGH);
  delayMicroseconds(10);

  digitalWrite(TRIG_PIN, LOW);

  long duration = pulseIn(
    ECHO_PIN,
    HIGH,
    30000
  );

  if (duration == 0)
  {
    return BIN_HEIGHT;
  }

  long distance = duration * 0.0343 / 2;

  return distance;
}
// DUSTBIN LEVEL
int getDustbinLevel()
{
  long distance = getDistance();

  distance = constrain(
    distance,
    0,
    BIN_HEIGHT
  );

  int level =
    ((BIN_HEIGHT - distance) * 100)
    / BIN_HEIGHT;

  level = constrain(level, 0, 100);

  return level;
}
