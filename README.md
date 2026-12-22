# Drip-clog-detection-system
The Drip Line Clog Detection System is a smart irrigation solution that detects blockages in drip pipes using sensors. It monitors water flow and alerts farmers when clogging occurs. This helps reduce water wastage, save time, improve irrigation efficiency, and support sustainable agriculture.

#define FLOW_SENSOR 2
#define BUZZER 8
#define LED 13

volatile int pulseCount = 0;

void countPulses()
{
  pulseCount++;
}

void setup()
{
  Serial.begin(9600);

  pinMode(FLOW_SENSOR, INPUT_PULLUP);
  pinMode(BUZZER, OUTPUT);
  pinMode(LED, OUTPUT);

  attachInterrupt(digitalPinToInterrupt(FLOW_SENSOR),
                  countPulses, FALLING);
}

void loop()
{
  pulseCount = 0;

  interrupts();
  delay(1000);
  noInterrupts();

  int flow = pulseCount;

  Serial.print("Water Flow Pulses: ");
  Serial.println(flow);

  if (flow < 5)
  {
    Serial.println("WARNING: Possible Drip Line Clog!");

    digitalWrite(BUZZER, HIGH);
    digitalWrite(LED, HIGH);
  }
  else
  {
    Serial.println("Normal Water Flow");

    digitalWrite(BUZZER, LOW);
    digitalWrite(LED, LOW);
  }

  delay(1000);
}
