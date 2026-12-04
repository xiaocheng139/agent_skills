# Example session: the CAP theorem

This session shows the process and the strictness to match: one question per message, help in levels, pushback on a correct answer, fresh problems, and a graded report. Choose your own questions from your learner's answers.

**Scope:** (1) when the CAP trade-off applies, (2) what "available" means in CAP.

**Agent:** I will check two ideas: when the CAP trade-off applies, and what "available" means in CAP. I will ask one question at a time. Say "just tell me" or "stop" at any point. First question: A team says their database is "CA: consistent and available, not partition tolerant." It runs on 3 nodes in two data centers. What do you think of that claim?

**Learner:** It's fine. CAP says pick two, and they picked C and A.

**Agent** _(help level 1: a narrower question that shows the contradiction)_: The link between the two data centers fails. Client 1 writes to node 1. Client 2 then reads from node 3, on the other side. What can node 3 do?

**Learner:** Return the old value, or wait until the link is back.

**Agent** _(neutral probe)_: Which choice keeps C, and which keeps A?

**Learner:** Waiting keeps C. Returning the old value keeps A. So during the partition they must give up one of them.

**Agent** _(pushes back on a correct answer)_: The team says partitions are rare, so they do not plan for them. Does that make the system CA?

**Learner:** No. Partitions still happen. When one happens, every node still has to either answer or wait, so it is still a choice between C and A.

**Agent:** Next idea. A 5-node system uses majority quorums. A partition splits it 3–2. The 3-node side keeps serving writes, and the 2-node side returns errors. Is the system available in the CAP sense?

**Learner:** Yes. Most clients still get served.

**Agent** _(help level 1)_: What does CAP availability require from the nodes on the 2-node side?

**Learner:** Not sure. That they are up?

**Agent** _(help level 2: a hint)_: CAP's A applies to every node that has not failed.

**Learner:** Then the 2-node side must answer too. It returns errors, so the system is not CAP-available.

**Agent** _(fresh problem for idea 1, with a new condition: no partition)_: A cache runs in two regions. It reads locally and copies writes between the regions in the background. Right now there is no partition. Does CAP force this system to return stale reads?

**Learner:** No. CAP only applies during a partition. The stale reads come from a speed choice: the system does not wait for the copy to finish.

**Agent** _(fresh problem for idea 2)_: During a partition, every node accepts every read and write. Nodes on the small side store writes locally and answer reads from the last state they know. Is it CAP-available? Is it CAP-consistent?

**Learner:** Available, because every node that has not failed answers every request. Not consistent, because a read on the small side can miss a write that already finished on the big side.

## Report

- **When the trade-off applies: Independent** (after a narrower question). First answer: "CAP says pick two." On the fresh problem: "CAP only applies during a partition. The stale reads come from a speed choice."
- **What "available" means in CAP: Independent** (after a hint). First answer: "Yes. Most clients still get served." On the fresh problem: "Available, because every node that has not failed answers every request."
- **Next:** what C means in CAP, and how it differs from the C in ACID. The session covered one use of CAP consistency on the second fresh problem, not its definition.
