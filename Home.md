#lys

## Program Concept

The program engine falls into three parts:

**Part 1: User input:** What's currently done in the `remote` module: Read user input from the IR remote (later we could also accept input from a UART or something) and break it down into _commands_ and _parameters_.

_Commands_ should be sent to a kind of state machine which acts upon them. Examples: "Fade", "Constant color", "Sound activated", "On", "Off", ...

_Parameters_ are stored for the state machine and mainly the step engine to read and use them. They mainly decide _how_ a program is executed, not _what_ happens. Examples: RGB/HSV for constant color command, fade speed for the fade command, sensitivity for the sound activated command, ...

**Part 2: (for lack of a better name) State machine:** A kind of interpreter that is triggered by user input or similar events, and acts upon them by braking them down into smaller units (let's call them mini commands) for the step engine to handle. Example: The user selects "fade", so the state machine selects the proper parameters (fade speed, type of fade, color table etc.) and passes them on to the step engine. In the current design this would be what is (supposed to be) done in the `program` module. It also should be able to use the current state of the step engine for whatever it's doing, e.g. start a fade at whatever color is currently being displayed.

...it can also use one-shot or periodic timers to do advanced stuff maybe?...

**Part 3: Step Engine:** Being run periodically from the timer, this handles the smallest steps in program execution, e.g. setting the next color value in a fade or stopping the fade where it's supposed to -- let's call this mechanism "micro commands" sent to the lowest-level module(s) (PWM). What it does depends on the mini commands sent from the state machine and the parameters set by the user.