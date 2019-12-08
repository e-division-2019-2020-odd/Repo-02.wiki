## SPRINT 1 BUILDING PHASE
### a) SUB SYSTEM NAME: 
BASE

### b) FABRICATION PLAN:
The base includes 4 wheels where 2 DC motors of 100rpm is connected to it. Chassis is used where the wheels are attached to it.

### c) INTERACTION ASPECT DETAILS:
|INPUT|SUBSYSTEM 2|
|--|--|
|Material|1|
|Data|0|
|Energy|1|

### Justification:

1.Material to load is given by user input system to loading and unloading system and no material is going to notification system.

2.No data is transferred to both the system.

3.Energy is required for both the subsystems.


### d) IMAGES OF SPRINT 1:


![sprint 1](https://user-images.githubusercontent.com/54524952/69962278-b0167a80-1533-11ea-8e0e-27a69337eb2c.jpeg)

### e) PROGRAM:

int revleft4 = 4;       //REVerse motion of Left motor
int fwdleft5 = 5;       //ForWarD motion of Left motor
int revright8 = 8;      //REVerse motion of Right motor
int fwdright9 = 9;      //ForWarD motion of Right motor
void setup()
{
  Serial.begin(9600);
  pinMode(revleft4, OUTPUT);      // set Motor pins as output
  pinMode(fwdleft5, OUTPUT);
  pinMode(revright8, OUTPUT);
  pinMode(fwdright9, OUTPUT);
}

void loop()
{
  char data= Serial.read();
    if (data=='1')
    {
    digitalWrite(fwdright9, HIGH);    // move forward
    digitalWrite(revright8, LOW);
    digitalWrite(fwdleft5, HIGH);                                
    digitalWrite(revleft4, LOW);
    delay(500);                                                      
    }
    else if (data=='2')
    {
    digitalWrite(fwdright9, LOW);      //movebackword        
    digitalWrite(revright8, HIGH);
    digitalWrite(fwdleft5, LOW);                                
    digitalWrite(revleft4, HIGH);
    delay(500);
    }
    else if (data=='4')
    {
    digitalWrite(fwdright9, LOW);      //moveright        
    digitalWrite(revright8,LOW);
    digitalWrite(fwdleft5, HIGH);                                
    digitalWrite(revleft4, LOW);
    delay(500);
    }
    else if (data=='3')
    {
    digitalWrite(fwdright9,HIGH);      //moveLEFT        
    digitalWrite(revright8,LOW);
    digitalWrite(fwdleft5,LOW);                                
    digitalWrite(revleft4,LOW);
    delay(500);
    }
    else if (data=='5')
    {
    digitalWrite(fwdright9, LOW);      //stop      
    digitalWrite(revright8, LOW);
    digitalWrite(fwdleft5, LOW);                                
    digitalWrite(revleft4, LOW);
    delay(500);
    }
}