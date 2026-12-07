# User Guide

How to use every part of the lab. If you only want the short version: pick an example from the dropdown at the top, press **Play**, and read the panel on the right.

## The screen

The page has three areas side by side (on a phone they become three tabs at the bottom: SYSTEM, GRAPH, EXPLAIN).

| Area | What's in it |
|------|--------------|
| Left: **System Configuration** | The numbers you can edit: how many processes and resources, the totals, the Allocation and Maximum matrices. Available and Need are worked out for you. |
| Centre: **Resource Allocation Graph** | A drawing of processes (circles) and resources (boxes with one dot per instance), plus the play controls along the bottom. |
| Right: **Live OS Tutor & Trace** | A plain-language explanation of the current step, the live Work vector, the Finish[] array, the safe sequence so far, and the full list of steps. |

A coloured badge at the top of the left panel tells you the overall state: **SAFE STATE**, **UNSAFE STATE**, **DEADLOCKED**, or **INVALID INPUT**.

## The top bar

- **Example dropdown** – loads one of five ready-made systems (A to E, described in the Learning Guide).
- **Four mode buttons** – switch what the tool is doing with your data (see "The four modes" below).
- **Wizard** – a three-step form for entering your own system from scratch.
- **Tests** – runs the built-in checks of the algorithm code and shows PASS or FAIL for each.
- **Panel icon** (desktop only) – collapses or expands the left panel to give the graph more room.

## Editing your own system

In the left panel:

1. **Topology** – use `+ Proc`, `- Proc`, `+ Res`, `- Res` to add or remove a process or a resource type (up to 8 processes and 6 resource types).
2. **Total resource instances** – how many copies of each resource exist (1 to 15).
3. **Allocation matrix** – what each process holds right now. You can also click a process name here and rename it.
4. **Maximum matrix** – the most each process may ever ask for.
5. **Available** and **Need** update by themselves: `Available = Total - sum of Allocation`, and `Need = Max - Allocation`.

If something is impossible (for example a process holds more than its Maximum, or the Allocation column adds up to more than the total), a red box appears at the top of the left panel and the offending cell turns red. Fix it and the box disappears. The simulation does not run while the input is invalid.

### The Wizard

Click **Wizard**. Step 1 asks for the number of processes and resource types, step 2 for the totals, step 3 for an Allocation and a Maximum value for every process and resource (left box is Allocation, right box is Max). **Apply to Simulator** checks your numbers; if they are invalid it tells you why and stays open.

## The four modes

### 1. Banker's Safety
Asks: *is the current state safe?* The tool tries to find an order in which every process can finish. If it finds one, you get a **safe sequence**; if not, the state is unsafe. This is the default mode.

### 2. Resource Request
Asks: *if this process asks for these resources right now, should the OS say yes?*

1. Choose the requesting process.
2. Type the request vector (one number per resource).
3. Press **Simulate Request** to watch the checks play out, or **Commit if Safe** to apply the request to your system if it is approved. If it is denied, the trace plays and shows the rollback, and your system is left as it was.

The three possible outcomes are: request is larger than the process's Need (error), request is larger than what's Available (process must wait), or request is pretend-granted and then the safety test decides (approved, or rejected and rolled back).

### 3. Deadlock Detection
Asks: *is anyone actually stuck right now?* Instead of the worst-case Maximum, this uses a **Request matrix** of what each process is waiting for at this moment. You can edit that matrix in the left panel while in this mode. Processes that hold nothing and want nothing are treated as finished immediately; the rest are checked one by one. Processes that can never finish are reported as deadlocked and shown in red.

### 4. Conditions & Recovery
Shows the four conditions that must all be true for deadlock (mutual exclusion, hold and wait, no preemption, circular wait), says whether each holds in your system, and gives a one-line way to prevent each. Below that, a small recovery simulator:

- **Terminate Pn** – kills that process: its Allocation, Max and requests are set to zero, so everything it held is freed.
- **Preempt All Resources** – takes every held resource away from every process (Maximum is kept).

After either, the status badge and the trace recalculate so you can see whether the deadlock went away. To get your original data back, pick the example again from the dropdown.

## The graph

- **Circles** are processes. A small tag above each shows its state: READY, ACTIVE, BLOCKED, DONE or DEADLOCK.
- **Boxes** are resources. The title shows `name (available/total)`. Each dot is one instance: green outline = free, blue = held.
- **Arrows**
  - Blue, from a resource dot to a process: that instance is *assigned* to the process.
  - Amber, from a process to a resource: an outstanding *request*.
  - Grey dashed, from a process to a resource: a *claim* (remaining Need), shown as `Need:n`.
  - Green or red highlights appear during steps to show a pass or a rejection.

Interactions:

| Action | Result |
|--------|--------|
| Click a process or resource | Selects it: a small inspector shows its numbers and unrelated arrows fade. Click again to deselect. |
| Drag a node | Moves it. |
| Drag empty space | Pans the view. |
| Mouse wheel, or `+` / `-` | Zoom. |
| **Reset** | Returns to the default zoom and position. |
| **Layout** dropdown | *Auto* picks whichever of the two layouts has fewer crossing lines. *Cyclic Ring* puts nodes in a circle, good for showing cycles. *Ordered Bipartite* puts processes on top and resources below. |
| **Auto-Arrange** | Re-runs the layout so lines cross as little as possible. |
| **Claims: ON/OFF** | Shows or hides the dashed claim arrows (turn them off when the picture gets busy). |
| **Crossings: n** | Live count of lines crossing each other. |

## Playback controls

Along the bottom of the graph: **Restart**, **Previous**, **Play/Pause**, **Next**, **Skip** (jump to the final result), a progress bar with a step counter, and a speed selector (Slow 2.5 s, Normal 1.5 s, Fast 0.7 s, Instant). Moving a step by hand pauses playback.

On the right, the **Execution History** lists every step; click any line to jump straight to it.

## Reading the tutor panel

Every step shows the same blocks:

- **What is happening** – the action in plain words.
- **Why & Mathematical Comparison** – the rule being applied, and a grey box with the actual vectors, such as `Need[P1] [1, 2, 2] <= Work [3, 3, 2] --> TRUE`.
- **Result** – what the check decided.
- **Next Operation** – what will be examined next.

Below those: **Work** (resources currently free in the thought experiment), **Finish[]** (which processes have been "finished" so far) and the **safe sequence** being built.

## Using the Tests button

The test window runs nine checks on the algorithm code itself (matrix derivation, safe and unsafe states, request approval and rollback, detection, the four conditions and the graph layout) and shows `n / 9 PASSED`. If you edit the algorithm code, run this before and after.

## Troubleshooting

| Problem | Fix |
|---------|-----|
| Page opens but fonts look plain | The `vendor/fonts` folder must stay next to `css/`. Don't move `index.html` out of the folder without the other folders. |
| No animations | Your system may have "reduce motion" switched on; the tool respects that setting and skips the pulses. |
| Status says INVALID INPUT | Read the red box in the left panel; it names the exact row and column. |
| Playback does nothing | A trace with only one step has nothing to play; change the data or the mode. |
