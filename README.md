# The ABORT button on Apollo 14, and a way around it with 45 keys

This folder belongs to the video
["How Apollo 14 Lied to Its Computer and Landed on the Moon"](https://youtu.be/Kjrhces1bz4).
At 10:33 we ask: could we do better? Here's what we'd have typed, why it works, and why we'd still take theirs.

**In our simulator, with the button acting up at random: theirs lands 1,000 times out of 1,000, ours 984 times.**

You don't have to be a programmer for the first half. The second half has the lines of the original program.

- [What was wrong](#what-was-wrong)
- [Their way: four lines, 61 keys](#their-way-four-lines-61-keys)
- [Our way: three lines, 45 keys](#our-way-three-lines-45-keys)
- [Why it works, step by step](#why-it-works-step-by-step)
- [The original lines](#the-original-lines)
- [Side by side](#side-by-side)
- [What speaks against ours](#what-speaks-against-ours)
- [Two more ideas](#two-more-ideas)
- [What we don't know](#what-we-dont-know)
- [Try it yourself](#try-it-yourself)
- [Sources and thanks](#sources-and-thanks)

## What was wrong

On February 5, 1971, less than four hours before the landing, the ABORT button of the lunar lander Antares began to send its signal
without anybody touching it, most likely because of a sliver of metal inside.
Before the landing starts, the computer doesn't care. But from the moment the engine lights, it looks at the button four times a second,
and one look is enough: it calls the landing off and flies back up.
And the program itself couldn't be changed anymore, because it was woven out of copper wire.

## Their way: four lines, 61 keys

What the crew could change was a small part of the memory, the scratch pad, where the program keeps its numbers.
You type a place, then a new number. V, N and E are the keys VERB, NOUN and ENTER.
This kind of entry only takes the digits 0 to 7, so 71 is written as 107, and 63 as 77.

| | When | What they typed | Keys | What it does |
|---|---|---|---|---|
| 1 | four minutes before the engine lights | `V21 N1 E 1010 E 107 E` | 15 | The lie. Place 1010 holds the number of the running program. 63 is the landing. 71 is the one that calls it off, and a computer that's already going home doesn't look at the button. |
| | 26 seconds after it lights | throttle up, by hand | | The computer won't do it. It wants to see a 63 there. |
| 2 | right after that | `V25 N7 E 101 E 200 E 1 E` | 16 | "The engine is at full power, you may steer now." |
| 3 | then | `V25 N7 E 105 E 400 E 0 E` | 16 | "Don't listen to the ABORT buttons." Typed earlier, it wouldn't last: when the engine lights, the program switches the listening back on. |
| 4 | then | `V21 N1 E 1010 E 77 E` | 14 | Takes back the lie. |
| | then | throttle back, by hand | | Now the computer has the engine. |

It was Don Eyles's idea, at MIT. He'd written the part of the program that watches the button.

## Our way: three lines, 45 keys

| | When | What you type | Keys | What it does |
|---|---|---|---|---|
| 1 | begin it 34 to 18 seconds before the engine lights | `V21 N1 E 1055 E 77777 E` | 17 | Stops the small job that looks at the button, and nobody starts it again. |
| 2 | after the engine lights, no hurry | `V25 N7 E 105 E 400 E 0 E` | 16 | Their line 3: "Don't listen to the ABORT buttons." |
| 3 | after line 2, never before it | `V21 N1 E 754 E 0 E` | 12 | Lets the small job start again. It doesn't look at the button anymore, but the needles on the panel need it. |

Nobody touches the throttle. The computer opens it by itself after 26 seconds, and steers.

## Why it works, step by step

**1. One small job looks at the button.** The computer does many things in turns, and each one is a small job on a list.
One of them looks at the ABORT button. The same job moves the needles for height and speed.

**2. It counts down from 7.** Every two seconds, the program starts this job and writes a 7 into place 1055.
The job looks at the button, takes one off the number, and puts itself back on the list, a quarter of a second later.
7, 6, 5, 4, 3, 2, 1, 0: that's eight looks in two seconds. At 0 it stops. Then the next two seconds begin, and somebody writes a 7 again.

**3. There's a note that says "I'm running".** It's in place 754. When the job is started, the note gets a number.
On the last look, at 0, the job wipes it. Why a note? So that nobody starts the job a second time while it's still running.
Every two seconds, the program reads the note first. Empty: start the job. Not empty: leave it alone.

**4. This computer has two zeros.** To turn a number into its negative, it flips every bit. Do that with zero, and you get
minus zero: fifteen ones, which is 77777 in this way of writing. For most purposes, it's still nothing.
But the instruction that takes one off and checks for zero knows four cases: more than zero, zero, less than zero, and minus zero.
It goes on at a different line for each of them. And in a countdown from 7, minus zero never comes up.

**5. So we write a minus zero into the countdown.** The job sees neither a 5 nor a 0. It lands on the fourth line, and that one
is right in the middle of wiping the note, *after* the two lines that fetch the empty note. So it doesn't write an empty note.
It writes what happens to be lying around in the computer's registers, and that's the number 2003, left there by the part of the
program that hands out the jobs.

**6. And that's it.** The job doesn't put itself back on the list. But the note isn't empty.
Two seconds later, the program reads it: ah, it's still running, leave it alone. And two seconds after that, again, and so on, until somebody wipes the note.
Nobody looks at the button anymore, because everybody thinks that somebody's already doing it.

**7. The rest of the program notices nothing.** The program number is still 63. So full power comes by itself, and so does the steering.
That's why their lines 2 and 4 and the two hands on the throttle aren't needed.

**8. Lines 2 and 3 clean up.** The job also moves the needles, and it works out the forward speed on the display. A pilot wants those for the last few hundred feet.
So we first tell the computer not to listen to the buttons (line 2), and then wipe the note (line 3). Within two seconds the job is back, and the needles move.
The other way around, it would be back with the button still switched on.

**Why not earlier?** The job doesn't run until 28 seconds before the engine lights, and just before that, the program wipes the note itself. 35 seconds before,
it also blanks the display, and that swallows a line that's half typed. So the first line has to be typed in the last half minute.

## The original lines

The program is Luminary 178. The file names and line numbers are those of the
[Virtual AGC project, commit ffa714c](https://github.com/virtualagc/virtualagc/tree/ffa714c94db2ed7dc10ac146d0a35c6eea6e9b36/Luminary178).
The words after the `#` are from 1971.

**The countdown and its four exits**, [`P70-P71.agc`, line 35](https://github.com/virtualagc/virtualagc/blob/ffa714c94db2ed7dc10ac146d0a35c6eea6e9b36/Luminary178/P70-P71.agc#L35):

```
35      CCS     PIPCTR          look at the countdown (place 1055), and take one off
36      TCF     STORPCTR        more than zero: store it, come back in a quarter of a second
37      EXTEND                  zero: fetch the empty note ...
38      DCA     NEG0            ... (less than zero would go on here)
39      DXCH    -PHASE2         and write it.   MINUS ZERO GOES ON HERE
40      TCF     R10,R11A        look at the button one last time, and don't come back
```

The words on the right are ours. `CCS` means "count, compare, and skip". `-PHASE2` and `PHASE2` are the two halves of the note, places 753 and 754.
The program's own name for place 1055 is `PHSPRDT2`; line 45 says that it's also called `PIPCTR`.

**Reading the note**, [`SERVICER.agc`, line 122](https://github.com/virtualagc/virtualagc/blob/ffa714c94db2ed7dc10ac146d0a35c6eea6e9b36/Luminary178/SERVICER.agc#L122):

```
122  R10CALL  CCS     PHASE2
123           TCF     MAKEACCS        # PHASE 2 ACTIVATED - AVOID MULTIPLE R10.
125           CAF     SEVEN           # SET PIPCTR FOR 4X/SEC RATE.
126           TS      PIPCTR
```

R10 is this job. If the note is more than zero, line 123 jumps past everything that would start it.

**The look at the button**, [`P70-P71.agc`, line 68](https://github.com/virtualagc/virtualagc/blob/ffa714c94db2ed7dc10ac146d0a35c6eea6e9b36/Luminary178/P70-P71.agc#L68):

```
68  10,11    CA      FLAGWRD9        # IS THE LETABORT FLAG SET ?
...
73  P71NOW?  CS      MODREG          # YES.  ARE WE IN P71 NOW?
...
80           READ    CHAN30
```

Line 68 is where "don't listen" helps (their line 3, our line 2). Line 73 is where the lie helps. Line 80 reads the button.

**Why "don't listen" can't be typed before**, [`BURN,_BABY,_BURN_--_MASTER_IGNITION_ROUTINE.agc`, line 450](https://github.com/virtualagc/virtualagc/blob/ffa714c94db2ed7dc10ac146d0a35c6eea6e9b36/Luminary178/BURN,_BABY,_BURN_--_MASTER_IGNITION_ROUTINE.agc#L450):

```
450      CS      FLAGWRD9                # SET FLAG FOR P70-P71
451      MASK    LETABBIT
452      ADS     FLAGWRD9
```

This runs when the engine lights, a twentieth of a second before the next look at the button.

**Why the lie costs the throttle**, same file, line 390:

```
390      TC      CHECKMM                 # IN P63 CASE, THROTTLE-UP IS ZOOMTIME
391      DEC     63                      #   AFTER NOMINAL IGNITION, NOT ACTUAL
392      TCF     IGNYET?
393      CA      ZOOMTIME
394      TC      WAITLIST
```

Only if the program number is 63, full power goes on the list, 26 seconds later. With a 71, line 392 jumps past it.

**What a restart does with our note**, [`FRESH_START_AND_RESTART.agc`, line 283](https://github.com/virtualagc/virtualagc/blob/ffa714c94db2ed7dc10ac146d0a35c6eea6e9b36/Luminary178/FRESH_START_AND_RESTART.agc#L283):

```
283  GOPROG3  CAF     NUMGRPS                 # VERIFY PHASE TABLE AGREEMENTS
...
290           RXOR    LCHAN                   # RESULT MUST BE -0 FOR AGREEMENT.
...
340  PTBAD    TC      ALARM                   # SET ALARM TO SHOW PHASE TABLE FAILURE.
```

The two halves of a note have to be mirror images. After our line 1, they're 0 and 2003, and they aren't.

## Side by side

Everything in this table comes from our simulator, except the first four rows, which you can count, and the seconds at the throttle, which are in NASA's report.
"Calm" is a longer version of ours, further down.

| | Theirs | Ours | Calm |
|---|---|---|---|
| Keys | 61 | 45 | 99 |
| ... of them after the engine lights | 46 | 28 | 28 |
| Hands on the throttle | twice | never | never |
| The last thing typed before the engine lights | 4 minutes before | in the last half minute | about 3 minutes before |
| Seconds at a tenth of the power that should have been full | 1.3 | 0 | 0 |
| Seconds in which nobody steers | about 15 | 0 | 0 |
| The button is stuck on the whole time, 4 different landers | 4 land | 4 land | 4 land |
| One second of the signal, 200 different moments | 200 land | 200 land | 200 land |
| 1,000 nights, explained below | 1,000 land | 984 land | not flown |
| One wrong digit: it still lands | 84 of 189 | 77 of 140 | 132 of 343 |
| One wrong digit: it hits the Moon | 26 | 0 | 2 |
| The computer restarts in the middle | keeps going | the program is gone, until line 3 is typed | keeps going, once it has run |
| What stands still in the meantime | nothing | the needles, and the forward speed on the display | the same |
| Calling it off by hand, afterwards | the backup computer, or 16 keys first | the same | the same |

**The 1,000 nights.** Every night has a number, and everything random comes from it, so both ways fly the same nights. The ABORT signal comes on
1 to 10 times, at random moments from 4 minutes before the engine lights to 686 seconds after it, which is about touchdown, each time for a quarter of a second up to for good.
The lander is a little different every night, and so are the typing speed (0.6 to 1 second a key, and every single key up to 30 percent faster or slower than that), the pauses, and the hand on the throttle (0 to 2 seconds late).
Nobody makes a typing mistake, and the computer never restarts. With nobody doing anything, 8 of the first 200 nights land.
In the 16 nights that ours didn't make, the reason is always the same: the last key of line 1 fell into the gap that's described below, and did nothing.
All 16 were called off, and all 16 got back into orbit.

The wrong digits: every digit in every number after a VERB and NOUN, and every other digit from 0 to 7 in its place, with the button stuck on. The digits of VERB and NOUN themselves stay right.
The landings that aren't in the table are called off, or the engine never lights.
Called off means the computer turns around and flies back up. After a typo, all of those flights got back into orbit, except one of the calm way's: its path comes too low and would hit the Moon later.
In our test, nobody notices the mistake. A real crew and Houston would have noticed most of them.
And the nouns are typed with two digits there, `N01` and `N07`, as Houston read them up. That makes 65 keys for theirs, 48 for ours, and 103 for the calm way.

## What speaks against ours

- **It has to be typed in the last half minute.** That's the worst moment of the whole flight, and there's no time to do it again.
  Theirs was in four minutes before.
- **A restart ends it.** This computer can restart itself in flight, and on Apollo 11 it did. After our line 1, and until line 3, the note doesn't match its own mirror image.
  Then the program doesn't trust its memory anymore, throws everything away, and there's no landing program left. In our test flights, that's about 80 seconds.
  MIT restarted theirs on purpose that night, in their simulator, and it kept going.
- **The needles stand still** until line 3 is typed, and so does the forward speed on the display. Shepard looked at those needles in the last hundred feet.
- **Sometimes the last key does nothing.** Between one countdown and the next, there's a gap of about a twentieth of a second. If the ENTER falls into it, somebody writes the 7
  over our number. In one test, that was 11 of 400 moments, and in the 1,000 nights, it happened 29 times.
  In 13 of those it landed anyway, because the button happened to be quiet. You can look (`V1 N1 E 754 E` shows 2003 if it worked), but in the last half minute, who does?
- **It works by accident.** Nobody planned for a minus zero there. We can run it thousands of times. They had a couple of hours,
  and a crew behind the Moon.

So we'd still take theirs. It changes numbers whose meaning everybody knew, it was in early, and it had been tested the same night.

## Two more ideas

**The calm way, 99 keys.** Same idea, without the last half minute. Five numbers go into a corner of the memory that's only used when the computer tests itself.
They're a tiny program: take the job off the list, write a proper note, stop. Then the crew tells the computer to run it in 158.7 seconds.

| When | What you type | Keys |
|---|---|---|
| from four minutes before | `V25 N1 E 1371 E 6032 E 42006 E 5364 E` | 27 |
| | `V24 N1 E 1374 E 312 E 5272 E` | 20 |
| | `V25 N26 E 37000 E 1371 E 0 E` | 20 |
| 3:08 to 2:39 before | `V31 E` | 4 |
| after the engine lights | `V25 N7 E 105 E 400 E 0 E`, then `V21 N1 E 754 E 0 E` | 16 + 12 |

The five numbers are `TC KILLTASK`, the address of the job, `TC PHASCHNG`, the note, and `TC TASKOVER`. All three routines are part of the program from 1971.
Its note matches its mirror image, so a restart doesn't hurt, once it has run. Before that, a restart makes the computer forget the whole thing.
But it's 99 keys, and a new program, typed by hand, a few minutes before a landing. For Apollo 17, MIT got such
little programs ready for emergencies. Don Eyles calls the idea a legacy of Apollo 14.

**106 instead of 107.** In their line 1, 71 is the abort with the upper stage. 70 is the abort with the lower one, and it works just as well as a lie.
But with 70, the second button, ABORT STAGE, stays alive until line 3. Same number of keys. What speaks against it: ABORT STAGE was the same kind of switch as the one that failed,
and 71 covers both.

## What we don't know

- The lander, the Moon, and the crew in our simulator are ours. The Moon is smooth. There's no upper stage, no backup computer, and nobody flies by hand.
- No printout of Apollo 14's program is public. Volunteers rebuilt it from its neighbors and from MIT's memos. All 36 of its check numbers
  match the ones on NASA's drawing. That's strong, but it isn't the original paper.
- We don't know if the crew could have done it. On the tape, Ed Mitchell takes about 14 seconds for a line with 16 keys. That's all we have.
- We don't know if we were first. A memo from MIT says that "five different fixes were postulated" that night, and it describes three of them. One of the other two may well have been this one.

## Try it yourself

The simulator follows in a few days.

## Sources and thanks

- The program, the emulator, and the people who saved them: [Virtual AGC](https://www.ibiblio.org/apollo/), [on GitHub](https://github.com/virtualagc/virtualagc)
- What was tested at MIT that night: S. Drake, [DG Memo 1702](https://www.ibiblio.org/apollo/Documents/Memo-Drake-1971-02-17_text.pdf), February 17, 1971
- [Apollo 14 Mission Report](https://apollojournals.org/alsj/a14/A14_MissionReport.pdf): the times, and the switch (section 14.2.2)
- [The radio transcript](https://apollojournals.org/alsj/a14/AS14_TEC.PDF), and [the page with Ed Mitchell's handwriting](https://apollojournals.org/alsj/a14/a14LMTimelineP5.gif)
- Don Eyles, [Tales from the Lunar Module Guidance Computer](https://www.doneyles.com/LM/Tales.html)
- What MIT changed for Apollo 15, one bit that makes the computer ignore both buttons: [LUMINARY Memo 216](https://www.ibiblio.org/apollo/Documents/LUM216-CS_PW_text.pdf)
- The starting values of our flights: [NASSP](https://github.com/orbiternassp/NASSP), the Apollo simulator for Orbiter

Thank you to the people of Virtual AGC and NASSP. Without them, there'd be nothing to run.

This folder isn't affiliated with NASA or MIT, and neither has endorsed it. The program lines quoted here are from 1971 and in the public domain, as far as the Virtual AGC project knows.

Most of this was worked out and written by AI programs, and checked by others. A person asked the question.

Still Runs Fine
