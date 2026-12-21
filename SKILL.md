---
name: implement-tasks
description: Coordinate implementation and verification of an existing list of coding tasks.
license: MIT
---

Implement all tasks. Keep tightly coupled changes with one agent.

Delegate even sequential tasks when the relevant decisions are easy to pass on and the rest of the conversation would be distracting.

Run independent tasks in parallel when the time saved outweighs coordination and integration costs. Start each as soon as its inputs are ready. Give each shared change one owner.

Start each subagent without the parent chat history. Assign both implementation and verification. Pass along the goal, acceptance criteria, scope of edits, and relevant decisions. Adjust assignments if new overlaps emerge.

Ask each subagent to read and apply the relevant skills before starting the work they govern, including any additional skills it identifies during implementation or verification.

Integrate the changes. Verify every requirement and check how the parts work together. Report anything left unverified.
