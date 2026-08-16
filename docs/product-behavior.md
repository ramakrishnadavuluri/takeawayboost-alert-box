# Product Behavior

## Normal Operation

POWER ON
   ↓
ESP32 starts
   ↓
Connect to Wi-Fi
   ↓
Connect to TakeawayBoost
   ↓
Wait for order
   ↓
NEW ORDER
   ↓
LED + BUZZER
   ↓
Staff presses acknowledge button
   ↓
Stop alert
   ↓
Send acknowledgement
   ↓
Wait for next order

## Failure Cases to Investigate

### Wi-Fi loss
- What should the device do if Wi-Fi disappears?
- How often should it retry?
- How should staff know the device is offline?

### TakeawayBoost unavailable
- What should happen if Wi-Fi works but TakeawayBoost cannot be reached?

### Duplicate order
- What happens if the same order message arrives twice?
- How do we prevent two alerts for one order?

### Power loss
- What happens if power disappears during an active alert?
- What should happen after the device restarts?

### Button behavior
- What happens if the acknowledge button is held down?
- What happens if it is pressed repeatedly?

### Device restart
- After restart, how does the device determine its correct state?