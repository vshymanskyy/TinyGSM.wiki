
## Arduino MKR GSM 1400

```cpp
#define SerialAT SerialGSM
...
void setup() {
  ...
  SerialAT.begin(115200);

  pinMode(GSM_DTR, OUTPUT);
  digitalWrite(GSM_DTR, LOW);
  delay(5);

  pinMode(GSM_RESETN, OUTPUT);
  digitalWrite(GSM_RESETN, HIGH);
  delay(100);
  digitalWrite(GSM_RESETN, LOW);
}
```

## Industruino

```cpp
// Select Serial1 or Serial depending on your module configuration
#define SerialAT Serial1
...
void setup() {
  ...
  SerialAT.begin(115200);

  // Turn on modem with 1 second pulse on D6
  pinMode(6, OUTPUT);
  digitalWrite(6, HIGH);
  delay(1000);
  digitalWrite(6, LOW);
}
```

## Hologram Dash

```cpp
#define SerialAT SerialSystem
...
void setup() {
  ...
  HologramCloud.enterPassthrough();
}
```
