# Day 02 — Embedded Systems Fundamentals

## Date

2026-08-17

## Today's Objective

Today my main objective was to understand what actually happens inside a microcontroller.

I wanted to understand how a physical input can reach the MCU, how the CPU makes a decision using the firmware, and how the MCU can finally control a physical output.

I did not want to just learn ESP32 functions or copy Arduino code.

I wanted to understand what is happening underneath.

---

## What I Learned

### 1. Microcontroller

My understanding now is that a microcontroller is like a small computer designed mainly to control and communicate with physical devices.

It contains things such as:

* CPU
* RAM
* Flash
* GPIO
* timers
* communication peripherals

A microcontroller does not need a normal operating system like Windows to run our application.

We can program firmware into it, and once it is powered, it can execute that firmware by itself.

For example:

Door sensor
→ electrical input changes
→ MCU detects it
→ firmware makes a decision
→ buzzer turns on

---

### 2. CPU, Flash and RAM

#### CPU

The CPU executes the instructions of the firmware.

When the MCU is powered, the CPU starts executing the program stored in Flash.

The CPU does not wait for the button to be pressed before it starts working.

It is already running the firmware.

#### Flash

Flash stores the firmware even when power is removed.

Firmware instructions
→ stored in Flash
→ CPU executes them when MCU runs

#### RAM

RAM is temporary working memory.

Examples:

* current LED state
* button state
* temporary counters
* timer information
* current runtime variables

RAM loses its information when power is removed.

If some information must survive a restart, we need persistent or non-volatile storage instead of only RAM.

---

### 3. Clock

The clock gives timing to the MCU.

A higher clock frequency gives the CPU more clock cycles per second and generally allows it to perform more work.

I first thought a faster clock may consume less power, but I corrected that understanding.

Generally:

Higher clock
→ more switching
→ more processing capability
→ usually more power consumption

So maximum speed is not always necessary.

The required speed depends on the workload of the product.

---

### 4. GPIO

GPIO means General-Purpose Input/Output.

GPIO is one of the main ways the MCU interacts with the physical world.

For example:

Button
→ GPIO input
→ CPU/firmware
→ GPIO output
→ LED

A very important correction I learned today is that a digital GPIO normally does not measure the resistance value.

It detects a voltage level and interprets it as:

* HIGH
* LOW

For our pull-down button example:

Button released
→ GPIO LOW

Button pressed
→ GPIO HIGH

Then firmware can make the LED output HIGH or LOW.

---

### 5. Floating Input and Pull-Down Resistor

If a GPIO input is not connected to a definite HIGH or LOW level, it may float.

A floating input can behave unpredictably.

A pull-down resistor gives the GPIO a known LOW state when the button is not pressed.

Our example:

3.3 V
→ Button
→ GPIO
→ Pull-down resistor
→ Ground

Button released:

GPIO = LOW

Button pressed:

GPIO = HIGH

The resistor prevents the input from floating.

---

### 6. Registers and Peripherals

I learned that the CPU does not directly perform every electrical operation itself.

The MCU contains hardware peripherals.

Examples:

* GPIO
* Timer
* UART
* ADC

Registers are software-accessible locations used to control or read these hardware peripherals.

The conceptual chain is:

My C/C++ code
→ driver/API
→ register
→ peripheral hardware
→ electrical signal
→ physical device

This helped me understand that functions such as GPIO read/write are not magic.

Underneath them, hardware registers and peripherals are actually doing the work.

---

### 7. Polling vs Interrupts

#### Polling

With polling, the CPU repeatedly checks the input.

Example:

Check button 1
Check button 2
Check network
Check timer
Repeat

For a small number of slow human buttons, polling can be simple and completely suitable.

#### Interrupt

With an interrupt, we configure hardware so that a particular event can request CPU attention.

Example:

CPU doing normal work
→ GPIO event happens
→ interrupt request
→ CPU temporarily handles it
→ CPU returns to normal work

I initially thought every GPIO change automatically creates an interrupt.

I corrected that.

A GPIO interrupt only happens when we configure the GPIO to generate that interrupt.

I also learned that interrupts are not automatically better than polling.

We choose based on the requirement.

---

### 8. Button Bounce and Debouncing

A mechanical button may not produce one perfect electrical transition.

One physical press may briefly appear like:

LOW
HIGH
LOW
HIGH
HIGH

If firmware counts every transition, one button press could be counted multiple times.

Software debounce can solve this by remembering when the first valid press occurred and ignoring very fast repeated transitions until the signal becomes stable.

This showed me that physical hardware is not always perfectly clean, and firmware sometimes needs to interpret the electrical signal.

---

### 9. State vs Event

This was an important concept for me.

A state tells me what is true right now.

Examples:

button_state = HIGH
LED = ON
Wi-Fi = connected

An event tells me what just happened.

Examples:

BUTTON_PRESSED
ORDER_RECEIVED
WIFI_DISCONNECTED
TIMER_EXPIRED

Example:

LOW → HIGH

can be interpreted as a button press event.

If the worker keeps holding the button for five seconds, that is not thousands of new button events.

It is:

one BUTTON_PRESSED event
→ followed by button remaining in HIGH state

I also learned:

LOW → HIGH = rising edge

HIGH → LOW = falling edge

---

### 10. Timers

Timers are important because the MCU often needs to perform actions after a certain amount of time without stopping all other work.

Example:

New order arrives
→ LED ON
→ remember 10-second timer
→ continue checking button/network
→ if timer expires and order is still pending
→ buzzer ON

This is much better than blocking the MCU for 10 seconds.

---

### 11. Blocking vs Non-blocking

A blocking operation stops the normal program flow until that operation finishes.

Example:

Check button
→ update LED
→ network function gets stuck for 10 seconds
→ button is not checked during those 10 seconds

If a worker presses the button for only half a second during this blocked period, the firmware can completely miss the event.

Non-blocking programming allows the MCU to continue doing other work.

Example:

LED ON
→ record start time
→ continue checking button/network/timers
→ later check whether 10 seconds have passed

One of my important lessons today was:

A fast CPU does not automatically make a system responsive.

Firmware architecture also matters.

---

### 12. Input → Processing → Output

This became my main embedded-system mental model.

For a temperature-controlled fan:

Input:

temperature value from sensor

Processing:

compare temperature against required threshold

Output:

turn fan ON or OFF

For the button experiment:

Button
→ GPIO input
→ CPU/firmware decision
→ GPIO output
→ LED

---

### 13. Fault Isolation

This was another important engineering lesson.

If the LED does not work, I should not immediately change everything.

I should check the system stage by stage.

Power
→ Input
→ Processing
→ Output GPIO
→ Physical LED circuit

For example:

If button input correctly changes LOW → HIGH, then the button side is already proven.

If the LED output GPIO still does not change, I should investigate the firmware/output configuration next.

If:

Button input = correct
Firmware decision = correct
Output GPIO = HIGH
LED still OFF

then I should investigate:

* LED polarity
* resistor
* wiring
* ground
* LED itself

The important lesson is:

Once a stage is proven to work, do not keep randomly changing it unless new evidence points back to it.

---

### 14. Multiple Events and Queues

I learned that:

```text
order_pending = true
```

can be enough for one simple order.

But once multiple orders arrive, one Boolean is not enough.

We need to know:

* which order
* which arrived first
* when it arrived
* whether it is acknowledged
* whether it is overdue

So multiple orders may need separate records and a queue or collection.

Example:

Order #127
received time
acknowledged status
overdue status

Order #128
received time
acknowledged status
overdue status

This showed me why data structures become important when systems become more complex.

---

### 15. ADC

ADC means Analog-to-Digital Converter.

A digital GPIO mainly gives:

HIGH or LOW

But an analog signal may contain a range of voltages.

Example:

0 V
1.5 V
3.0 V

The CPU works with digital numbers, so an ADC converts the analog voltage into a digital value that firmware can use.

Analog voltage
→ ADC
→ digital number
→ CPU/firmware

---

### 16. ADC Resolution

I learned that higher ADC resolution means the same voltage range is divided into more steps.

For example:

8-bit ADC
→ 256 levels

12-bit ADC
→ 4096 levels

With the same 0–3.3 V range, the 12-bit ADC has smaller voltage steps.

That allows it to represent smaller voltage differences.

But I also learned:

Resolution is not the same as accuracy.

A high-resolution ADC can still give poor measurements because of:

* noise
* sensor error
* wiring
* reference voltage
* calibration
* circuit design

So the product requirement decides how much measurement capability is actually needed.

---

### 17. PWM

PWM means Pulse Width Modulation.

The GPIO still switches only between HIGH and LOW.

PWM changes how long the signal stays HIGH compared with LOW.

I learned three important terms.

#### Frequency

How many complete PWM cycles happen every second.

#### Period

How long one complete cycle takes.

Frequency and period are related:

```text
f = 1 / T
```

#### Duty Cycle

The percentage of each cycle that the GPIO remains HIGH.

Example:

30% duty cycle with a 10 ms period:

HIGH = 3 ms
LOW = 7 ms

I understood that an 80% duty cycle keeps the GPIO HIGH longer than a 20% duty cycle.

For an LED, this usually makes the 80% duty-cycle case appear brighter.

The GPIO is not producing 80% of 3.3 V.

It is rapidly switching between approximately:

HIGH
and
LOW

and spending 80% of the cycle HIGH.

---

### 18. PWM Using Timer Hardware

I learned that the CPU does not need to manually do:

HIGH
wait
LOW
wait
HIGH
wait

forever.

A timer/PWM peripheral can be configured and then hardware can generate the waveform.

Conceptually:

CPU
→ configure timer
→ configure period
→ configure compare value
→ start PWM

Then:

Timer hardware
→ counts
→ generates compare event
→ changes GPIO waveform

This allows the CPU to continue doing other work.

I also started learning about PWM counters and compare values.

Example:

Counter = 0 to 999

That gives 1000 counts.

For 70% duty cycle:

700 counts should be HIGH
300 counts should be LOW

So:

0–699 = HIGH
700–999 = LOW

I also learned that exact compare-register behavior can depend on the MCU documentation, so I should not assume whether the register needs 699 or 700 without checking the datasheet or reference manual.

---

## My Mental Model

My current understanding of an embedded system is:

Physical world
→ electrical signal
→ peripheral
→ register/state
→ CPU executes firmware
→ decision
→ state/output change
→ peripheral
→ electrical signal
→ physical world

Example:

Person presses button
→ circuit voltage changes
→ GPIO detects HIGH
→ firmware reads GPIO
→ CPU makes decision
→ GPIO output becomes HIGH
→ current flows through LED circuit
→ LED turns ON

---

## Experiment #001 — Designed, Not Built

We do not have hardware yet.

The hardware gate is still closed.

The first future experiment we designed is:

Button
→ MCU
→ LED

### Objective

Understand how an MCU reads a physical button through a GPIO input and controls an LED through a GPIO output.

Also understand how a pull-down resistor prevents the input from floating.

### Expected Behaviour

Button released:

Input GPIO = LOW
Output GPIO = LOW
LED = OFF

Button pressed:

Input GPIO = HIGH
Output GPIO = HIGH
LED = ON

### Debugging Approach

If the experiment fails, I should not randomly change everything.

Check:

1. Is the MCU powered?
2. Are the correct GPIO pins being used?
3. Does the input change LOW/HIGH correctly?
4. Is firmware making the correct decision?
5. Does the output GPIO change?
6. Is the LED circuit wired correctly?

---

## What I Still Don't Fully Understand

I still need deeper understanding of:

* how CPU instructions are actually executed internally
* exact MCU register architecture
* how interrupts are implemented inside the processor
* timer hardware in detail
* timer prescalers
* PWM frequency vs PWM resolution trade-off
* exact GPIO electrical limits
* how ADC hardware works internally
* how real sensors connect to ADCs
* when to choose polling vs interrupts in larger systems
* how state machines are properly designed
* how multiple tasks are handled without blocking
* how an RTOS eventually changes this architecture

I do not want to jump into these randomly.

I want to continue them step by step.

---

## Engineering Connection

### Restaurant Product

Today's concepts can eventually appear in the restaurant system through:

* buttons
* LEDs
* buzzers
* timers
* sensors
* device states
* order events
* networking events
* equipment control
* persistent state
* queues
* fault recovery

For example:

ORDER_RECEIVED event
→ order state changes
→ LED ON
→ timer starts
→ if not acknowledged
→ buzzer ON

Later many orders will require separate identity, timing and queue management.

### Translator Product

The same embedded foundations will also transfer to the translator product.

It may eventually require:

* buttons
* microphones
* audio peripherals
* timers
* networking
* state handling
* interrupts
* buffering
* memory management
* Edge AI

So the products may be different, but the embedded-system foundations are reusable.

---

## Today's Biggest Lessons

My biggest lessons today were:

1. Software does not directly control physical hardware magically.

There is a complete path:

firmware
→ CPU/register/peripheral
→ electrical signal
→ physical hardware

2. GPIO digital input detects voltage levels, not resistor values.

This was something I misunderstood first and corrected today.

3. A fast CPU does not automatically mean a responsive system.

Blocking firmware can still make a fast MCU behave badly.

4. Interrupts are not automatically better than polling.

The architecture should be selected based on the requirement.

5. Do not debug everything at once.

Verify each stage and isolate the fault.

6. Events and states are different.

An event is something that happened.

A state describes the current condition of the system.

7. Hardware peripherals allow the CPU to delegate specialized work.

For example, timer hardware can generate PWM while the CPU performs other work.

---

## Practical Work Today

No physical hardware experiment was performed.

This was intentional because the hardware gate is still closed.

Today's practical work was:

* designing Experiment #001 on paper
* reasoning about Button → GPIO → CPU → GPIO → LED
* designing expected HIGH/LOW behavior
* planning fault-isolation steps
* reasoning through timers and non-blocking behavior
* working through PWM duty-cycle calculations

---

