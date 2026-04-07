# 🎤 Presentations & Demos Playbook

> *A demo isn't showing your screen. It's telling the story of the problem you solved.*

---

## The 3 Types of Presentations You'll Give at NAB

| Type | Duration | Audience | Goal |
|------|----------|----------|------|
| **Sprint Demo** | 3-5 min | Your team + stakeholders | Show what you built this sprint |
| **Tech Talk** | 10-20 min | Engineers | Explain something technical deeply |
| **Business Update** | 5-10 min | Leadership / cross-team | Show impact and progress |

---

## The Demo Formula: SPICE

Every great demo follows this formula:

```
S — Situation:  What was the problem/context?          (30 sec)
P — Plan:       What approach did we take?              (30 sec)
I — Implementation: Show it working (the actual demo)   (2-3 min)
C — Challenges: What was hard? What did you learn?      (30 sec)
E — Ending:     What's next? Questions?                  (30 sec)
```

### Example: Sprint Demo

```
S: "So this sprint, the team was tasked with improving the payment
    validation response time. Our P90 latency was sitting at 800ms,
    which was causing timeouts for downstream services."

P: "We decided to move the validation logic from a synchronous
    database call to an in-memory cache with a 5-minute TTL."

I: [Share screen] "Let me show you how it works now..."
   [Walk through the flow]
   "And here are the metrics — we went from 800ms to 120ms P90."

C: "One challenge was handling cache invalidation for real-time
    rule updates. We solved that with an event-driven approach
    using Kafka."

E: "Next steps: we're extending this to the fraud check pipeline.
    Any questions?"
```

---

## Presentation Preparation Checklist

### 1 Day Before
- [ ] Write down your SPICE outline
- [ ] Prepare your demo environment (test data, clean screen)
- [ ] Practice out loud once (time yourself)
- [ ] Prepare for 3 likely questions

### 1 Hour Before
- [ ] Close unnecessary tabs and notifications
- [ ] Test screen sharing
- [ ] Have your demo flow written on a sticky note beside your screen
- [ ] Take 5 deep breaths

### During the Presentation
- [ ] Speak 20% slower than you think you should
- [ ] Make eye contact (in person) or look at the camera (virtual)
- [ ] Pause after key points
- [ ] Don't read from slides — talk to the audience

---

## How to Handle Common Presenting Fears

### "What if I forget what to say?"

**Solution**: Have a **one-page cheat sheet** with your SPICE outline. Glance at it if you need to. Nobody cares. Even seasoned presenters use notes.

Recovery phrases:
```
"Let me take a step back..."
"The key thing I want to highlight is..."
"Going back to the main point..."
```

### "What if my demo breaks?"

**Solution**: Always have a **backup plan**:
- Screenshots of the working feature
- A pre-recorded video (even a 30-second one)
- A prepared explanation: *"The demo environment is acting up, but let me walk you through what it does..."*

**Remember**: Demos break for EVERYONE. How you handle it is what people remember.

### "What if someone asks a question I can't answer?"

**Solution**: This is completely normal and acceptable:
```
"Great question. I don't have the answer off the top of my head —
let me look into it and get back to you."

"I'd need to check on that. Can I follow up after the meeting?"

"That's a good point — [colleague], do you have more context on this?"
```

### "What if people look bored?"

**Solution**: 
- Ask a question: *"Has anyone run into this kind of issue before?"*
- Share something surprising: *"What surprised us was..."*
- Speed up if you're going too slow, or skip ahead to the interesting part

---

## Slide Design Tips (When You Need Slides)

### The 1-6-6 Rule
- **1** idea per slide
- **6** words max per bullet
- **6** bullets max per slide

### Good Slides vs Bad Slides

```
❌ Bad Slide:
┌─────────────────────────────────────────────────┐
│ Payment Validation Service Improvements         │
│                                                 │
│ • We identified that the payment validation     │
│   service was experiencing high latency due to  │
│   synchronous database calls that were taking   │
│   too long and causing timeouts for downstream  │
│   services. The P90 latency was 800ms which     │
│   was above our SLA of 500ms...                 │
│   [3 more paragraphs]                           │
└─────────────────────────────────────────────────┘

✅ Good Slide:
┌─────────────────────────────────────────────────┐
│ Payment Validation: 6x Faster ⚡                │
│                                                 │
│        800ms ──────→ 120ms                      │
│        (P90 Latency)                            │
│                                                 │
│   Solution: In-memory cache + event-driven      │
│             invalidation                        │
└─────────────────────────────────────────────────┘
```

**The slide supports your story — it doesn't replace it.**

---

## Voice & Body Language

### Voice

| Problem | Fix |
|---------|-----|
| Speaking too fast | Consciously slow down. Pause between sentences. |
| Monotone voice | Emphasize key words. Vary your pitch. |
| Too quiet | Project from your diaphragm. Pretend you're talking to the person in the back row. |
| Filler words (um, like) | Replace with a pause. Silence is powerful. |

### Body Language (In-Person)

| Do | Don't |
|----|-------|
| Stand tall, shoulders back | Slouch or lean on the table |
| Use hand gestures naturally | Keep hands in pockets |
| Make eye contact with different people | Stare at your screen |
| Move with purpose | Pace nervously |
| Smile when appropriate | Look tense |

---

## Practice Routine for Presentations

### The Mirror Method
1. Stand in front of a mirror
2. Deliver your presentation
3. Watch your body language
4. Notice your filler words
5. Repeat 3 times

### The Recording Method
1. Record yourself on your phone (video)
2. Watch it back
3. Note: pace, filler words, eye contact, energy
4. Improve and record again

### The Buddy Method
1. Find a colleague who also wants to practice
2. Present to each other
3. Give honest feedback
4. Iterate

---

## 🎯 Presentation Milestones

| Milestone | Target | Timeline |
|-----------|--------|----------|
| Deliver standup confidently | Every day | Week 1-2 |
| Demo a feature to your team | 3-5 min demo | Month 1 |
| Present in sprint review | 5 min with stakeholders | Month 2 |
| Give a tech talk | 15 min | Month 3 |
| Present to leadership | 10 min with data | Month 4 |
| Speak at a company event | Any format | Month 6 |

---

**Next → [Company Events](company-events.md)** 🚀
