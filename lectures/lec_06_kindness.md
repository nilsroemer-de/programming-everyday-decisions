---
title: 'Lecture VI: Computational Kindness'
subtitle: 'Programming: Everyday Decision-Making Algorithms'
format:
  revealjs:
    footer: ' {{< meta title >}} | Dr. Nils Roemer | [Home](lec_06_kindness.qmd)'
    output-file: lec_06_presentation.html
---


## Today in one sentence

<span class="statement">The best algorithms don't just solve a problem, they make life easier for the people around us.</span>

<span class="eyebrow">Why it matters</span>

"When works for you?" sounds polite but hands the work to the other person. Proposing two concrete slots is kinder. Companies face the same question at scale: how to design processes and products that are easy for customers and colleagues.

## Roadmap

1.  <span class="roadmap-item future">Looking back: five ideas for better decisions</span>
2.  <span class="roadmap-item future">Computational kindness: make it easy for others</span>
3.  <span class="roadmap-item future">Looking ahead: where to go from here</span>

# <span class="flow">Looking back: five ideas for better decisions</span>

## Which idea helps here?

<span class="question">Question:</span> **Which idea from this course helps?**

| Situation | Idea |
|:---------------------------------------------|:-------------------------|
| You sell a used company van. Each offer is only valid today: accept it or wait for a better one? | <span class="fragment" fragment-index="1">**Optimal stopping:** Look first. Then leap.</span> |
| <span class="fragment" fragment-index="2">Your long-time supplier is reliable. A new one promises better prices. Who gets the next order?</span> | <span class="fragment" fragment-index="3">**Explore and exploit:** Explore early. Exploit late.</span> |
| <span class="fragment" fragment-index="4">The pick area next to the dispatch is full. Which products stay, which go to the back?</span> | <span class="fragment" fragment-index="5">**Caching:** What you used last, you'll need next.</span> |
| <span class="fragment" fragment-index="6">Ten customer orders, one machine. Which one do you produce first?</span> | <span class="fragment" fragment-index="7">**Scheduling:** First choose your goal. Then choose your order.</span> |
| <span class="fragment" fragment-index="8">The plan says 21 days. The customer wants a firm date. How sure can you be?</span> | <span class="fragment" fragment-index="9">**Randomness:** When you can't calculate it, simulate it.</span> |

# <span class="flow">Computational kindness: make it easy for others</span>

## Roadmap

1.  <span class="roadmap-item done">Looking back: five ideas for better decisions</span>
2.  <span class="roadmap-item current">Computational kindness: make it easy for others</span>
3.  <span class="roadmap-item future">Looking ahead: where to go from here</span>

## Which message would you rather get?

**A:** "Let's meet next week. When works for you?"

**B:** "Can you do Tuesday at 1 pm or Thursday at 10 am?"

<span class="question">Question:</span> **Which one, and why?**

- A sounds polite, but it hands the work to you
- B does the thinking for you: you only have to say yes or no
- The authors of our book tried it: people said yes more often to a concrete slot than to "a convenient time this week"[^1]

## "I'm flexible"

"I'm flexible."  
"Whatever you like."  
"Anything is fine."

<span class="question">Question:</span> **What is the problem with these answers?**

- They push the thinking back to the other person
- Kinder: say what you prefer, or at least rule something out
- In a group: everyone crosses out their least favorite option

This is **computational kindness**: make the problem easy for the other person.

## Kindness can be built in

Some designs take the decision away:

- **A parking garage as a spiral:** one way up, take the first free space. No searching, no deciding.
- **A display at the bus stop:** "next bus in 10 minutes". You decide once, instead of wondering every minute.

Computational kindness is also a design principle.[^2]

## Kindness in real life

- **You:** propose two options and a deadline: "If I don't hear from you by Friday, I'll book the first one."
- **Companies:** a delivery window instead of "sometime tomorrow"
- **Companies:** live tracking, so customers don't have to keep checking

Good service is often just computational kindness.

# <span class="flow">Looking ahead: where to go from here</span>

## Roadmap

1.  <span class="roadmap-item done">Looking back: five ideas for better decisions</span>
2.  <span class="roadmap-item done">Computational kindness: make it easy for others</span>
3.  <span class="roadmap-item current">Looking ahead: where to go from here</span>

## Six more ideas in the book

| Idea         | Everyday question                       |
|:-------------|:----------------------------------------|
| Sorting      | Is it worth tidying up?                 |
| Bayes's rule | How long will this still last?          |
| Overfitting  | When is thinking less better?           |
| Relaxation   | What if I ignore one rule for a moment? |
| Networking   | How often should I try again?           |
| Game theory  | What will the others do?                |

Each one has its own chapter.[^3]

## Keep programming

- The best way to keep learning is to keep programming
- In your studies, your thesis, your job
- **[Advent of Code](https://adventofcode.com/):** twelve small programming puzzles, one per day from 1 to 12 December, free of charge

It is running right now.

## What we covered

<span class="eyebrow">Looking back: five ideas for better decisions</span>

Optimal stopping, explore and exploit, caching, scheduling and randomness give you a toolkit for everyday decisions.

<span class="eyebrow">Computational kindness: make it easy for others</span>

Good decisions save effort. The kindest ones save effort for others.

<span class="eyebrow">Looking ahead: where to go from here</span>

The book has six more ideas, and the best way to keep learning is to keep programming.

## Why it matters

"When works for you?" sounds polite but hands the work to the other person. Proposing two concrete slots is kinder. Companies face the same question at scale: how to design processes and products that are easy for customers and colleagues.

## 

Make it easy for others.

## That's it for the lecture series!

- We have covered the basics of Python and six ideas for better decisions
- Thank you for a great course
- All the best for your studies and your career!

## Now it's your turn: final projects

**5 minutes per team**

1.  The problem, on one slide
2.  Live demo
3.  One thing that worked well with AI, one that didn't

While one team presents, the next team gets ready.

# <span class="flow">Literature</span>

## Interesting literature to start

- Christian, B., & Griffiths, T. (2016). Algorithms to live by: the computer science of human decisions. First international edition. New York, Henry Holt and Company.[^4]

## Books on Programming

- Downey, A. B. (2024). Think Python: How to think like a computer scientist (Third edition). O'Reilly. [Free online](https://greenteapress.com/wp/think-python-3rd-edition/)
- Elter, S. (2021). Schrödinger programmiert Python: Das etwas andere Fachbuch (1. Auflage). Rheinwerk Verlag.

> **Note**
>
> Think Python is free online and a great start. Schrödinger programmiert Python is a playful alternative in German.

## More Literature

For more interesting literature, take a look at the [literature list](../general/literature.qmd) of this course.

[^1]: Christian & Griffiths (2016), Conclusion.

[^2]: Christian & Griffiths (2016), Conclusion.

[^3]: Christian & Griffiths (2016), chapters 3, 6, 7, 8, 10 and 11.

[^4]: The main inspiration for this lecture. We have read it and discussed it in depth, always wanting to translate it into a course.
