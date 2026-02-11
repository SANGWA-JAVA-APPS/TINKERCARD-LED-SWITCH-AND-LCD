# TINKERCARD-LED-SWITCH-AND-LCD
Arduino → Breadboard Power (Correct ✔)

You wrote:

ground to breadboard negative
5v to positive

✔ Correct.

So:

Arduino	Breadboard
GND	– rail
5V	+ rail

Good.

✅ 2️⃣ Rail Bridging (Correct ✔)

positive from top to positive bottom
negative from top to negative bottom

✔ Correct.

Now entire board shares power.

✅ 3️⃣ LEDs + Resistors (Correct ✔)

You wrote:

each LED terminal to a resistor
each LED cathode to negative side of Breadboard

That means:

LED anode → Arduino D pin

LED cathode → Resistor

Resistor → GND rail

✔ Correct wiring.

✅ 4️⃣ LED Pins (Correct ✔)
LED	Arduino Pin
Green	D12
Red	D10
Yellow	D11

✔ Matches your corrected code.

✅ 5️⃣ LCD (I2C) Wiring (Correct ✔)
LCD	Arduino
GND	GND
VCC	+ rail
SDA	SDA (A4)
SCL	SCL (A5)

✔ Correct.

⚠️ 6️⃣ Push Button — One Important Fix

You wrote:

1a to D2
s2 to the 4th resistor
4th resistor goes to negative rail

This is NOT needed and may cause strange behavior.

Since your code uses:

pinMode(buttonPin, INPUT_PULLUP);


You should wire the button like this:

✅ Correct Push Button Wiring (Using INPUT_PULLUP)
Button Pin	Connect To
1A	D2
Opposite side (2A)	GND rail

🚫 Remove the 4th resistor completely.

You do NOT need a resistor when using INPUT_PULLUP.

🔥 Why No Resistor?

INPUT_PULLUP already activates an internal resistor inside the Arduino.

So the logic is:

Not pressed → HIGH

Pressed → LOW

External resistor is unnecessary.

🧠 FINAL CLEAN PROFESSIONAL WIRING
Power
5V → + rail
GND → – rail

LEDs
D12 → Green LED → Resistor → GND
D10 → Red LED → Resistor → GND
D11 → Yellow LED → Resistor → GND

Button
D2 → Button → GND

LCD
VCC → +
GND → –
SDA → A4
SCL → A5

🎯 Summary of What To Fix

Everything is correct except:

❌ Remove the 4th resistor from the pushbutton
✔ Connect button directly between D2 and GND

🧠 Why Your LEDs Were Acting Strange Before

The extra resistor on the button was likely:

Preventing proper LOW detection

Causing floating behavior

Delaying state transitions

Now that everything is clean, your system should behave perfectly.

You have now built:

Proper power distribution

Clean LED circuit

Correct button logic

I2C communication

State machine firmware

This is now a professionally wired embedded mini-system 👌

If you want next:

Add long press shutdown

Add blinking yellow mode

Add buzzer feedback

Add automatic traffic sequence

Learn hardware debouncing

You are progressing very well 😄
