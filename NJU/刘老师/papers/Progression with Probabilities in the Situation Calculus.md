---
tags:
  - propositional-logic
  - first-order-logic
  - situation-caluclus
  - markov-network
  - probabilistic-knowledge-base
  - knowledge-base
  - second-order-logic
  - successor-state-axiom
---
opate: 2026-10-29 : 17:25
***
## How to Read
### First read
- Abtract + Section 1
- Section 2.2
- Section 3.1 + 3.2
- Section 4.1
- Section 4.2
- Section 4.2's final paragraph + Section 5

## Prerequisites
- [[Propositional Logic]]
- [[First Order Logic]]
- [[Situation Calculus]]
- [[Markov Networks]]

## Remarks
### Section 2.2
#### Definition: Basic Action Theory
Given a set of fluents $\mathcal{F} = \{ F_{1}, \dots, F_{n} \}$ a a BAT $\Sigma$ has:
- **Initial Theory $\Sigma_{0}$**: The initial set of fluents. (Closely related to the initial situation $s_{0}$).
- **Succesor State Axioms (SSA's) $\Sigma_{post}$**: $F(\vec{x}) \equiv \gamma^+(a, \vec{x}, s), \lor (F(\vec{x}, s) \land \gamma^-(a, \vec{x}, s))$ for every $F \in \mathcal{F}$. (Our axioms for each succesor tanking into accoun the frame problem)

#### Definition: Progression 
Given a Basic Action Theory $\Sigma_{0} \cup \Sigma_{post}$, $\Sigma_{0}'$ is the progressed theory if for every sentence $\phi$:
$$
\Sigma_{0} \cup \Sigma_{post} \models [t]\phi \iff \Sigma_{0}' \cup \Sigma_{post} \models \phi
$$

This definition can be seen from two perspectives (past = before progression, future = after progression):
- **Past Perspective**: The sentence $\phi$ holds after the action $t$ ($t[\phi]$) using the initial BAT.
- **Future Perspective**: We can entail  $\phi$ via the progressed BAT.

#### Theorem 2.6: Progression with SO Variables
The progression of $\Sigma_{0}$ wrt $t$ and $\Sigma_{post}$ is:
$$
\Sigma_{0}' =\exists \vec{V}.(\Sigma_{0})_{\vec{V}}^{\vec{F}} \land \bigwedge_{i} \forall \vec{x}. F_{i}(\vec{x}) \equiv (\gamma_{F_{i}}(\vec{x}, t))_{\vec{V}}^\vec{F}
$$

#### Forgetting as Progression
##### Definition 1: Preidcate
- Why? Because if we forget a predicate, we have a new theory that will entail new conlusions (weaker conclusions).
- Syntactically: $forget(P, \phi) \equiv \exists V.\phi^P_{V}$ (This $V$ is a second order variable that we can choose to be true).
- Example: If $\phi = P(a) \land Q(b)$, then we substitute all the P's for V's $forget(P, \phi) \equiv \exists V.(V(a) \land Q(b)) \equiv Q(b)$)

#### Defining Progression with FOL
It has been showed that this can be done wehn the SSA's are either:
- Strongly Context Free: $\gamma_{F}(\vec{x}, a) = \bigvee_{j}\exists \vec{u}_{j}.[a = A_{j}(\vec{u})_{j}]$
- Local Effect Condition: $\gamma_{F}(\vec{x}, a) = \bigvee_{j}\exists \vec{u}_{j}.[a = A_{j}(\vec{u})_{j} \land \phi_{j}(\vec{u}_{j})]$

#### Theorem 2.8: Forgetting a Predicate When There Is No Total Agreement
Let $\Delta = \{ t_{1}, \dots, t_{n} \}$ be a set of vector of ground terms, $P$ and $Q$ two predicates, $Q(\Delta)$ be the set $\{ Q(\vec{t}) | t \in \Delta \}$ and $P\approx_{\Delta} Q$ denote the formula $\vec{\forall}x \not\in \Delta \supset P(\vec{x}) \equiv Q(\vec{x})$. Then $forget(\phi \land P \approx_{\Delta}Q, Q) \iff forget(\phi, Q(\Delta))^Q_{P}$.

**Plain Words**: This means that if we have a sentence where the predicates $P$ and $Q$ totally agree (have the same truth value) ($\phi \land P \approx_{\Delta}Q$), except for a few ones ($Q(\Delta)$) and we forget all the $Q$'s. It is just the same as having the original sentence $\phi$ and forgetting all the not agreeing $Q$'s ($Q(\Delta)$) and then substituting all the $Q$'s for $P$'s.

**Example**:
$P$: $\text{sleeping}()$
$Q$: $\text{snoring}()$
$\phi$: $\text{sleeping}(petsock) \land \neg \text{snoring}(petsock)$
$\Delta$: $\{ petsock \}$
$P\approx_{\Delta}Q$: $\forall x \neq petsock \supset \text{sleeping}(x) \equiv \text{snoring}(x)$
$\phi \land P\approx_{\Delta}Q$: $\text{sleeping}(petsock) \land \neg \text{snoring}(petsock) \land \forall x \neq petsock \supset \text{sleeping}(x) \equiv \text{snoring}(x)$

### Section 3.1
#### Probabilistic Knowledge Base (PKB)
A set of static subjective fluent formulas without nested $\mathbf{B}$.
- Static: Current state. There is no $[a]$ or $\square$.
- Subjective: What the agent believes, not the objective world.
- No nested: There are no $\mathbf{B}(\mathbf{B(\theta : r_{1})}, r_{2})$

##### Types of PKBs
###### Fact-Independent PKB (FI-PKB)
It has a two theories:
- $T=\{ \mathbf{B}(\alpha_{1}:n_{1}), \dots, \mathbf{B}(\alpha_{k}:n_{k}) \}$.
- $T_{ind}$

Where:
- $T$ tells uss each fact $a_{i}$ is believed with a probability $n_{i}$.
- $T_{ind}$ tells us that the facts are *mutually independent*.

**NOT CLOSED UNDER PROGESSION**: Because adding new facts might add independencies between them.

###### World Representation PKB (WR-PKB)
 It has one theory:
- $T = \{ \mathbf{B}(\theta:r_{\theta}) : \theta \in \Theta\}$

Where:
- $\theta = \beta_{1} \land \beta_{2} \land \dots \land  \beta_{k}$.
- $\beta_{i} = \{ \alpha_{i}, \neg\alpha_{i} \}$ either our fact is true or false.
- $\Theta$ is all the possible combinations of $\theta$'s. There should be $2^k$.
- $r_{\theta}$ is the probability for each combination $\theta$.

### Section 3.2
#### Definition Progression over WR-PKB
Given a WR-PKB $T$ over facts AF = {𝛼1, . . . , 𝛼𝑘 }, a BATs Σ = Σ𝑝𝑜𝑠𝑡 ∪ Σ𝑙 ∪ Σ𝑜𝑖 , and a stochastic action 𝑡, another WR-PKB 𝑇′ (over AF) is said to be a progression of𝑇 wrt Σ and 𝑡 if
$$
T \land K\Sigma \models [t]T'
$$

Where
- $T$ is the original Probabilistic knowledge base.
- $K\Sigma$ is the **knowledge base** all the formulas (a sentence built from fluents, actions, connectives, and modalities that is either true or false) that are known with certainty (believed with probability 1)
- $t$ is an stochastic action
- $T'$ is the progressed PKB.

### Section 4.1
#### Factored Representation of PKB
Use graphical representations (graphs) to represent the Probabilistic Knowledge Bases

#### Theorem 4.3 (Factorize a Joint Distribution Over a Chordal Graph)
$$
P(\mathbf{X}=\mathbf{x})=\frac{\Pi_{c \in \mathcal{C}}Pr(\mathbf{X}_{c} = \mathbf{x}_{c})}{\Pi_{s \in \mathcal{S}}Pr(\mathbf{X}_{s} = \mathbf{x}_{s})}
$$

Where
- $C$ is the set of cliques
- $S$ is the set of separators.

For example 
![[NJU/刘老师/papers/images/image-1.png]]

A *chordal graph is a graph whose cycles of lenght of more than 4 have a chord*. In this case (a) and (b) are chordal graphs because they do not have a cycle of more than length 4. In the other hand (c) is not chordal because even though it has a cycle of length 4 it does not have a chord.

Now (a) has:
- Cliques: 2 Cliques (eh(A)-eh(B) and eh(B)-eh(C)).
- Separators: 1 Separator (eh(B))

#### Defintion 4.4 (Factored Representation of PKB)
A factored representation of PKB over the facts (a set of things that we know) $AF = \{ a_{1}, \dots, a_{k} \}$ is a pair $\langle G , T\rangle$, where:
- $G=(V, E)$ is an undirected chordal graph.
- $V=AF$ The vertices are the facts from the knowledge base.
- $T=\{ \mathbf{B}(\theta:r_{\theta}) | \theta \in \Theta_{S} \text{ or } \Theta_{C}\}$

- By Theorem 4.3 A FR-PKB is equivalent to a WR-PKB.

#### From Original to Factored Representation

<table>
  <tr>
    <td><img src="image-2.png" width="400"></td>
    <td><img src="image-3.png" width="400"></td>
  </tr>
  <tr>
    <td align="center"><em>Original Probability Knowledge Base</em></td>
    <td align="center"><em>Factored Probability Knowledge Base</em></td>
  </tr>
</table>

### Section 4.2 Progression of FR-PKB
#### Deterministic Actions with SCF-SSA's
- Deterministic Action: An action with certainty 1.
- If we apply this action to a PKB we will have two types of facts
	- $\Omega_{t}$: Facts that are *true* or *false*
	- $AF - \Omega_{t}$: Facts that are uncertain.
- Because the facts in $\Omega_{t}$ are true or false, they become independent.
- Our FR-PKB will be a graph with the independent edges removed, that is:

Given a FR-PKB with $G=\langle G, T\rangle$ with with $G=(V, E)$ with deterministic action $t$, we define a new graph $G'=(V', E')$, where:
- $V'=V$
- $E'=\{ \langle v_{1}, v_{2}\rangle \in E | v_{1} \not\in \Omega_{t} \text{ and } v_{2} \not\in \Omega_{t}\rangle \}$

#### Theorem 4.6
According to this theorem, we can factorize the progression of a FR-PKB ⟨𝐺, 𝑇⟩, that is $T'_{WR-PKB}$ as a graph as the one described above.


#### Example 4.7
- If we have a deterministic action $t=\text{putground}(A)$, what would happen is that the graph from figure 1(a) will have the edge from $eh(A)$ to $eh(B)$ removed.
- If we have a deterministic action $t=\text{putground}(B)$, what would happen is that the graph from figure 1(a) would end up as a graph with no edges.






## Questions
### Section 2.2
1. In definition of Basic action theory, what is the difference the initial situation $s_{0}$ the initial theory $\Sigma_{0}$?
2. How do you go from Theorem 2.6 to Theorem 2.9.

### Section 3.1
1. Are FI-PKB and WR-PKB the only types of PKB's?
2. Are WR-PKB closed under progression? If so, why?




