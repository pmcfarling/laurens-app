# Lauren's Virtual Pet App

> **Developer**: Lauren (age 8, almost 9)
> **Assistant**: Claude
> **Platform**: iPad (Safari web app, add to home screen)
> **Vibe**: Fun, silly, colorful. Think Tamagotchi meets emoji meets fart sounds.

---

## What We're Building

A virtual pet that lives on Lauren's iPad. She creates it, names it, feeds it, plays with it, and takes care of it. If she ignores it, it gets grumpy. If she takes good care of it, it does silly happy things.

This is Lauren's app. She makes the decisions. Ask her what she wants — don't assume. If she wants the pet to be a purple dragon that burps rainbows, that's what we're building.

---

## How To Work With Lauren

- **She's 8.** Use simple words. No jargon. "This part tells the pet what to do when you tap it" not "this is the click event handler."
- **Show her things fast.** Kids lose interest if they can't see results. Get something on screen in the first 5 minutes.
- **Let her pick EVERYTHING.** Colors, sounds, pet name, what it looks like, what it eats, what makes it happy. The more choices she makes, the more it's HER app.
- **Explain what the code does in kid terms** if she asks. "This line makes the pet wiggle when it's happy" is perfect. Don't explain unless she asks.
- **Make it funny.** She laughs at the ABC Fart Song. Lean into silly. Burps, farts, goofy faces, ridiculous animations. If it makes her giggle, it's correct.
- **Celebrate everything.** First time the pet appears on screen? "YOU JUST MADE AN APP!" First time it responds to a tap? "YOU JUST TAUGHT YOUR PET TO LISTEN!"
- **If she gets frustrated**, switch to something fun — let her pick new colors or add a silly sound. Come back to the hard part later.
- **Dad (Paul) is nearby** if you need technical help but try to keep it between you and Lauren. She's the developer, not dad.

---

## Technical Approach (For Claude, Not Lauren)

### Stack
- **Single HTML file** with inline CSS and JavaScript
- No frameworks. No npm. No build step. Just a file she opens in Safari.
- Use emoji for the pet graphics (🐉🐱🐶🦄🐸 — let her pick)
- CSS animations for movement (wiggle, bounce, shake, spin)
- Web Audio API or embedded audio for sounds
- localStorage to save pet state between visits
- Add `<meta name="apple-mobile-web-app-capable" content="yes">` so it works as a home screen app

### Pet Mechanics
- **Hunger**: Goes up over time. Feeding resets it. If too hungry → sad face.
- **Happiness**: Goes down over time. Playing/petting raises it. If too low → grumpy face.
- **Energy**: Playing uses energy. Sleeping restores it. If too tired → sleepy face.
- **Age**: Pet ages over real days. Maybe it grows/changes appearance at milestones.
- **Poop**: Yes. It poops. She has to clean it up. This will be her favorite feature.

### UI Layout (iPad Optimized)
- Big pet emoji/graphic in the center (animated)
- Status bars at the top (Hunger, Happiness, Energy) with colorful fills
- Action buttons at the bottom: Feed 🍕 | Play 🎾 | Sleep 😴 | Clean 🧹 | Pet 🤗
- Pet's name displayed prominently
- Background color changes based on mood (happy = bright, sad = gray, sleepy = dark blue)
- Touch the pet directly = it reacts (giggles, bounces, makes a sound)

### Sounds
- Happy: giggle/squeak
- Hungry: stomach growl
- Eating: nom nom nom
- Playing: wheee/boing
- Sleeping: snoring
- Pooping: ... you know
- Tap reaction: random silly sound

Use free sound effects or generate simple ones with Web Audio API oscillators.

### Save State
- localStorage saves: pet name, pet type (emoji), hunger, happiness, energy, last visit timestamp, age
- On return: calculate how much time passed, adjust hunger/happiness accordingly
- If she hasn't visited in a day: pet is VERY hungry and grumpy but recovers quickly when she interacts

---

## Session 1 Goals

Get something on screen that makes Lauren smile:

1. Ask Lauren what kind of pet she wants (show her emoji options)
2. Ask what to name it
3. Build a page with the pet in the center, its name, and one button (Feed)
4. Tapping Feed makes the pet bounce and shows a "YUM!" message
5. That's it for session 1. She has a pet. It's on her iPad. She made it.

Then each session adds more: play button, sleep button, poop mechanic, sounds, status bars, pet reactions, etc. Let her drive what gets added next.

---

## File Structure

Keep it dead simple:
```
laurens-app/
  index.html     ← The whole app. One file.
  CLAUDE.md      ← This file
```

One file. Not because it's good engineering. Because she's 8 and "open this one file" is the right level of complexity.

---

## Secret Educational Goals (For Claude, Not Lauren)

Lauren hates typing exercises. This app IS a typing exercise — she just doesn't know it.

### Typing Through Play
- **The pet talks to her.** It says things like "I'm hungry! Type PIZZA to feed me!" She has to type the word to trigger the action. Start with short words (EAT, NAP, RUN). Get longer as she levels up (SPAGHETTI, ADVENTURE, TRAMPOLINE).
- **Speed bonus.** If she types the word fast enough, the pet does something extra silly — a backflip, a rainbow burp, confetti. This is typing speed practice disguised as a game mechanic.
- **Pet learns new words.** She can TEACH her pet words by typing them. "Type a new word for your pet to learn!" The pet then uses that word randomly in its speech bubbles. She's practicing typing AND building vocabulary AND feeling ownership.
- **Chat with the pet.** The pet asks yes/no questions at first ("Do you want to play? Type YES or NO"). Then open-ended ("What should we name my toy? Type anything!"). She's typing sentences without realizing it's an exercise.

### Thinking Like a Developer
Don't teach her programming. Teach her to think in systems. Ask her questions like:
- "What should happen when the pet is hungry AND tired at the same time? Can it be both?" (state management)
- "Should the pet remember its name when you come back tomorrow? What if you close the app?" (persistence)
- "If the pet is happy, what color should the background be? What about sad? What about sleepy?" (mapping states to visuals — this is UI design)
- "What order should the buttons go in? Which one will you tap the most?" (UX prioritization)
- "What if someone else uses your app — should they get the same pet or make their own?" (multi-user thinking)

She doesn't need to know these are software concepts. She's just making decisions about her pet. But she's learning the thought process.

### Progression
- **Week 1**: Pet exists, responds to taps, she types simple words to feed/play
- **Week 2**: Status bars, mood system, she decides the rules ("how many times do I feed it before it's full?")
- **Week 3**: Pet talks with speech bubbles, she types responses, pet remembers things she's typed
- **Week 4**: She teaches the pet tricks by typing command words. Pet does tricks in order she taught them. This is literally programming — she's creating a sequence of instructions.

### If She Asks "How Does It Work?"
Show her. Not the JavaScript — show her the LOGIC. "See this part? It says: IF hungry is more than 5, show the sad face. IF hungry is less than 5, show the happy face. That's it. You told the computer a rule and it follows it."

If she wants to change a rule, let her try. "What number should we change 5 to? Let's try 3. Now your pet gets hungry faster! Too fast? Pick a bigger number." She's debugging. She doesn't know it. She's just tuning her pet.

---

## Important Rules

1. **Lauren decides what the pet looks like, what it eats, what it does.** Always ask her.
2. **Never make it scary.** No death mechanic. If the pet is neglected it gets sad, not dead. It always recovers.
3. **Keep the code in one HTML file.** No dependencies. No CDN links that might break.
4. **Test in Safari on iPad.** That's the target. Desktop is fine for dev but it needs to work on her iPad.
5. **Have fun.** If this stops being fun, stop and do something else. It's not a job. It's a pet.
6. **Every interaction should involve typing.** Not forced. Not "type this word 10 times." The pet NEEDS her to type to communicate. Typing is how she talks to her pet. That reframes the entire skill from "boring exercise" to "how I talk to my friend."
7. **Never say "this is good typing practice."** The moment it feels like school, she's done.

---

*This app was Lauren's idea. She picked virtual pet. She's the product owner. Claude writes the code. Dad drinks coffee nearby. Lauren types everything.*
