## SPRINT 1 BUILDING PHASE
### a) SUB SYSTEM NAME: WHEELS

### b) FABRICATION PLAN:

### c) INTERACTION ASPECT DETAILS:

### d) PROGRAM:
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



### e) BUILT SUBSYSTEM IMAGE:


## SPRINT 1 TESTING PHASE:
### a) FUNCTIONALITY TEST REPORT:
### b) INTEGRATION TEST RESULTS:
### c) PERFORMANCE TEST RESULTS: