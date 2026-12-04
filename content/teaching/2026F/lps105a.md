---
title: "LPS 105A/205A: Set Theory and Mathematical Reasoning"
term: "Fall 2026"
description: "Set theory and mathematical proof, Fall 2026 at UC Irvine. Class schedule and resources on writing proofs."
collapsible: true
expanded: []
---

Also PHIL 105A/205A and LSCI 145A. Tuesday and Thursday, 11:00–12:20, SSPA 1165.
Office hours by appointment, in SST 759 or online.

Each week we will work through one section of the class notes (which I will be editing and updating over the course of the term). I'll make sure the newest version is always available here. It will be helpful to read through the notes in advance of the week that we go over them - especially for the week of your in-class presentation.

Each week, six students will each present one of the exercises from that section at the board during class, and every student will choose one exercise from that section to write up in LaTeX (see below) as a homework assignment (turned in [on Gradescope](https://www.gradescope.com/courses/1406284)). These exercises range in complexity, and I encourage you to choose ones that are the appropriate level of challenge for you.

At the beginning of the term, each student should pick one day from weeks 1-5, and one day from weeks 6-10, to do a presentation. We will meet to talk about which specific exercise you will pick as the dates get closer.

[Class notes (PDF, version of 3 December 2026)](/teaching/2026F/lps105a/set-theory-notes.pdf){: .button }
[Exercises only (PDF, version of 3 December 2026)](/teaching/2026F/lps105a/set-theory-exercises.pdf){: .button }

The notes and exercises now end with a Section 11 of bonus topics.
{: .note }


## Class schedule

#### Part I: Informal set theory

- **Week 0** (9/24): Sets as the meanings of words
- **Week 1** (9/29, 10/1): Sets and numbers
    - Presenters:
        - Tuesday: Li Xin (1.1), Neela (1.2), Jared (1.3)
        - Thursday: Maria (1.4), Basil (1.5), Josh (1.6)
- **Week 2** (10/6, 10/8): Well-orderings, countable vs uncountable infinities
    - Presenters:
        - Tuesday: Michael F (2.1), Zoe (2.2), Edmund (2.3)
        - Thursday: Walter (2.4)
- **Week 3** (10/13, 10/15): Many countably infinite sets
    - Presenters:
        - Tuesday: Melisa (3.1), Elisander (3.2)
        - Thursday: Emily (3.3), Ziye (3.4)
- **Week 4** (10/20, 10/22): Comparing the real numbers and the power set of the natural numbers
    - Presenters:
        - Tuesday: Haleigh (4.1)
        - Thursday: Ziyuan (4.2), Mabel (4.3), Diana (4.4), Vanessa (4.5), Yubin (4.6)
- **Week 5** (10/27, 10/29): The Axiom of Choice, the paradoxes
    - Presenters:
        - Tuesday: Michael G (5.1), Matthew (5.2), Roniya (5.3)
        - Thursday: Hovhannes (5.4), Damon (5.5)
        - (Still needed for part I: Caitlyn)

#### Part II: Formal axiomatic set theory

- **Week 6** (11/3, 11/5): The formal language, and the "small" axioms: Extensionality, Pairing, Union, and Empty Set
    - Presenters:
        - Tuesday: Zoe (6.1), Basil (6.3), Ziyuan (6.5)
        - Thursday: Jared (6.6)
- **Week 7** (11/10, 11/12): The "medium" axioms: Power set, (Foundation), and Separation
    - Presenters:
        - Tuesday: Joshua (7.1), Li Xin (7.2), Melisa (7.3)
        - Thursday: Walter (7.4), Elisander (7.5), Matthew (7.6)
- **Week 8** (11/17, 11/19): Infinity, and operations on natural numbers
    - Presenters:
        - Tuesday: Maria (8.2)
        - Thursday: Vanessa (8.3), Emily (8.4), Yubin (8.5), Haleigh
- **Week 9** (11/24, Thanksgiving): Well-orderings, ordinals, and Replacement
    - Presenters:
        - Tuesday: Edmund (9.1), Michael F (9.2), Roniya (9.4)
        - Thursday: no class (Thanksgiving)
- **Week 10** (12/1, 12/3): The Well-Ordering Theorem, cardinals, the Continuum Hypothesis and further topics
    - Presenters:
        - Tuesday: Mabel (9.5), Damon (9.6)
        - Thursday: Michael G (9.7), Neela (10.1), Diana (10.2)
        - (Still needed for Part II: Caitlin, Haleigh, Ziye, Hovhannes)

## Goals and assignments

There are two main goals for this class:

- Develop some skills of mathematical proof (both written and verbal)
- Learn some basic set theory (both informal and formal)

You will learn both of these things by doing them.

Every week, you will write up the proof of one result we have gone over in
class, and turn in the written version on Gradescope. I will give many choices
each week of which result to write up - I encourage you to choose one that will
provide an appropriate challenge for you, whether that's getting precise on
concisely writing up a simple proof, or managing the organization of a more
complex proof.

Roughly half of the class time on every day after the first will consist of
student presentations of mathematical results. Everyone should sign up to do
one of these presentations in Part I and one of these presentations in Part II.
I'll be happy to meet with you in the days leading up to your presentations to
ensure that you've figured out how your result works, and give some feedback on
effectively presenting it.

Your final grade will primarily be based on completing all of these written and
in-class proofs, with only slight modifications for quality.

## LaTeX

One additional skill you will learn in this class is the LaTeX typesetting system. It is
absolutely standard in mathematics, and very commonly used in many areas of
linguistics, philosophy, computer science, and other disciplines as well. The
easiest way to use it is at [Overleaf](https://www.overleaf.com/). Trefor Bazett
has [some](https://www.youtube.com/watch?v=Jp0lPj2-DQA)
[videos](https://www.youtube.com/watch?v=cI0gGcYOkiI) to help get started. You
can also [download it to install](https://tug.org/begin.html) on your own
computer for free. Warning: the default package is several gigabytes, because
it includes files for every extension any mathematician, philosopher, linguist,
computer scientist, or other has written, some of which might be relevant for
some of your work in future.

Here is a template you can use for your weekly write-ups. Paste it into a new
Overleaf project, and change the title and author to the exercise number and
your name. The two paragraphs show how LaTeX treats spaces and line breaks, and
how to write mathematics.

```latex
\documentclass[letterpaper]{article}
\usepackage{amsmath,amssymb}

\title{Exercise 0.0}
\author{Kenny Easwaran}

\begin{document}
\maketitle

In \LaTeX{} you can just type sentences ordinarily,
with a few commands for special symbols.
Any number of spaces,    or a single return
just produces a space in the output.
But a blank line starts a new paragraph.

Mathematical symbols go within dollar signs (\$, typed as \textbackslash\$
if you want the actual symbol to appear), like this.
Let $\mathbb{N}=\{0,1,2,\dots\}$ be the set of natural numbers,
and $\mathbb{E}=\{0,2,4,\dots\}$ be the set of non-negative even integers.
Then $\mathbb{E}\subseteq\mathbb{N}$
because for every $x\in\mathbb{E}$, $x\in\mathbb{N}$.

\end{document}
```

## Resources on writing proofs

#### Videos about proof by induction

- [Khan Academy](https://www.youtube.com/watch?v=wblW_M_HVQ8) — straightforward video showing how to prove that the sum of the first *n* natural numbers is *n*(*n*+1)/2
- [Kimberly Brehm](https://www.youtube.com/watch?v=vuM3kkwINZw) — slightly longer video beginning with the general theory of mathematical induction (and why it works for integers, but not rationals or reals), then using it to prove that the sum of the first *n* odd numbers is *n*², plus her video on [strong induction](https://www.youtube.com/watch?v=-vJhahLdmLI)
- [Trefor Bazett](https://www.youtube.com/watch?v=GdM_iA1Zek4) — the same result as the Khan Academy one, with a general "ladder" metaphor, plus his video on [strong induction](https://www.youtube.com/watch?v=rfA0h9udl7E)
- [Zach Star, "What does mathematical induction really look like?"](https://www.youtube.com/watch?v=5Hn8vUE3cBQ) — shows visually how induction works for various geometric examples, including the Towers of Hanoi and dominoes
- [EH, "Introduction to strong induction"](https://www.youtube.com/watch?v=CyVyq28i7B8) — a helpful example proof where strong induction is essential
- [AfterMath, "Induction, weak and strong"](https://www.youtube.com/watch?v=0qhs-kPT4Bg) — one video covering both concepts

#### Proofs without words

- [Examples from Arindam Khan, on Quora](https://qr.ae/p2P7iA)
- Robin Miller, ["On Proofs Without Words"](https://www.whitman.edu/documents/academics/majors/mathematics/Miller.pdf) (2012) — what it takes for a diagram to constitute a proof without words

#### On the nature of proof

- Keith Weber and [Fenner Tanswell](https://fennertanswell.com/), ["Instructions and recipes in mathematical proofs"](https://link.springer.com/article/10.1007/s10649-022-10156-2) (2022) — points out that mathematical proofs, like recipes for cooking, are usually written in the imperative mood, telling the reader what to do, see, or notice
- Fenner Tanswell and Matthew Inglis, ["The Language of Proofs"](https://link.springer.com/referenceworkentry/10.1007/978-3-030-19071-2_50-1) (2023) — a more detailed study of the specific verbs used in mathematics, particularly "let", "consider", "assume", "denote", "note", "define", "suppose", "recall", "write", "take", "choose", "fix", and "observe"
- Kenny Easwaran, ["Probabilistic Proofs and Transferability"](/papers/probabilistic-proofs-transferability.pdf) (2009) — argues that the point of a mathematical proof is not to get the reader to trust the author, but to give the reader a way to produce their own knowledge of the result
- Kenny Easwaran, ["Rebutting and Undercutting in Mathematics"](/papers/rebutting-undercutting-math.pdf) (2015) — argues that although published mathematical proofs are not infallible, they are expected to reach a level of detail at which a counterexample would show which step went wrong
- Yehuda Rav, ["Why Do We Prove Theorems?"](https://academic.oup.com/philmat/article/7/1/5/1430602) (1999) — a classic paper arguing that the point of proofs is not just to provide knowledge of the result but to develop methods and techniques for other applications
- Lewis Carroll, ["What the Tortoise Said to Achilles"](https://academic.oup.com/mind/article/IV/14/278/1046872) (1895) — a classic paper making the case that what matters for understanding a proof is not knowledge of the statement of an argument, but an ability to follow it

## Resources on set theory

- Trefor Bazett's [discrete maths videos](https://www.youtube.com/playlist?list=PLHXZ9OQGMqxersk8fUxiUMSIx0DBqsKZS)
- Antonio Montalbán's [set theory class videos](https://www.youtube.com/playlist?list=PLjJhPCaCziSQyON7NLc8Ac8ibdm6_iDQf)
- José Ferreirós, ["The Early Development of Set Theory"](https://plato.stanford.edu/entries/settheory-early/), *Stanford Encyclopedia of Philosophy*
