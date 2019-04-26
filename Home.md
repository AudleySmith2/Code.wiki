    /* Date: April 24, 2019
    Project Name: Bike Electrical Sytem
    Team Members: Lukas Banhidy, Jordan McKinney, Audley Smith, & Stephen Woolums 
    Description: This code is meant to allow an electric scooter to activate its headlight when the amibent light is low
    and show the battery charge using an LED, with the SOC showing on-screen. */


    const int photoresistor = A2;
    const int relay = 11;
    const int inputBattery = A4;
    const int red = 2;
    const int blue = 3;
    const int green = 4;



    void setup() {
    // put your setup code here, to run once:
  
    // initialize serial communication at 9600 bits per second:
    Serial.begin (9600);

    pinMode (12,OUTPUT);
    pinMode(11, OUTPUT);

    }

    void loop() {
    //  // put your main code here, to run repeatedly:

    float photoresistorVoltage = analogRead(photoresistor)*5.00/1024.00;
    float batteryCharge = analogRead(inputBattery)*5*6.06/1024.00;
    int percentDischarge  = -49.696*batteryCharge + 801.41;
    int percentRemaining = 100.00 - percentDischarge;
  
    Serial.print("Voltage after photoresistor =");
    Serial.print(photoresistorVoltage);  
    Serial.print("V\t");
    Serial.print("Charge on Battery =");
    Serial.print(batteryCharge);  
    Serial.print("V");
    Serial.print(";");
    Serial.print(percentRemaining);
    Serial.println("% remaining");
  
    digitalWrite(12,HIGH);
    if (percentRemaining > 75 && photoresistorVoltage < 1) {
    digitalWrite (green, HIGH);
    digitalWrite (red, LOW);
    digitalWrite (blue, LOW);
    digitalWrite (relay, HIGH);
    }
    else if (percentRemaining < 75 && percentRemaining > 25 && photoresistorVoltage < 1) {
    digitalWrite (blue, HIGH);
    digitalWrite (red, LOW);
    digitalWrite (green, LOW);
    digitalWrite (relay, HIGH);
    }
    else if (percentRemaining < 25 && photoresistorVoltage < 1) {
    digitalWrite (red, HIGH);
    digitalWrite (green, LOW);
    digitalWrite (blue, LOW);
    digitalWrite (relay, HIGH);
    }
    else if (percentRemaining > 75 && photoresistorVoltage > 1) {
    digitalWrite (green, HIGH);
    digitalWrite (red, LOW);
    digitalWrite (blue, LOW);
    digitalWrite (relay, LOW);
    }
    else if (percentRemaining < 75 && percentRemaining > 25 && photoresistorVoltage > 1) {
    digitalWrite (blue, HIGH);
    digitalWrite (red, LOW);
    digitalWrite (green, LOW);
    digitalWrite (relay, LOW);
    }
    else {
    digitalWrite (red, HIGH);
    digitalWrite (green, LOW);
    digitalWrite (blue, LOW);
    digitalWrite (relay, LOW);
    }

    delay(1000);
    }
