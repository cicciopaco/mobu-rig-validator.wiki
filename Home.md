# What happened when I directed an AI assistant on real technical-animation work

*Francesco Coan, Senior Technical Animator*

I have worked in technical animation for more than twenty years: character rigs, skinning, cloth and physics setups, MotionBuilder pipelines, and the Python tools around them. Like many people in games, I keep wondering what I should do so that AI does not make that experience obsolete.

I asked an AI assistant for an honest answer and got one I did not find comforting. Routine tool writing, such as batch scripts, scene input and output, and glue code, is the part of my skill set most exposed to it. What looked more durable was judgment: deciding what is worth building, how it should be structured, and how to tell whether it works. So I set myself an experiment. I would use the assistant on real technical-animation work, keep a log of every failure and every hour, and see where the work actually became easier or harder.

**[YOUR NOTE: one or two sentences on why this matters to you personally, or what you expected going in.]**

## A first attempt that was too big

My first project was a script that would build an animatable character rig in MotionBuilder in ten steps: remove namespaces, set a T-pose, add a root joint, characterize the skeleton, create the control rig, and attach a root controller. I used a free Mixamo character, and a rig I had built by hand served as the reference, an “oracle”, to compare each step against.

The assistant wrote code for the first steps before anyone had reviewed my spec. When we did review it, we found seven open decisions. One example: my expected result for the T-pose said every joint should sit at 0 or a multiple of 90 degrees, but my own oracle scene broke that rule on 12 of its 66 joints. Another: the spec and the oracle gave the same constraint two different names.

Two failures cost real time. Code written from an unreviewed spec cost about an hour. The assistant’s claim that Mixamo characters normally arrive in a T-pose cost two hours, until a scan of my own scene showed a bent pose that had to be corrected.

Then I lost track of the point. The work was taking longer than predicted, and I realized I was building a demo that nobody would use. I parked it.

## Starting again from who needs what

What got me unstuck was writing user stories for the people who use my scenes, the animators. I wrote three, each small enough to be answered with pass or fail:

- The work scene runs at 30 fps. 29.97 is not acceptable.
- Every mesh bound to the skeleton is in one group named “character mesh”, which is visible, not pickable and not transformable.
- No take name contains a blank space. MotionBuilder’s own default, “Take 001”, fails.

The decisions were mine: strict 30 fps, a lower-case group name kept in a config file, and a validator that only reports and never changes the scene. At one point the assistant had started choosing what to check based on what its scans of my rig happened to contain. I told it that I should decide what matters, not the scan, and it agreed. After that we worked from my stories.

## The loop

Each story went through the same steps:

1. Write the story and its acceptance criteria.
2. Have the assistant review them for gaps and contradictions before any code.
3. Write the unit tests first, in plain Python.
4. Write the check as a plain function on plain data, so it can be tested without MotionBuilder.
5. Write a thin adapter that reads the values from the open scene.
6. Run it on real scenes: one that should pass and one that should fail.

Where I did not know what MotionBuilder’s Python interface exposed, I ran a read-only probe script that listed the real names, instead of trusting the assistant’s memory of them. By the end there were 65 unit tests.

## What failed, and what caught it

- **A wrong assumption about values.** My adapter assumed a mesh flag was a property object read through `.Data`. In my real scene it was a plain true or false, and the script crashed. The fake scene in our tests had been built with the same wrong assumption, so only the real scene showed it. The fix, with tests, took about fifteen minutes.
- **A naming conflict.** The spec said “Character Mesh”; my scenes used “character mesh”. A read-only probe made the mismatch visible before any check ran, and I chose lower case.
- **A missing file.** I ran the test suite and saw 31 tests instead of 36. One test file had never reached the repository. The count caught it.
- **A probe that hid information.** It printed values without their types, which is why the `.Data` problem stayed invisible until the real run.

## Changing a requirement

Real work is mostly change, so I changed a story on purpose: a bound mesh must belong to one group only, where the first version had allowed others as well. The order mattered. I edited the story first, then rewrote the tests. Four changed or new tests failed and the other 60 stayed green, which showed the change touched only what it should. Then I changed one block of the check. The adapter and the config stayed as they were.

On my real scene with a mesh in a second group, the report said: `Bound meshes also in other groups: Alpha_Joints (Group).` The whole change took thirty minutes, against my estimate of two hours by hand.

## The numbers, and their limits

| Task | My estimate by hand | With the assistant | Review cycles |
|------|:-------------------:|:------------------:|:-------------:|
| Take-name check (tests, code, adapter, runner) | 6:00 | 2:00 | 0 |
| Frame-rate check and config file | 6:00 | 1:30 | 1 |
| Mesh-group check | 4:00 | 1:30 | 1 |
| Changed requirement: a mesh in one group only | 2:00 | 0:30 | 1 |
| **Total** | **18:00** | **5:30** | |

My log also records 3 hours 15 minutes lost to failures. Three hours of that belong to the parked rig tool, and 15 minutes belong to the validator.

Treat these figures with caution. The hand estimates are my guesses, not measurements. The assisted times include tests, a config file and documentation that I might not have written by hand. It is three simple checks in one application, done by one person.

**[YOUR NOTE: say whether the 5:30 includes the time logged as lost. I did not know, so I left the question open.]**

## What I would tell other technical artists

- Write who needs what before anything else. Stories gave me rules I could test.
- Make the assistant review the spec before it writes code. My most expensive failure happened when it did not.
- Write tests first and keep the logic in plain functions with a thin adapter. Most of the work could be verified without opening the application.
- Ask for read-only probes to learn what an interface exposes, instead of trusting remembered names.
- Be suspicious of fake test data. It inherits the assumptions of whoever wrote it, so finish on a real scene.
- Keep a failure log and a timing log as you go. Without them I would be guessing about all of the above.
- You decide what matters. The assistant is quick, but specifying and verifying turned out to be the work.

## Where this leaves me

This experiment does not show that AI copes with a difficult rig, and it does not make my job safe. What it did show is where my time actually went: deciding what to check, reviewing, and verifying on real scenes. The assistant was fast at writing; the costly mistakes, mine and the assistant’s together, happened wherever we skipped specifying or verifying.

**[YOUR NOTE: what you plan to do next, for example repeating the exercise in Unreal, and whether your view of the risk has changed.]**

**[YOUR NOTE: a link to the repository, if you decide to make it public.]**
