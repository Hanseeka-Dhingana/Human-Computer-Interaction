### The PACT Framework 
PACT is a generic framework used by designers to analyze how to build better interactive systems. It is based on a single core principle: **"People use Technologies to undertake Activities in Contexts"**. It helps designers understand users, their tasks, the environment of use, and the technology involved so they can design more usable and effective interactive systems. By analyzing these four pillars, designers can create systems that actually work for the real world. 


### 1. People
This pillar focuses on the users themselves. Users are not all the same; they have  

physical differences (height, vision)   
psychological differences (spatial ability, language)  
Social Differences
- Different reasons/goals/motivations of system usage
- Time dependent
- Novice and expert users
- Discretionary users
- Homogeneous VS heterogeneous groups


* **Example:** Imagine designing a banking app. The "People" factor means you must account for a 20-year-old tech-savvy student who wants fast, complex features, as well as an 80-year-old user with poor eyesight who needs large text, high contrast, and a very simple layout.

So the app should include:
- Large text
- Simple menu
- Easy navigation
This helps both types of users.

#### A. What Fitts' Law Says
Fitts' Law is a simple but powerful rule: **The time it takes for a user to move to a target depends on the distance to the target and the size of the target**. Simply put, closer and bigger targets are faster and easier to click, while small and distant targets take more effort.    
* **Example:** Think of a car dashboard touchscreen. If the "Mute Radio" button is a tiny, half-inch square placed all the way on the far passenger side of the screen, the driver will struggle to tap it while driving (long distance, small size). A good design would place a massive "Mute" button directly on the steering wheel (zero distance, large size).

#### B. Mental Models
Mental models are how users *think* a system works in their head, which might be completely different from how the software actually works behind the scenes. Users build these models through experience, observation, and reading. However, user mental models are often incomplete, unstable, and unscientific. If the user's mental model doesn't match the designer's system, the user gets confused.   
* **Example:** Consider a home thermostat. Most people have a mental model that a thermostat works like a car's gas pedal—they think if they turn it up to 90 degrees, the house will heat up *faster*. In reality, the system model is just an "On/Off" switch that pumps air at the exact same speed until the target temperature is reached. Because their mental model is wrong, users end up wasting energy and making the house too hot!

##### The Designer vs. The User 
This explains that there are two totally different perspectives when it comes to any system:

* **The Designer’s Conception:** The designer knows everything about how the system works behind the scenes. However, if the system is massive and built by hundreds of different designers, the final product might end up looking a bit disjointed or different from the original vision.
* **The User’s Conception:** The user has no idea how the code works. They build their "mental model" strictly by looking at and playing with the **"System Image"** (the screen, the buttons, the interface).
* **The Goal:** The designer's job is to create a clear, logical, and consistent interface. If the interface makes sense, the user will easily develop an accurate mental model that matches what the designer intended.

###### The Quirks of Human Mental Models 
This explain six specific flaws in how human beings build mental models. Because our brains are not perfect computers, our mental models are:

1. **Incomplete:** Users rarely understand 100% of a system.
* *Example:* You might use Microsoft Word every day but only understand 10% of its features. Your mental model of it is incomplete, but it is enough to get your job done.

2. **Runnable, but with limited accuracy:** People can mentally "run" a simulation in their head to guess what will happen before they click a button, but they are often wrong.
* *Example:* You think, "If I click this 'X', it will just close the pop-up," but instead, it deletes your entire draft. Your mental simulation was inaccurate.

3. **Unstable:** People simply forget how things work over time.
* *Example:* You learned how to set the clock on your microwave a year ago, but when daylight saving time hits, you completely forget which buttons to press.

4. **No firm boundaries:** Users get confused and apply the rules of one device to a completely different device.
* *Example:* A toddler who is used to playing on an iPad will walk up to a regular TV screen and try to "swipe" it with their finger. The boundaries between the two devices are blurred in their mind.

5. **Unscientific / Superstitious:** Users invent fake rules or habits because they *think* it helps the system work better, even if it makes no logical sense.
* *Example:* Smashing the "A" button on a gaming controller extra hard because you think it will make your character jump higher, or clicking the "Refresh" button on a webpage 5 times rapidly to make it load faster.

6. **Parsimonious (Mentally Lazy):** Humans want to conserve their brain power. They are perfectly willing to do extra *physical* work if it means they can avoid doing extra *mental* work.
* *Example:* As your slide mentions, if a computer program freezes and throws a complicated error code, a user will not read the manual to fix it. Instead, they will just hold down the power button and restart the entire computer. It takes longer physically, but it requires zero mental effort!

### 2. Activities
This refers to what the user is actually trying to accomplish. When analyzing activities, you must look at the task's complexity, frequency, time pressure, and response time. For example, a system response time of more than 5 seconds makes users feel frustrated. It also looks at whether the task is safety-critical (where errors have serious consequences).

* **Example:** Compare buying a coffee on the Starbucks app versus filing business taxes on a government website.
* *The Coffee App Activity:* High frequency, high time pressure (you are standing in line), simple complexity. The interface must be lightning-fast.
* *The Tax Website Activity:* Low frequency (once a year), low time pressure (you sit down for hours), extreme complexity, and safety-critical (mistakes cost you money). The interface must prioritize clear explanations, error handling, and the ability to save progress.


### 3. Context
Activities don't happen in a vacuum; they happen in a specific environment. Context includes the physical environment (light, noise), the social context (social norms), and the organizational context (power and authority).

* **Example:** Let's analyze the context of a Voice-to-Text messaging app on a smartwatch.
* *Physical Context:* If the user is at a loud music concert, the app's microphone won't be able to hear them over the noise.
* *Social Context:* If the user is sitting in a perfectly quiet library, they won't use the app because talking out loud to their watch violates social norms.
* *Organizational Context:* If the user is a doctor in a hospital, they might be forbidden from using voice-to-text for patient records due to privacy rules.
- So designers must consider the real environment of users.

### 4. Technologies
This is the actual hardware and software used to complete the activity. It includes input methods (keyboards, touch screens, sensors, buttons) and output methods (screens, projectors, speakers).
Different technologies require different interface designs.

* **Example:** A company wants to build a digital map for a shopping mall.
* *Technology A (Smartphone App):* The input is multi-touch on a small glass screen, and the output is a tiny visual display.
* *Technology B (Virtual Reality Headset):* The input is eye-tracking and body movement sensors, and the output is a fully immersive 3D visual and audio environment.
Changing the technology completely changes how the user will perform the activity!