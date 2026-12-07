---
tags:
---
Date: 2026-12-03 : 18:56
***
## 📖 Notation Glossary

| Symbol / Term                                                                   | Meaning                                                                                                      |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| conditional belief                                                              | beliefs expressed as a if-then statement                                                                     |
| only believing                                                                  | only the things that are in my conditional knowledge base are believed                                       |
| sensing                                                                         | all the worlds that disagree with the actual world on the value of a specific formula are deemed impossible. |
| standard names                                                                  | unique identifiers of all individuals                                                                        |
| $[t]\alpha$                                                                     | $\alpha$ holds after action $t$.                                                                             |
| $\square\alpha$                                                                 | $\alpha$ holds after any sequence of actions                                                                 |
| $\mathbf{B}(\alpha\implies\beta)$                                               | it is believed that if $\alpha$ is true, then presumably $\beta$ is true.                                    |
| $\mathbf{O}\{ \phi_{1} \implies \psi_{1}, \dots, \phi_{m} \implies \psi_{m} \}$ | the conditions $\phi_{i}\implies \psi_{i}$ are all that are believed.                                        |
| $w\gg n$                                                                        | progression of the world $w$ by the action standard name $n$                                                 |
| $\alpha_{t}^x$                                                                  | a formula $\alpha$ where all the $x$ are substiututed by $t$                                                 |

---
## 🗓️ Daily Plan & Checklist
### Week 1 — Orientation & Foundations
- [x] **Day 1 (today):** Abstract + §1 Introduction → 3 core ingredients + regression/progression duality
- [x] **Day 2:** §2.1 (situation calculus, ES, sensing vs. revision); skim §2.2–2.3 for names
- [ ] **Day 3:** §3.1 Syntax (Defs 1–3); redraw vocabulary table + grammar rules
- [ ] **Day 4:** §3.2 Semantics — first pass (shape only: worlds, spheres, plausibility)
- [ ] **Day 5:** §3.2 Semantics — second pass (conditional belief, only-believing definitions)
- [ ] **Day 6:** §3.3–3.4 + unique-model property; why only-believing replaces Reiter's closure

### Week 2 — Core Machinery
- [ ] **Day 7:** §4 action theories, informing actions vs. classical sensing
- [ ] **Day 8:** §4 belief projection problem formalized (write the entailment question yourself)
- [ ] **Day 9–10:** §5 Regression — Theorems 27–28; proof *ideas* not every step
- [ ] **Day 11:** §5 re-derive one regression example yourself
- [ ] **Day 12:** Buffer/review Week 1–2 notes

### Week 3 — Progression & Comparison
- [ ] **Day 13–14:** §6 Progression (only-believing-based update; compare with regression)
- [ ] **Day 15:** §7 Comparison with AGM, Darwiche–Pearl, van Benthem → comparison table
- [ ] **Day 16:** §7 nested conditionals / uniformity (Property 15); *why* this semantics
- [ ] **Day 17–18:** Re-read §5–6 with comparison in mind; list open questions

### Week 4 — Consolidation
- [ ] **Day 19:** Re-read Introduction + Conclusion against current understanding
- [ ] **Day 20:** Write 1-page "explain to a colleague" summary from memory
- [ ] **Day 21:** Revisit hardest section (§3.2 or §5); fill gaps
- [ ] **Day 22:** Re-skim related work; now judge the claims
- [ ] **Day 23:** Write 3–5 open research questions (e.g., FO-definability of progression w/ conditionals)
- [ ] **Day 24:** Final review → one-page cheat sheet of definitions/theorems

---

## 🧠 Layer 1 — Running Margin Notes
> While reading: for each definition/theorem, paraphrase in ONE sentence.
> *What problem does it solve? What breaks without it?*

### 1 Introduction
- **Progression**: Check if formula is true after some actions.
- **Types of change**: Physical (real world). Epistemic (what the agent believes.)
- **Belief Revision**: Solve inconsistencies in what an agent knows, via dropping as little as possible old beliefs.
- **Belief Projection Problem**: What the agent beliefs after actions make some change.
- **Ways of Approaching the Belief Projection Problem**: 
	- **Regression**: 
	- **Progression**: Apply effect of action to KB and check new KB with the query. (Computationally expensive)
- **Beliefs**:
	- **How are they expressed?**: Using *conditional belifs* (if then statement).
	- **Only-Believing**: Only what is in our *conditional knowledge base* is what the agent believes.

### 2 Related Work
- The problem of considering may worlds is considered by Lakemeyer and Levesque in **Epistemic Situation Calculus $\mathcal{ES}$**. In $\mathcal{ES}$ a **knowledge base** is all an agent knows.
- Reiter proposed **Basic Action Theories** in order to solve frame problem and projection problem.
- **Sensning**: All the worlds that disagree with the actual world on the value of a specific formula are deemed impossible.
- **AGM Postulates**: Seminal work on belief revision.
- **Darwiche-Pearl Postulates**: Iterated revision.
- **Revision Operators**: Beacuse Iterated Revision is an open problem, there are many revision operators like: 1) Natural Revision. 2) Lexicographic Revision. 3) Restrained Revision 4) Irrevocable Revision 5) Darwiche-Pearl Operator.
- **When to Choose Which Revision Operator?** A theory proposed by H. Rott tells us.

### 3 The Logic $\mathcal{ESB}$
#### 3.1 Syntax
- **Definition 1**: The language has things like standard names (unique identifiers of all individuals), first order variables, function symbols, predicate symbols & connectives.
- **Definition 2**: Terms can be: 1) Object 2) Action. They are formed from first-order variables, standard names and function symbols.
	- **Object Term**: $g(t_{1}. \dots, t_{k})$ where $g$ is object function symbol, $t_{i}$ are terms.
	- **Action Term**: $A(t_{1}. \dots, t_{k})$ where $A$ is object function symbol, $t_{i}$ are terms. Example: $unbox(^{\#}5)$ is *action standard name*, but $unbox(\text{gift})$ because gift is an object constant, is *action term*.
- **Important Notation**:
	- $[t]\alpha$: $\alpha$ holds after actiom $t$
	- $\square\alpha$: $\alpha$ holds after any sequence of actions.
	- **Conditional Belief**: $\mathbf{B}(\alpha\implies\beta)$: It is believed that if $\alpha$ is true, then presumably $\beta$ is true.
	- **Only-Belief**: $\mathbf{O}\{ \phi_{1} \implies \psi_{1}, \dots, \phi_{m} \implies \psi_{m} \}$: The conditions $\phi_{i}\implies \psi_{i}$ are all that are believed.
	- $\mathbf{B}\alpha$: Is $\mathbf{B}(\text{TRUE}\implies\alpha)$ or "$\alpha$ is believed".
	- $\mathbf{K}\alpha$: Is $\mathbf{B}(\neg\alpha\implies \text{FALSE})$ or "$\alpha$ is known".
	- **Order of Operations (from first to last)**: $\land$, $\lor$, $\square$
	- **Free Variables are Universally Quatified**: Example:
		- $\square[a]Broken(y)\equiv Broken(y) \lor InBox(y) \land Fragile(y)\land a=dropbox$
		- $\forall a \forall y \square (([a]Broken(y)) \equiv (Broken(y) \lor (InBox(y) \land Fragile(y)) \land (a = dropbox)))$
	- $\alpha_{t}^x$: a formula $\alpha$ where all the $x$ are substiututed by $t$

#### 3.2 Semantics
- **Key Ingredient of Semantics**: WORLDS.
- World gives a 1) standard name to each primitive term 2) truth value to each primitive atom.
- A world is a function. 
	- $w: \text{primitive object terms}\to \text{standard names}$
	- $w: \text{primitive rigid atoms}\to \{ 0, 1 \} \text{ (truth values)}$
	- $w: \text{primitive fluent atoms} \times \text{action sequence}\to \{ 0, 1 \} \text{ (truth values)}$
- **Progression**: $w \gg n$ the world $w$ is progressed by the action standard name $n$.
- **Example**:
	- Plain Words: $^{\#}5$ is the gift, is fragile, is not broken and brakes after dropbox.
	- Our language: $w[\text{gift}]=^{\#}5$, $w[Fragile(^{\#}5)]=1$, $w[Broken(^{\#}5)]=0$, $w[Broken(^{\#}5), \langle dropbox \rangle]=1$
	- Progressing $w$ by dropbox: $(w\gg dropbox)[Broken(^{\#}5), \langle\rangle]=1$
- **Entailment And Worlds**
	- 

#### 3.3 Conditional Beliefs
- …

#### 3.4 Only-Believing
- Unique-model property: …

### 4 Action Theories & Projection
- Informing vs. sensing: …
- Projection problem: …

### 5 Regression
- Theorem 27: …
- Theorem 28: …
- Proof idea: …

### 6 Progression
- …

### 7 Comparison
- …

---

## 📝 End-of-Week Reviews

### Week 1 Review
- Biggest insight:
- Biggest confusion:
- What I'd re-read:

### Week 2 Review
- Biggest insight:
- Biggest confusion:
- What I'd re-read:

### Week 3 Review
- Biggest insight:
- Biggest confusion:
- What I'd re-read:

### Week 4 Review / Final Cheat Sheet
- **ESB in one sentence:**
- **Regression in one sentence:**
- **Progression in one sentence:**
- **Two revision schemes in one sentence:**
- **Top 3 theorems to remember:**
  1.
  2.
  3.
- **Open questions / future work:**
  - 
  - 
  - 

---

## ✅ End-of-Month Self-Test (from memory, no paper)
- [ ] Define conditional belief and only-believing.
- [ ] Explain weak vs. strong revision with an example.
- [ ] State the belief projection problem formally.
- [ ] Sketch regression for one action.
- [ ] Sketch progression for one action.
- [ ] Explain why informing ≠ sensing.
- [ ] Name 3 differences from AGM / van Benthem.
- [ ] Give 2 open problems.

---

## 📚 Optional Extra
**"Questions for the authors" list** — keep updating even past Day 24. Formulating precise questions = strongest signal you understand the paper's boundaries.