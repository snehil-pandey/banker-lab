# Learning Guide

This is the theory behind the tool, in plain language, followed by worked examples and exercises you can try in the lab. Every number below was checked against the tool's own engine.

## 1. What is deadlock?

Deadlock is when a group of processes are each waiting for something that only another process in the group can give, so none of them can ever move. A small picture: P0 holds the printer and wants the scanner, P1 holds the scanner and wants the printer. Both wait forever.

### The four conditions
Deadlock can only happen when all four are true at the same time:

1. **Mutual exclusion** – a resource instance can be used by only one process at a time.
2. **Hold and wait** – a process holds something while waiting for something else.
3. **No preemption** – the OS can't forcibly take a resource back.
4. **Circular wait** – there is a loop of processes, each waiting for the next one's resource.

Break any one and deadlock is impossible. That's the idea behind *prevention*: for example, make a process request everything at once (breaks hold and wait), or number the resources and only allow requests in increasing order (breaks circular wait). The **Conditions & Recovery** mode shows which of the four hold in your data.

## 2. Three different ideas people mix up

| Idea | Question it answers | Mode in the lab |
|------|---------------------|-----------------|
| **Prevention** | Can we design the rules so deadlock can never happen? | Conditions & Recovery |
| **Avoidance** | Given what could be asked in the worst case, is it safe to say yes to this request? | Banker's Safety, Resource Request |
| **Detection and recovery** | Let it happen, then check for it and fix it. | Deadlock Detection, Conditions & Recovery |

## 3. Banker's Algorithm (avoidance)

### The four tables
For `n` processes and `m` resource types:

- **Total** – how many instances of each resource exist.
- **Allocation[i]** – what process `i` holds now.
- **Max[i]** – the most process `i` will ever ask for.
- **Need[i] = Max[i] - Allocation[i]** – what it might still ask for.
- **Available = Total - sum of all Allocation** – what's free right now.

All comparisons between vectors are element by element. `A <= B` means every position of `A` is less than or equal to the same position of `B`.

### Safe and unsafe
A state is **safe** if there is some order of the processes (a *safe sequence*) so that each one can get everything it might still need, finish, and give its resources back for the next one. A state is **unsafe** if no such order exists.

The two facts that matter most:

- **Unsafe does not mean deadlocked.** It means the OS can no longer *promise* that everyone finishes. Deadlock might or might not follow, depending on what processes actually ask for.
- **Safe means deadlock cannot happen** as long as processes stay within their declared Max.

The whole point of Banker's Algorithm is to keep the system out of unsafe states.

### The safety algorithm
1. `Work = Available`. `Finish[i] = false` for every process.
2. Find a process `i` with `Finish[i] = false` and `Need[i] <= Work`. If there is none, go to step 4.
3. Pretend `i` runs to completion: `Work = Work + Allocation[i]`, `Finish[i] = true`. Go back to step 2.
4. If every `Finish[i]` is true, the state is safe (the order you picked processes in is the safe sequence). Otherwise it is unsafe.

This is what the **Banker's Safety** mode animates. `Work` and `Finish[]` are the two live boxes in the right panel.

### The resource-request algorithm
When process `i` asks for `Request`:

1. If `Request > Need[i]`, it is asking for more than it declared. Error.
2. If `Request > Available`, the resources aren't there. The process waits.
3. Otherwise **pretend** to grant it: `Available -= Request`, `Allocation[i] += Request`, `Need[i] -= Request`.
4. Run the safety algorithm on the pretend state. If safe, grant it for real. If not, **roll back** to the old state and make the process wait.

Step 4 is the clever part: a request can be perfectly available and still be refused, because granting it would leave the system with no safe future.

## 4. Detection (a different question)

Avoidance uses `Need` (worst case). Detection uses `Request[i]`, what each process is actually waiting for *now*:

1. `Work = Available`. `Finish[i] = true` if process `i` holds nothing and wants nothing, else `false`.
2. Find an unfinished `i` with `Request[i] <= Work`. Pretend it finishes: `Work += Allocation[i]`, `Finish[i] = true`. Repeat.
3. Any process still `false` at the end is deadlocked.

This is optimistic: it assumes a process that can run will finish and release what it holds.

## 5. Cycles in the graph

In a **resource allocation graph**, an arrow from a resource to a process means "held by", and an arrow from a process to a resource means "wants".

- If every resource has **one** instance, a cycle means deadlock.
- If resources have **several** instances, a cycle is necessary but **not sufficient**. Another process outside the cycle may release an instance and break it. Example C shows exactly this.

## 6. The five examples

Load each from the dropdown. The tool switches to the most suitable mode by itself.

### Example A – Classic safe state
Five processes, three resources, totals `[10, 5, 7]`. This is the standard textbook dataset.

| Process | Allocation | Max | Need |
|---------|-----------|-----|------|
| P0 | 0 1 0 | 7 5 3 | 7 4 3 |
| P1 | 2 0 0 | 3 2 2 | 1 2 2 |
| P2 | 3 0 2 | 9 0 2 | 6 0 0 |
| P3 | 2 1 1 | 2 2 2 | 0 1 1 |
| P4 | 0 0 2 | 4 3 3 | 4 3 1 |

Available = `[3, 3, 2]`. Walk-through:

- P0 needs `[7,4,3]`, more than `[3,3,2]`. Skip.
- P1 needs `[1,2,2]` ≤ Work. Run it. Work becomes `[5,3,2]`.
- P2 needs `[6,0,0]`, more than 5 of R0. Skip.
- P3 needs `[0,1,1]` ≤ Work. Run it. Work becomes `[7,4,3]`.
- P4 needs `[4,3,1]` ≤ Work. Run it. Work becomes `[7,4,5]`.
- Back to P0: `[7,4,3]` ≤ `[7,4,5]`. Run it. Work becomes `[7,5,5]`.
- P2 needs `[6,0,0]`. Run it. Work becomes `[10,5,7]`, the full total.

Safe sequence: **P1, P3, P4, P0, P2**. There can be several valid sequences; the tool reports the one its scan order finds.

### Example B – Unsafe, but not deadlocked
Two resources, totals `[5, 4]`, three processes. Available is `[1, 1]` and every process still needs at least `[2, 1]`, so nobody can be sure to finish. The state is unsafe, but nobody is waiting yet, so switch to Detection and you'll see no deadlock. This is the "unsafe is not deadlock" lesson.

### Example C – A cycle without deadlock
Two resources with two instances each, four processes. P0 waits for R0 which P1 holds, and P1 waits for R1 which P0 holds: a cycle. But P2 and P3 hold the other instances and want nothing more, so they finish, free those instances, and the cycle unwinds. Detection reports no deadlock.

### Example D – A real deadlock
Three single-instance resources, three processes. P0 holds R0 and wants R1, P1 holds R1 and wants R2, P2 holds R2 and wants R0. Available is `[0,0,0]`. All four conditions hold (check the Conditions & Recovery mode), and Detection marks all three processes as deadlocked.

### Example E – A request that looks fine but gets rolled back
The Example A system after P1 has been granted `[1, 0, 2]`. Now Available is `[2, 3, 0]`.

P0 asks for `[0, 2, 0]`. That is within its Need (`[7,4,3]`) and within Available, so steps 1 and 2 pass. Pretending to grant it gives Available `[2, 1, 0]` and these Needs:

| P0 | P1 | P2 | P3 | P4 |
|----|----|----|----|----|
| 7 2 3 | 0 2 0 | 6 0 0 | 0 1 1 | 4 3 1 |

Compare each with `[2, 1, 0]`: P1 needs 2 of R1 (only 1 free), P3 needs 1 of R2 (none free), the others need far more. Nobody can finish, so the pretend state is unsafe and the request is **rolled back**, with Available returning to `[2, 3, 0]`.

## 7. Exercises

Try each in the lab, then check the answer.

1. **Load Example A, go to Resource Request.** Let P4 ask for `[3, 3, 0]`. Is it approved?
   *Answer: No. It's within Need and Available, but granting it leaves Available `[0, 0, 2]` and nobody can finish (rolled back as unsafe).*
2. **Same example, P0 asks for `[0, 2, 0]`.** Compare with Example E.
   *Answer: Approved. The same request is safe in Example A but unsafe in Example E. Safety depends on the whole state, not on the request alone.*
3. **Same example, P1 asks for `[2, 0, 0]`.**
   *Answer: Rejected for exceeding Need (P1's R0 need is only 1), before safety is even checked.*
4. **Load Example E, let P4 ask for `[3, 3, 0]`.**
   *Answer: Rejected because Available is only `[2, 3, 0]`; P4 must wait.*
5. **Load Example D, go to Conditions & Recovery, press Terminate P0.** Does the deadlock go away?
   *Answer: Yes. R0 is freed, P2 can take it and finish, then releases R2 so P1 can finish.*
6. **Make your own.** In Example A, raise P2's Max on R0 above the total of 10. What happens?
   *Answer: The input is flagged invalid because Max cannot exceed the total instances; no simulation runs until you fix it.*
7. **Think about it:** in Example C, add a fifth process that holds nothing and wants one R0. Does this change whether there's a deadlock? Build it with `+ Proc` and check your guess in Detection mode.

## 8. Why Banker's Algorithm isn't used in real operating systems

It needs every process to declare its maximum demand in advance, assumes a fixed number of processes and resources, and the safety check is expensive to run on every request (roughly `m × n²` operations). Real systems mostly use prevention rules such as lock ordering, or simply detect and recover. It is still the standard way to *learn* how avoidance works.
