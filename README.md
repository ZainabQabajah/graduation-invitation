# دعوة تخرج · Graduation invitation

دعوة متحركة لمناقشة مشروع تخرّج زينب قباجة وأرام الشحاتيت وزينة شاور، هندسة أنظمة الحاسوب، جامعة بوليتكنك فلسطين.

An animated graduation invitation: a painted, swirling sky drawn on canvas, Arabic calligraphy, a countdown, and a small playable demo of **NeuroDrive**, our EEG-based brain-controlled car graduation project.

## Try NeuroDrive in the page
A head painted in the style of Van Gogh wears the electrodes and drives a drawing of our car. Use the buttons, or his face: tap the eyes to blink, hold to keep them closed, tap the forehead to raise the eyebrows. The commands follow the project's finite state machine (blinks are grouped in a 1.1 s window):

| Gesture | Command |
|---|---|
| 1 blink | Ignored (natural blink) |
| 2 blinks | Turn right |
| 3 blinks | Turn left |
| Long eye closure | Forward / stop |
| Eyebrow raise | Backward |

## Run it
It is one HTML file with no build step: open `index.html` in a browser.
