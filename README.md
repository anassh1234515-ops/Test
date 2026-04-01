// ===== MOTORPINNAR =====
int motorA1 = A1;
int motorA2 = A2;
int motorB1 = A3;
int motorB2 = A4;

// ===== IR-SENSOR =====
int irPin = A0;
int threshold = 370;  // svart > 370, vit < 370

// ===== ULTRALJUD =====
int trigPin = 3;
int echoPin = 2;

void setup() {
  pinMode(motorA1, OUTPUT);
  pinMode(motorA2, OUTPUT);
  pinMode(motorB1, OUTPUT);
  pinMode(motorB2, OUTPUT);

  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);

  Serial.begin(9600);
}

// ===== RÖRELSE =====

// Långsam framåt (stabil)
void forwardSlow() {
  digitalWrite(motorA1, LOW);
  digitalWrite(motorA2, HIGH);
  digitalWrite(motorB1, LOW);
  digitalWrite(motorB2, HIGH);
  delay(70);

  stopMotors();
  delay(30);
}

// Långsam bakåt (båda hjulen)
void backwardSlow() {
  digitalWrite(motorA1, HIGH);
  digitalWrite(motorA2, LOW);
  digitalWrite(motorB1, HIGH);
  digitalWrite(motorB2, LOW);
  delay(70);

  stopMotors();
  delay(30);
}

// Stopp
void stopMotors() {
  digitalWrite(motorA1, LOW);
  digitalWrite(motorA2, LOW);
  digitalWrite(motorB1, LOW);
  digitalWrite(motorB2, LOW);
}

// Mjuk vänsterkorrigering (kortare!)
void adjustLeft() {
  digitalWrite(motorA1, LOW);
  digitalWrite(motorA2, LOW);   // vänster stopp
  digitalWrite(motorB1, LOW);
  digitalWrite(motorB2, HIGH);  // höger fram
  delay(20);  // mindre = mjukare
}

// ===== ULTRALJUD =====
int getDistance() {
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);

  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);

  long duration = pulseIn(echoPin, HIGH);
  int distance = duration * 0.034 / 2;

  return distance;
}

// ===== LOOP =====
void loop() {

  int distance = getDistance();
  int irValue = analogRead(irPin);

  Serial.print("Dist: ");
  Serial.print(distance);
  Serial.print(" | IR: ");
  Serial.println(irValue);

  // 🚧 HINDER → STOPP + BACKA
  if (distance > 0 && distance < 15) {
    stopMotors();
    delay(200);

    backwardSlow();  // pulser bakåt
    return;
  }

  // 🛣️ LINJEFÖLJNING (SVART)
  if (irValue > threshold) {
    // svart linje → framåt
    forwardSlow();
  } 
  else {
    // vit → mjuk korrigering
    adjustLeft();
  }

  delay(15);
}
