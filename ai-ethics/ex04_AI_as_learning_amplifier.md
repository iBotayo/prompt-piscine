# Phase 1: Build Foundation

### simple scenario design (5–10 devices) with your justification.

i. Smart Door Lock: helps for satety
ii. Motion Sensor: gives conveniency
iii. Smart Light: also give convenience
iv. Smoke Detector: help in protection
v. Smart Thermostat: helps also to give convenience
vi. Home Hub: helps to connect devices for smooth communication

# Phase 2: Strategic AI use

### Test your understanding, explore edge cases with targeted questions, then validate.

##### Explore Edge Cases

    Smart Door Lock

        Power outage or dead battery → door cannot lock/unlock automatically.

        Network failure → remote unlocking fails.

        Malicious attack → security breach.

    Motion Sensor & Smart Light

        Motion not detected → lights stay off.

        Sensor triggered by pet → false activation.

        Multiple sensors conflicting → lights flicker.

    Smoke Detector

        Smoke from cooking → false alarm.

        Battery dies → no alert → safety failure.

        Network down → alert doesn’t reach hub → emergency notification fails.

    Smart Thermostat

        Sensor misreads temperature → heating/cooling incorrect.

        Automation conflicts with manual adjustment → user discomfort.

    Home Hub

        Hub crash → all automation stops.

        Hub hacked → privacy/security compromised.

        Hub firmware bug → devices behave unexpectedly.

##### Validate

i. Add manual override switches for door lock, lights, thermostat.

ii. Use battery monitoring and alerts for critical devices (smoke detector, door lock).

iii. Include redundant notifications for smoke detector (hub + mobile app).

iv. Consider failsafe mode: e.g., lights turn on at night if sensors fail.

v. Use secure encrypted communication to prevent hacking.

# Phase 3: Real Application

### Design a small smart-city network (1,000 IoT sensors, 50 traffic lights, 10 emergency vehicles). Decide protocols, justify choices, list failure points.

##### Network Design

- The city uses 1,000 IoT sensors to monitor traffic, air quality, noise, and water levels. 50 smart traffic lights adjust dynamically to optimize flow and give emergency vehicles priority. 10 emergency vehicles communicate with traffic lights via V2X (5G/DSRC) to create green-light corridors.
  Sensors send data to local edge gateways, which pre-process and forward information to a central cloud system for analytics, optimization, and long-term storage.

##### Protocols:

- Sensors → MQTT over TLS (lightweight, secure)

- Traffic lights → IPv6 over fiber (low latency, reliable)

- Emergency vehicles → V2X (real-time control)

- Gateways → HTTPS to cloud (secure data transfer)

##### Failure Points

- Sensor battery or interference → missing data

- Traffic light or gateway crash → automation stops

- Emergency signal delay → slower response

- AI bias → unfair traffic decisions

### Reflection

- % human judgment 70% and AI contribution 30%

- Could you defend decisions without AI? Yes.

- What will you still remember in 6 months? Absolutely most of it because i owned the solutions.
- Did AI make you sharper, or think for you? AI makes me sharper.
