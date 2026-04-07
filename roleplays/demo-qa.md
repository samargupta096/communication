# 🎭 Roleplay: Demo Q&A

> *The demo is half the battle. The Q&A is where you prove you really understand.*

---

## Scenario Setup

**Setting**: Sprint review or tech demo at NAB  
**Who**: Your team, product owner, and possibly stakeholders  
**Duration**: 3-5 min demo + 5 min Q&A  
**Goal**: Present your work clearly and handle questions without panicking

---

## Roleplay Script: Full Demo + Q&A

### The Demo (Using SPICE)

```
YOU: "Hey everyone, this sprint I worked on improving the payment
     validation response time. Let me walk you through it.

     SITUATION: Our validation service was hitting 800ms P90 latency,
     which was causing timeouts for downstream services and impacting
     the checkout experience.

     PLAN: We decided to introduce an in-memory caching layer for
     validation rules, with event-driven invalidation to keep the
     cache fresh.

     [Share screen]

     IMPLEMENTATION: Let me show you. Here's a transaction going
     through the new flow... you can see the response comes back
     in 115ms. Before the change, this same request was taking 800ms.

     Here are our metrics from the last 3 days since deployment:
     - P50: 45ms (was 400ms)
     - P90: 120ms (was 800ms)
     - P99: 180ms (was 1.2s)

     CHALLENGES: The trickiest part was cache invalidation. When a
     rule changes in the database, we needed the cache to update
     within seconds, not minutes. We solved this with CDC events
     published to Kafka.

     ENDING: Next steps — we're extending this pattern to the fraud
     check pipeline. Any questions?"
```

---

### The Q&A

#### Question 1: The "How" Question (Easy)
```
STAKEHOLDER: "How does the cache invalidation work exactly?"

YOU:         "Good question. When a rule is updated in the database,
             a Change Data Capture event is published to a Kafka topic.
             Our cache consumer picks up the event and refreshes only
             the affected rules in Redis. The entire update happens
             within 2-3 seconds."
```

#### Question 2: The "What If" Question (Medium)
```
STAKEHOLDER: "What happens if Kafka goes down? Will the cache serve
             stale data?"

YOU:         "That's something we thought about. We have a TTL of
             5 minutes on all cached entries — so even if Kafka goes
             down, the cache will naturally refresh from the database
             within 5 minutes. For critical rules, we also have a
             manual cache flush endpoint."
```

#### Question 3: The Challenge Question (Hard)
```
STAKEHOLDER: "Why didn't you just use database connection pooling
             to reduce latency instead of adding a cache layer?"

YOU:         "Fair point. We did consider that. Connection pooling
             would've reduced the overhead, but the fundamental
             issue was the number of queries per request — each
             validation was hitting the DB. Even with pooling, we'd
             be at 300-400ms. The cache eliminates the DB call
             entirely for the hot path, which is why we saw a 6x
             improvement rather than a 2x improvement."
```

#### Question 4: The "I Don't Know" Question
```
STAKEHOLDER: "Have you tested how this performs under 10x traffic?"

YOU:         "We've load-tested at 3x current traffic and it held
             well. I haven't specifically tested at 10x yet — that's
             a great point. Let me run that test this sprint and
             share the results. Want me to Slack you when I have
             the numbers?"
```

#### Question 5: The Left-Field Question
```
STAKEHOLDER: "Does this comply with our data residency requirements?"

YOU:         "Honestly, I'm not sure about the specifics of the data
             residency policy for cached data. I'll check with the
             compliance team and get back to you by end of day
             tomorrow. Good catch."
```

---

## Q&A Response Frameworks

### For Questions You Know the Answer To:
```
Pattern: [Acknowledge] → [Answer directly] → [Support with detail]

"Good question. [Answer]. The reason is [context]."
```

### For Questions You Partially Know:
```
Pattern: [Share what you know] → [Acknowledge the gap] → [Commit to follow up]

"From what I know, [partial answer]. I'd want to verify [gap] before
committing to that fully. Let me follow up by [date]."
```

### For Questions You Don't Know:
```
Pattern: [Acknowledge] → [Be honest] → [Offer next step]

"That's a great question. I don't have the answer right now,
but I'll investigate and follow up after the meeting."
```

### For Challenging/Hostile Questions:
```
Pattern: [Stay calm] → [Validate their concern] → [Re-frame constructively]

"That's a valid concern. Here's how I think about it — [re-frame].
But I'm open to exploring alternatives if the team feels differently."
```

---

## Practice Instructions

### AI Roleplay
```
I just gave a demo about [YOUR_TOPIC] at NAB. Now I'm in the Q&A.
Play 5 different audience members asking increasingly tough questions.
After each of my answers:
1. Rate my confidence (1-10)
2. Fix any awkward phrasing
3. Give me a more polished version of my answer
4. Tell me if I sound defensive, nervous, or confident
```

### Partner Practice
Find a colleague and ask them to:
1. Listen to your 3-minute demo
2. Ask you 5 unprepared questions
3. Give you honest feedback on your answers

### Solo Practice
1. Write down 10 questions someone could ask about your work
2. Answer each one out loud. Record yourself.
3. For questions 8, 9, 10 — make them HARD. Practice saying "I don't know."

---

## Common Q&A Mistakes

| Mistake | Better |
|---------|--------|
| Rambling answer (2+ minutes) | Answer in 30-60 seconds. Ask "Did that answer your question?" |
| Getting defensive | "That's a fair point" + re-frame |
| Faking knowledge | "I'd need to check on that" — honesty is respected |
| Saying "that's a good question" every time | Only say it once. Otherwise just answer. |
| Not repeating the question | In large groups, repeat: "So the question is..." |
| Ending with "does that make sense?" (nervous) | End with your answer. Pause. Let them respond. |

---

## Emergency Phrases for Q&A

Keep these in your back pocket:

```
"Let me think about that for a moment..."     [buys time]
"Can you clarify what you mean by [X]?"        [buys time + shows listening]
"That's outside the scope of today, but..."    [redirects politely]
"Let me take that offline with you."           [defers gracefully]
"I think [colleague] might have more insight." [delegates appropriately]
```
