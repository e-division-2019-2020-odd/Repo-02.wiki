## SPRINT 1 BUILDING PHASE
### a) SUB SYSTEM NAME: WHEELS

### b) FABRICATION PLAN:

### c) INTERACTION ASPECT DETAILS:

### d) PROGRAM:
void setup() {
  // put your setup code here, to run once:

  pinMode(11,OUTPUT);
  pinMode(12,OUTPUT);
  pinMode(6,OUTPUT);
  pinMode(7,OUTPUT);
  Serial.begin(9600);
}

void loop() {
   char x=Serial.read();
  if(x=='1')
  {
    digitalWrite(6,HIGH);
    digitalWrite(7,LOW);
    digitalWrite(11,HIGH);
    digitalWrite(12,LOW);
    delay(500);
  }
  else if(x=='2')
  {
    digitalWrite(6,LOW);
    digitalWrite(7,HIGH);
    digitalWrite(11,LOW);
    digitalWrite(12,HIGH);
    delay(500);
   
  }
  else if(x=='3')
  {
    digitalWrite(6,LOW);
    digitalWrite(7,LOW);
    digitalWrite(11,HIGH);
    digitalWrite(12,LOW);
    delay(500);
   
  }
  else if(x=='4')
  {
    digitalWrite(6,HIGH);
    digitalWrite(7,LOW);
    digitalWrite(11,LOW);
    digitalWrite(12,LOW);
    delay(500);
  }
  else
  {
    digitalWrite(6,LOW);
    digitalWrite(7,LOW);
    digitalWrite(11,LOW);
    digitalWrite(12,LOW);
    delay(500);  
  }
  }

### e) BUILT SUBSYSTEM IMAGE:


## SPRINT 1 TESTING PHASE:
### a) FUNCTIONALITY TEST REPORT:
### b) INTEGRATION TEST RESULTS:
### c) PERFORMANCE TEST RESULTS: