//Syringe Pump Final Project- Circuit Surfers

#include <AccelStepper.h>

// Constructor for the stepper motor
AccelStepper stepper(AccelStepper::DRIVER, 9, 8);

// Constants and Variables

//Arduino Inputs
const int ledBlue = 2;
const int ledGreen = 3;
const int ledRed = 4;
const int backwardsPin = 5;
const int buttonPin = 6;
const int forwardsPin = 7;
const int limitSwitch = 10;

//Other
const int stepsPerRevolution = 200;
const float syringeDiameter10 = 12; //mm
const float syringeDiameter20 = 15.5; //mm
bool syringePumping = false;
bool yellow_light = false;
int buttonState = 0;
int forwardsState = 0;
int backwardsState = 0;
int lastButtonState = HIGH; // Assume the button starts unpressed
int lastLimitState = HIGH;

floatpi=3.14159;
unsignedlonglastDebounceTime=0;
unsignedlongdebounceDelay=50;//Debouncedelayinmilliseconds

//Variablestochange
floatflowRate=2.0;//mL/min
floatsyringeDiameter=syringeDiameter10;//mm

//Equationstocalculateflowratefrommotorsteprate
floatlinear_velocity=(flowRate*1000)/(60*pi*
sq(syringeDiameter/2));//changestomm/s
floatRevolution_per_second=(linear_velocity/2);//RPSgivena
linear_velocityinrev/sec
floatsteps_per_second=(Revolution_per_second*stepsPerRevolution);

voidsetup(){
pinMode(buttonPin,INPUT);
pinMode(limitSwitch,INPUT_PULLUP);
pinMode(backwardsPin,INPUT_PULLUP);
pinMode(forwardsPin,INPUT_PULLUP);
pinMode(ledRed,OUTPUT);
pinMode(ledGreen,OUTPUT);
pinMode(ledBlue,OUTPUT);

stepper.setMaxSpeed(2500);//stepspersecond
stepper.setAcceleration(400);//stepspersecond^2
stepper.setSpeed(steps_per_second);//stepspersecond
Serial.begin(9600);//initializeSerialMonitor
}

voidloop(){
//Readthebuttonstates(HIGHorLOW)
intbuttonReading=digitalRead(buttonPin);
intlimitSwitchState=digitalRead(limitSwitch);
intforwardReading=digitalRead(forwardsPin);
intbackwardReading=digitalRead(backwardsPin);

//Checkforachangeinthebuttonstate
if(buttonReading!=lastButtonState){
//includedebouncetimetooptimizeperformanceandresponsiveness
lastDebounceTime=millis();
}

if((millis()-lastDebounceTime)>debounceDelay){
if(buttonReading!=buttonState){
buttonState=buttonReading;

//Startbuttonacceleratessyringepumptocorrectstepspeed
andturnsongreenLED
if(buttonState==LOW){
//TogglethesyringePumpingstate
syringePumping=true;
forwardReading=HIGH;
backwardReading=HIGH;
stepper.setSpeed(steps_per_second);
stepper.runSpeed();
digitalWrite(ledRed,LOW);
digitalWrite(ledGreen,HIGH);
digitalWrite(ledBlue,LOW);
Serial.println("SyringePumping:ON");
Serial.println(steps_per_second);//Checksteppingspeedto
ensurecorrectfunctionality
}else{
//Setsyringepumpspeedtozerowhennotpumping
syringePumping=false;
stepper.setSpeed(0);

//TurnonyellowLED
analogWrite(ledRed,255);
analogWrite(ledGreen,100);
analogWrite(ledBlue,0);
Serial.println("SyringePumping:OFF");
}
}
}

lastButtonState=buttonReading;//resetthelastbuttonstatetothe
mostrecentreading

//LimitswitchstopssyringepumpandturnsonredLED
if(limitSwitchState==LOW){
syringePumping=false;
buttonReading=HIGH;
forwardReading=HIGH;
yellow_light=false;
stepper.setSpeed(0);
digitalWrite(ledRed,HIGH);
digitalWrite(ledGreen,LOW);
digitalWrite(ledBlue,LOW);
Serial.println("syringepumping:off");
}

//Backbuttonreversesdirectionofthemotion(clockwiseto
counterclockwise)whileitishelddownbyuser
if(backwardReading==LOW&&syringePumping==false){
stepper.setSpeed(-abs(steps_per_second*int(5)));
//Setnegativespeedforbackwarddirectionandincreasespeedfor
aquickreset
stepper.runSpeed();
digitalWrite(ledRed,LOW);
digitalWrite(ledGreen,HIGH);
digitalWrite(ledBlue,LOW);
Serial.println("SyringePumping:ON");
}

//Forwardbuttonmovesthecarriageforward(clockwise)whenhelddown
byuser
if(forwardReading==LOW&&syringePumping==false){
stepper.setSpeed(abs(steps_per_second));
//Setpositivespeedforforwarddirection
stepper.runSpeed();
digitalWrite(ledRed,LOW);
digitalWrite(ledGreen,HIGH);
digitalWrite(ledBlue,LOW);
Serial.println("Backward");
}

//Setastandardstatewhennobuttonispressed(nosyringePumpingand
LEDisyellow)
if(forwardReading==HIGH&&backwardReading==HIGH&&syringePumping
==false&&limitSwitchState==HIGH){
stepper.setSpeed(0);
yellow_light=true;
if(yellow_light=true){}

//TurnonyellowLED
analogWrite(ledRed,255);//Assumingthesearedigitalpins
analogWrite(ledGreen,100);
analogWrite(ledBlue,0);
 }

//Continuouslyrunthesteppermotorifpumping
if(syringePumping){
stepper.runSpeed();
Serial.println("syringepumping");
Serial.println(steps_per_second);
