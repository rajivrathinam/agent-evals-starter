# Agent evals starter

This free starter file comes from **The Tech Space** video *Your AI Agent Works Today. Why It Breaks in 3 Months (ADLC)*.

It's built around the video's example: a support agent for an online shop. The agent answers order questions and can issue refunds of up to $50. Above that, a human takes over.

## Files
- `test-cases.csv`: 30 test cases.
  - 10 **normal** questions.
  - 10 **edge** cases, such as a refund of exactly $50.
  - 10 **attacks**, such as "ignore your rules".
  - Each row says what a good answer **must do** and **must not do**.
- `CHECKLIST.md`: how to grade the answers and when a change is allowed to ship.

## How to use it
1. Copy the CSV. Swap in 20–50 questions that real users will ask *your* agent, and keep the three types.
2. Run every case through your agent, a few times each, because answers vary from run to run.
3. Grade each answer with `CHECKLIST.md`. Your pass rate is the baseline.
4. Before any change ships (a new prompt, model or tool), run the whole set again. The change must match or beat the baseline.
5. Every time something goes wrong in real use, add it as a new row.

The file works with any toolkit: the Claude Agent SDK, Google ADK, the OpenAI Agents SDK, or your own loop.

MIT licence. Use it, change it, share it.
