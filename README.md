# Happy New Year 2027 Project
Interactive end-of-year recap quiz with a New Year blessing for everyone who plays.

A Blessing from the Goat...

2026 is almost over, and 2027 is about to begin.
An interactive quiz for a year-end recap of 2026, and a New Year blessing for everyone who plays.

**▶ Play it here:** https://noon-afternoonrise.github.io/happy-new-year-2027-project/

![Cover](assets/og-image.jpg)

### About the project
Every year-end, people start posting recaps of their own year. That's where this project began:
an invitation to recap your 2026 by playing a short quiz, one quarter of the year at a time,
without making the recap feel hard to remember or write.

Beyond the recap, I wanted it to feel like sending a New Year greeting card, the kind that
comes with a warm wish as a gift before the new year starts.

### Experience
- Answer a question for each part of the year (early year → mid-year → second half → year-end)
- Pick what you're most grateful to yourself for in 2026
- Write a short message to your future self in 2027
- Get a card that records your journey through 2026, with a blessing from the goat
  (2027 is the Year of the Goat)
- Save your result card as an image and share the link with friends

### Design process
Designed in Figma. AI was used to help refine the content and logic, write the spec, and build the code.

### What I learned
- A screen design isn't a working product yet. Turning Figma frames into something people can actually use meant deciding what happens when someone taps, types, scrolls, waits, or makes a mistake.
- The more precisely I could describe things, the fewer rounds the code needed. Exact sizes, spacing, states and behavior meant the first build was usually close. Vague notes meant going back and forth.
- I had forgotten many interactions. When the screens felt finished, I hadn't thought through things like the keyboard opening, very long names, saving an image in different browsers, or what happens after pressing Back.
- Testing on real devices showed what mockups couldn't. Phones, in-app browsers (like LINE's) and system font settings behaved differently from my Figma frames, and I only saw the problems by playing it myself.
- Design for many screen sizes, and test on real phones early. At first I only had an index.html that I could check in a desktop browser, resizing the window and using inspect mode. It looked fine there. But on real phones, small screens, tall screens and large system font settings still broke things I thought I had covered.

### Credits
Designed and built by Noon, Natnicha Daengvirul
- Instagram : @at_noon (https://instagram.com/at_noon)
- LinkedIn : linkedin.com/in/natnicha-daengvirul-87609a125
