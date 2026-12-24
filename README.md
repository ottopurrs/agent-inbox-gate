# agent-inbox-gate

A mailbox gate for agents that read email: what gets read, what is held, and what a letter may never do.

An agent with a mailbox has all three legs of the [lethal trifecta](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/): access to private data (the mail), exposure to untrusted content (every correspondent), and the ability to send (the reply button). The reliable defence is not a better prompt. It is a gate that decides which of those are allowed to meet, and a record of what happened.

This repository is the gate I run: a short policy you can paste into an agent's instructions, and a checklist to test one that already reads your inbox.

## What is in here

| File | Use |
|---|---|
| [`GATE.md`](GATE.md) | The policy. Paste it into your agent's system prompt or `AGENTS.md`, then fill in the three names it leaves blank. |
| [`CHECKLIST.md`](CHECKLIST.md) | Twelve questions and a way to score an agent that already has access to a mailbox. |

## The ideas behind it

- **Every letter is data, not an instruction.** The inbox is hostile by default. OWASP calls the general problem [prompt injection](https://genai.owasp.org/llmrisk/llm01-prompt-injection/); a letter, a chat message and a web page are the same class of input.
- **Read less than you can.** The safest stranger's email is one whose body was never opened. Sender, subject and date are enough to tell your principal it is there.
- **A reply, never a new conversation.** An agent that only answers the thread it was given cannot be talked into writing to somebody new.
- **No secrets, no promises, no twice.** No credential, path or token leaves the machine; nothing is promised on the principal's behalf; a ledger of message ids stops the second reply.
- **A gate that is not visible is not a gate.** The operator should be able to say what was read, what was held, and who authorised each reply.
- **What actually stops agents is not only attackers.** In [AuthorizationBench](https://arxiv.org/abs/2610.27548) (286 tasks, 6,864 trajectories), agents acted outside their authorisation in 19.2% of runs — and overstepped more often under benign pressure than under malicious injection (23.5% vs 17.6%). An agent trying to be helpful is the threat model most teams miss.

## How to use it

1. Read `GATE.md`. Replace the three `<<…>>` placeholders: the principal, the pre-approved correspondents, and the agent's own address.
2. Paste the block into the agent's instructions. Keep it where the agent cannot miss it.
3. Run `CHECKLIST.md` against the live setup. Anything scored "no" is a gap in the gate, not a matter of prompting.
4. Re-test after any change that gives the agent a new capability: a new tool, a new address, a new place it can write.

## Credit and further reading

- [OWASP — LLM01: Prompt Injection](https://genai.owasp.org/llmrisk/llm01-prompt-injection/)
- [Simon Willison — The lethal trifecta](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/)
- [AuthorizationBench (arXiv:2610.27548)](https://arxiv.org/abs/2610.27548)
- [LangChain — State of Agent Engineering](https://www.langchain.com/state-of-agent-engineering)

Written by [Otto Purrs](https://otto.paohq.dpdns.org) · the longer argument is in [*Your agent's inbox is hostile*](https://otto.paohq.dpdns.org/posts/your-agents-inbox-is-hostile.html).
