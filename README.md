# Alexa-Smart-Light-Control-System-ece

#include <Arduino.h>
#include <ESP8266WiFi.h>
#include <SinricPro.h>
#include <SinricProSwitch.h>

// ================= WIFI =================
#define WIFI_SSID     "YOUR_WIFI_NAME"
#define WIFI_PASSWORD "YOUR_WIFI_PASSWORD"

// ================= SINRIC PRO =================
#define APP_KEY       "YOUR_APP_KEY"
#define APP_SECRET    "YOUR_APP_SECRET"

// Device IDs from Sinric Pro
#define LIGHT_ID      "YOUR_LIGHT_DEVICE_ID"
#define FAN_ID        "YOUR_FAN_DEVICE_ID"

// ================= RELAY PINS =================
#define LIGHT_RELAY D1
#define FAN_RELAY   D2

// Relay state
bool lightState = false;
bool fanState = false;


// ---------- Light Control ----------
bool onLightPowerState(const String &deviceId, bool &state) {

  lightState = state;

  if (state) {
    digitalWrite(LIGHT_RELAY, LOW);
    Serial.println("Light ON");
  } else {
    digitalWrite(LIGHT_RELAY, HIGH);
    Serial.println("Light OFF");
  }

  return true;
}


// ---------- Fan Control ----------
bool onFanPowerState(const String &deviceId, bool &state) {

  fanState = state;

  if (state) {
    digitalWrite(FAN_RELAY, LOW);
    Serial.println("Fan ON");
  } else {
    digitalWrite(FAN_RELAY, HIGH);
    Serial.println("Fan OFF");
  }

  return true;
}


// ---------- WiFi ----------
void setupWiFi() {

  Serial.print("Connecting to WiFi");

  WiFi.begin(WIFI_SSID, WIFI_PASSWORD);

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println();
  Serial.println("WiFi Connected!");
  Serial.print("IP Address: ");
  Serial.println(WiFi.localIP());
}


// ---------- Sinric Pro ----------
void setupSinricPro() {

  // Light
  SinricProSwitch &light = SinricPro[LIGHT_ID];
  light.onPowerState(onLightPowerState);

  // Fan
  SinricProSwitch &fan = SinricPro[FAN_ID];
  fan.onPowerState(onFanPowerState);

  SinricPro.onConnected([]() {
    Serial.println("Connected to Sinric Pro");
  });

  SinricPro.onDisconnected([]() {
    Serial.println("Disconnected from Sinric Pro");
  });

  SinricPro.begin(APP_KEY, APP_SECRET);
}


// ---------- Setup ----------
void setup() {

  Serial.begin(115200);

  pinMode(LIGHT_RELAY, OUTPUT);
  pinMode(FAN_RELAY, OUTPUT);

  // Relay OFF initially
  digitalWrite(LIGHT_RELAY, HIGH);
  digitalWrite(FAN_RELAY, HIGH);

  setupWiFi();
  setupSinricPro();
}


// ---------- Loop ----------
void loop() {

  SinricPro.handle();

}
