This Moisture Sensor can be used to detect the moisture of soil or your pet plant's water level, let the plants in your garden reach out for human help. It is connected to Analog I/O port.

![](https://www.elecrow.com/wiki/images/thumb/a/a1/Crowtail-_Moisture_Sensor.JPG/400px-Crowtail-_Moisture_Sensor.JPG)

Feature:

Soil moisture sensor based on soil resistivity measurement.

Easy to use.

2.0cmx8.0cm grove module.

Specification:

Item	Min	Typical	Max	Unit

Voltage	3.3	/	5	V

Current	0	~	35	mA

Sensor in dry soil	0	~	300	/

Sensor in humid soil	300	~	500	/

Sensor in water	500	~	750	/

Usage:

The following sketch demonstrates a simple application of sensing the moisture of the soil.

1.Connect this module to one of analog port A0 of Crowtail - base shield with the 3 pin crowtail cable, and then insert into the soil or place it anywhere you want.

2.Plug Crowtail - Base shield into the Arduino/Crowduino and connect Arduino to PC via a USB cable.

3. The hardware installation as shown below:

![](https://www.elecrow.com/wiki/images/thumb/0/0c/Mositure.jpg/600px-Mositure.jpg)

![](https://www.elecrow.com/wiki/images/thumb/f/f6/Mositure1.jpg/600px-Mositure1.jpg)

4.Copy and paste code below to a new Arduino sketch.

int sensorPin = A0;    // select the input pin for the moisture Sensor
int sensorValue = 0;  // variable to store the value coming from the sensor

void setup() {
 // declare the ledPin as an OUTPUT:
  Serial.begin(9600);  
}

void loop() {
 // read the value from the sensor:
 sensorValue = analogRead(sensorPin);    
 delay(1000);          
 Serial.print("sensor = " );                       
 Serial.println(sensorValue);                   
}

5. The Redult in different condition after open the serial monitor:

![](https://www.elecrow.com/wiki/images/6/6d/Mositureresult1.jpg)

![](https://www.elecrow.com/wiki/images/5/53/Mositureresult2.jpg)

![](https://www.elecrow.com/wiki/images/2/2b/Mositureresult3.jpg)

![](https://www.elecrow.com/wiki/images/e/e3/Mositureresult4.jpg)


