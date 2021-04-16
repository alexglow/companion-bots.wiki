## Companion Bots
Robots that I'd class as "companion bots" – designed with a personality, intended to connect emotionally with their owner and maybe assist them. I'm working on options for a more robust wiki, but for now, here's a starting database!  
Check out the Virtual Maker Faire [talk](https://www.youtube.com/watch?v=E38KNz2tBS8) from May 2020, featuring Alex Glow, Odd Jayy, and Angela Sheehan!

### My bots (Alex Glow)

#### [Archimedes](https://www.hackster.io/glowascii/archimedes-the-ai-robot-owl-325ff5) (May 2018)
Archimedes was my first companion bot / familiar. I built him for Maker Faire 2018, because we had a Google AIY Vision kit and I wanted to do something cool with it.  
I used this project as a conversation starter around AI and privacy. He was capable of "detecting emotions", using some demo code from Google – without sending anything to the cloud. Useful reference points for:
* Approach to privacy: many people at DefCon love to perform for a camera in a cute owl robot!
* Tech: Raspberry Pi Zero + Arduino MKR1000 (based on the Google AIY Vision Kit)

#### [Archimedes 2](https://www.hackster.io/glowascii/archimedes-2-robot-owl-familiar-2348ef) (April 2019)
Archie 2 has a built-in Matrix Voice module. He was to be voice-controlled, providing an audio counterpart to Archie I.
See the Upgrades section! I perfected the harness and attachment system (using a modified shoulder brace). Useful reference points for:
* Zip-ties for bouncy wings (giving more motion without extra motors)
* GoPro shoulder-mount attachment system
* Tech: Raspberry Pi, MATRIX Voice

#### [F3NR1R](https://www.hackster.io/glowascii/f3nr1r-fennec-companion-ai-d71dca) (May 2020)
F3N is named after my family's erstwhile dog, who was named after the [Norse mythical dog](https://en.wikipedia.org/wiki/Fenrir). He's modeled after a fennec fox; hence the huge ears!  
I wanted to experiment with laser-cutting robot parts, instead of 3D printing, since that takes for-ev-errrrr. It worked out well! I included some recycling ethos: the first prototype was made out of cardboard. Then, I cut v2 out of 3mm thick felt, which works really nicely. Soft and holds its shape, but can be easily moved and springs back again. (This is mainly useful for the camera-holding part, which flaps up.) A cape is used to conceal his RasPi guts, while allowing ventilation. Useful reference points for:
* Tech: Raspberry Pi + Intel Neural Compute Stick 2 + Teensy

### Other folks' bots

#### [ASI series](https://www.hackster.io/Odd_Jayy) (Odd Jayy)
Jayy has made a ton of 'bots at this point, and his Asi series of wearable spider robots are an excellent frame of reference for:
* Various attachment systems
* Iteration on the same body design (Jayy is the master of iteration, building many versions of his bots!)
* Practicalities of building multi-legged shoulder bots
* Tech: Adafruit Trinket and more

#### [Nova](https://hackaday.io/project/169449-nova-a-companion-bot) (Angela Sheehan)
Angela is building a beautiful 'bot that drapes around the shoulders like a fur stole, with a fantastical dragon design. Check out her approach to:  
* Touch controls
* Hand-sculpted features

### [[Commercial bots]]

#### [Paro](https://www.verywellhealth.com/paro-the-therapeutic-robot-seal-1123855) (therapeutic seal)
This article is really interesting. 

#### [Tombot](https://www.kickstarter.com/projects/tombot/tombot-affordable-robotic-companion-animals-for-se) (realistic dog pet)

#### Furby
Often hacked and repurposed, the quintessential commercial pet/companion bot, with its own fake language!

### [[Experimental/Art bots]]
Bots by people I don't really know, with directed goals for their interactions, designed to make a point or inquire into social phenomena.

#### [Needybot](http://www.needybot.io/)
What if a robot needed your help? Turns out, people like helping it.

#### [BlabDroid](https://areben.com/project/blabdroid/)
People really like to open up and let their guard down around an AI in a cute shell. But where does that info go?

### [[Interesting research]]

#### [Robot Social Engineering](https://www.straithe.com/publications/) (Straithe / Brittany Postnikoff)
Exploiting the kinds of disinhibition that are also demonstrated with Archimedes and BlabDroid.

### [[Challenges and solutions]]

#### Mounting

**GoPro system:** Since Archie 2, Alex has been using the GoPro attachment system to mount her bots to things, including these parts:
* [Shoulder mounting plate](https://www.tinkercad.com/things/anaXMQmkesJ-companion-bot-shoulder-gopro-mount): A base plate for attaching a companion robot to your shoulder! I sewed elastic straps to an athletic shoulder brace, and these straps sit in the deep grooves on the base and hold it securely in place. It's very comfortable.
* [Servo bracket](https://www.tinkercad.com/things/lKn07sBJ4tU-archie2-gopro-servo-bracket): For a standard size servo, such as the Tower Pro MG996R. I used this as the base for Archie 2; you may even be able to get away without one of the GoPro screws, which I'll be adapting soon, but it might help for rock-solid stability.