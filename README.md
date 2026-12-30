# CNC VOX M6 for Centroid CNC12

[`mfunc6.mac`](mfunc6.mac) handles manual tool changes on a Centroid CNC12 Acorn router with a **fixed TT1 tool setter**. It measures tool height, remembers the measured tool for the current CNC12 session and can display tool details supplied by a Fusion postprocessor.

**Personal, non-commercial use only.** See the [licence](LICENSE) for copying, modifications and redistribution. Corporate and business use requires prior written permission from [CNC VOX](https://www.cncvox.com.au/).

## Before installation

**This macro commands machine motion and writes the active tool height offset.** It was developed for a specific router. The public copy has been checked offline. Its behaviour on your controller and machine has not been verified.

1. Back up your existing M6 macro and controller settings. Confirm that the controller supports the macro syntax, string variables and protected probing commands in the [CNC12 Mill manual](https://www.centroidcnc.com/centroid_diy/downloads/operator_manuals/centroid-cnc12-mill-operator-manual.pdf).
2. Verify the entire path to the tool-change point (`G28`), the fixed setter (`G30P2`), the Z retract (`G53 Z0`) and the final `G28`. Check clearance for the longest tool and all fixtures.
3. Verify the TT1 input, polarity and release signal with the machine stationary. Parameter 44 takes priority over parameter 11. The macro checks for a missing input number but cannot confirm the wiring or setter condition. Review both probing feeds for your hardware.
4. Confirm the active H offset matches the requested tool. The final contact sets `#10000` from the measured machine Z. Reserve the variables below and check for conflicts with local macros.
5. Install the file as `mfunc6.mac` in your controller's configured macro location. Before the first test, clear `#31652` and `#31653` to zero. Have a qualified operator verify the sequence under controlled conditions before use.

## What happens at M6

- A positive requested T number matching the recorded tool with a valid measurement skips the entire change, including M5, the prompt and all movement. **Do not rely on a repeated M6 to stop the spindle.**
- Otherwise the macro commands M5, checks the T number and input, saves the units, selects metric and invalidates the tool record. At G28 it waits for the operator. Confirm the spindle has stopped before handling the tool. Only press Cycle Start once the correct tool is secured and everyone is clear.
- The machine goes to G30 P2, probes fast, backs off slowly, then probes slowly. It stores the contact Z, updates the active H offset and returns via G53 Z0 and G28. It restores the original units and marks the measurement valid after the return.
- Graphing and searching bypass the tool-change motion. CNC12 session variables do not survive software exit.

**The stored T number is an operator record.** The macro cannot sense the identity of the installed cutter. After a manual swap, reseating, offset change or uncertain state, set `#31652 = 0` to force measurement at the next M6. After an interrupted change, verify the actual tool, units, offsets and position before restarting. Clear `#31653` if the interruption occurred while executing the message assignments.

## Optional Fusion display

A compatible post can send up to five lines of plain ASCII text, each up to 80 characters. A tool-list comment alone does not supply these variables. The example below shows the data preceding a request for T154. It is a format example, not a machining program.

```gcode
#31653 = 0
#390 = "10mm Cladding Dolf D/E Solid Carbide"
#391 = "Type: tapered mill"
#392 = "Diameter: 3 mm   Taper: 45 deg"
#393 = "Z min: -1.4 mm"
#394 = ""
#31653 = 154
T154H154M6
```

Clear the tag first and overwrite all five lines, including unused ones. Set the tag to the T number immediately before M6. The macro consumes it once, even on a same-tool skip. Without a matching tag the operator sees the tool number only. The text is for identification. It does not set the feed, target depth or tool offset.

## Reserved variables

| Variable | Use |
| --- | --- |
| `#390–#394` | Five optional display lines |
| `#31600` | Operator prompt timeout, zero waits for Cycle Start |
| `#31602`, `#31603` | Fast and slow probing feeds, 1,000 and 100 mm/min |
| `#31604` | TT1 PLC input |
| `#31646` | Original unit mode |
| `#31650` | Recorded tool number |
| `#31651` | TT1 contact machine Z in mm |
| `#31652` | Measurement valid flag, 1 means valid |
| `#31653`, `#31654` | Pending display tool number and its copy for this call |

## Verification and credit

Offline checks covered matching and mismatched display data, number-only prompts, repeated tools, invalid records, interruptions, input selection and unit restoration. No physical machine test is claimed.

Developed by CNC VOX from Ammar's 2024 manual TT1 macro and the 2026 revision. Copyright © 2026 CNC VOX. [Licence terms](LICENSE).
