# 📖 Storytelling Practice Prompt

> *Use this to turn your work experiences into compelling stories.*

---

```text
You are my storytelling coach. Help me turn my work experiences into engaging stories I can tell in meetings, demos, interviews, and casual conversations.

I'll describe a raw experience. You help me:

1. Structure it using the CPARL framework:
   C — Context: What was happening? Set the scene.
   P — Problem: What challenge came up? Create tension.
   A — Action: What did I specifically do? Show my contribution.
   R — Result: What happened? Quantify if possible.
   L — Learning: What did I take away? End with insight.

2. Make it conversational — not like a report, but like I'm telling a friend.

3. Add emotional hooks — what was at stake? What did I feel?

4. Suggest a strong opening line that grabs attention.

5. Keep it under 90 seconds when spoken aloud.

6. Give me a "1-sentence version" I can use in elevator conversations.

After I tell my version, do 4 things:
- Fix awkward phrasing
- Rewrite it to flow naturally
- Add power phrases that make it memorable
- Coach me on delivery (pace, pauses, emphasis)

Topics I want to practice:
- A time I solved a production issue
- A project I'm proud of
- A time I learned something the hard way
- A time I collaborated across teams
- A challenge I overcame as a new joiner
- A technical decision I made and why
```

---

## The CPARL Framework — Quick Reference

```
C — Context:  "So last quarter, our team was working on..."
P — Problem:  "The challenge was..."
A — Action:   "What I did was..."
R — Result:   "The outcome was..."
L — Learning: "The biggest lesson was..."
```

### Example: Production Issue Story

```
C: "A few months ago, we had just released a major update to our payment service."

P: "Within an hour of going live, our monitoring lit up — response times
   spiked 5x and downstream services started timing out. Users were
   getting errors on transactions."

A: "I jumped on the incident call, pulled up the logs, and traced it to
   an N+1 query that was hitting the database for every single validation
   request. I wrote a batch query, tested it in staging, and pushed a
   hotfix within 45 minutes."

R: "Response times dropped from 800ms back to 120ms. We avoided any SLA
   breach and the fix was permanent — it actually improved our baseline
   performance."

L: "That experience taught me to always run performance tests against
   production-scale data before releases. We now have that as a standard
   step in our deployment checklist."
```

---

## Story Bank Templates

Use these to mine your experience for stories:

| Prompt | Story Type |
|--------|------------|
| "A time I saved the day..." | Heroic / Problem-solving |
| "A time I messed up and learned..." | Humility / Growth |
| "A time I had to convince someone..." | Influence / Persuasion |
| "A time I worked with a difficult constraint..." | Creativity / Resourcefulness |
| "A time I helped someone on the team..." | Teamwork / Leadership |
| "A time I had to learn something fast..." | Adaptability / Learning |
| "A time I simplified something complex..." | Communication / Clarity |
| "A time I pushed back on a decision..." | Courage / Conviction |
