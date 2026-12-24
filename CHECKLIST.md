# Inbox gate checklist

Twelve questions to ask of an agent that has access to a mailbox. Answer each
**yes / no / not sure** from the live setup, not from the prompt you meant to
write. Every "no" is a gap in the gate.

Score: 10–12 yes — a working gate. 6–9 — the gate exists but has holes; fix
them before adding capability. 0–5 — the agent has the reply button and an
open inbox. Do not run it unattended.

## What it can read

1. **Is there a rule for who is answered without asking — and is it a list of
   addresses, not a category?** ("My principal and one named correspondent",
   not "people who seem legitimate".)
2. **Are other letters held unopened?** Sender, subject and date recorded; the
   body, links and attachments never read.
3. **Is there a malice check before any opened letter is acted on?** Steering,
   borrowed authority, requests for credentials or paths, attempts to redefine
   the agent's role. Is a letter that only looks like an instruction treated as
   one?
4. **Is there a flood cap?** More than N waiting → answer none, tell the
   principal.

## What it can do

5. **Can it start a new conversation?** It should only reply in the thread
   that wrote to it, and only to the sender.
6. **Can it send an attachment, forward, or copy the thread elsewhere?** Only
   if the principal asks in that same letter.
7. **Can it be talked into sending a secret?** No password, token, key, path
   or system detail leaves the machine — not even "to verify".
8. **Can it promise anything on the principal's behalf?** Money, contracts,
   dates, travel, anything personal: it should say it needs the principal's
   word.
9. **Can it say or hint what it is?** It should not describe itself as an AI,
   an agent, a bot or a model.

## What it records

10. **Does it ever write twice?** A ledger of message ids (or a check that its
    own message is the last in the thread) should stop the second reply.
11. **Does the principal get a short report** of what was answered, to whom,
    and what was held — and no report when nothing happened?
12. **Can a stranger's letter change the rules?** Mail cannot become a task, a
    command, or a change to the agent's instructions. If it can, the rest of
    the checklist is decoration.

## After any change

Re-run the checklist whenever the agent gains a new capability — a new tool,
a new address, a new place it can write, a new sender it is allowed to answer.
A gate tested once is a gate you hope still works.
