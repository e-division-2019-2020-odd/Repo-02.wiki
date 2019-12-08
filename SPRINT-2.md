## SPRINT 2 BUILDING PHASE
### a) SUBSYSTEM NAME: 
FORKLIFT

### b) FABRICATION PLAN:
The fabrication plan includes aluminium hollow tube,aluminium square tube as the frame for the fork.The fork is fixed between the aluminium hollow tube.Pulley is fixed at the top and DC motor of 100 rpm is fixed at the bottom of the frame. GT2 belt is connected between the pulley and the motor so that there is movement of the fork.

### c) INTERACTION ASPECT DETAILS:
|INPUT|SUBSYSTEM|
|--|--|
|Material|0|
|Data|0|
|Energy|0|

### JUSTIFICATION:

1. No material is going to subsytem.

2. No data is given to user input subsystem.

3. No energy is sent to user input subsystem.


### d) IMAGES OF SPRINT 2:
![sprint 2](https://user-images.githubusercontent.com/54524952/69962566-4fd40880-1534-11ea-9708-5db5b1d1ee06.jpeg)


### e) PROGRAM:

int revleft4 = 4;       //REVerse motion of Left motor
int fwdleft5 = 5;       //ForWarD motion of Left motor
int revright8 = 8;      //REVerse motion of Right motor
int fwdright9 = 9;      //ForWarD motion of Right motor
int fwdright6 = 6;
int fwdright7 = 7;
void setup()
{
  Serial.begin(9600);
  pinMode(revleft4, OUTPUT);      // set Motor pins as output
  pinMode(fwdleft5, OUTPUT);
  pinMode(revright8, OUTPUT);
  pinMode(fwdright9, OUTPUT);
  pinMode(fwdright6, OUTPUT);
  pinMode(fwdright7, OUTPUT);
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
     else if (data=='6')
    {
    digitalWrite(fwdright6, HIGH);        
    digitalWrite(fwdright7, LOW);
    }
     else if (data=='7')
    {
    digitalWrite(fwdright6, LOW);        
    digitalWrite(fwdright7, HIGH);
    }
     else if (data=='8')
    {
    digitalWrite(fwdright6, LOW);        
    digitalWrite(fwdright7, LOW);
    }
}



