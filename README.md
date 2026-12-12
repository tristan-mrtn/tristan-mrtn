### Formal proofs in Lean 4

Complete Lean 4 + Mathlib proofs of research results, each one checked by the Lean kernel and
registered in the [Palomar registry](https://palomar-registry.org/). Every proof has no `sorry` and
uses only the three standard axioms (`propext`, `Classical.choice`, `Quot.sound`).

**2 results proved · 2 Palomar entries · 435+ theorems and lemmas**

#### Palomar registry

<details>
<summary><b>2 registered</b></summary>

| Result | Palomar entry | Repository |
|---|---|---|
| Erdős problem #372: infinitely many `n` with `P(n) > P(n+1) > P(n+2)` | [`PALOMAR-2026-12-09-000012`](https://palomar-registry.org/entry?id=PALOMAR-2026-12-09-000012&version=1) | [erdos-372-palomar](https://github.com/tristan-mrtn/erdos-372-palomar) |
| Weak BSD for `y² = x³ − p²x`, `p ≡ 3 (mod 8)`: `L(E_p, 1) ≠ 0` and `E_p(ℚ)` finite, for infinitely many `p` | [`PALOMAR-2026-12-12-000041`](https://palomar-registry.org/entry?id=PALOMAR-2026-12-12-000041&version=1) | [weak-bsd-32a-palomar](https://github.com/tristan-mrtn/weak-bsd-32a-palomar) |

</details>

#### Google DeepMind · formal-conjectures

<details>
<summary><b>1 statement proved</b> · Erdős problem #372</summary>

- [`ErdosProblems/372.lean`](https://github.com/google-deepmind/formal-conjectures/blob/main/FormalConjectures/ErdosProblems/372.lean):
  the statement `Erdos372.erdos_372` is proved verbatim in
  [erdos-372-palomar](https://github.com/tristan-mrtn/erdos-372-palomar).

</details>

<details>
<summary><b>1 proposed</b> · weak BSD for the congruent number curves</summary>

- A solved variant of the open `Rat.weakBSD` (`Millennium/BSD.lean`), linked to the Palomar entry
  above.

</details>

#### Projects

<details>
<summary><b>Weak BSD for <code>y² = x³ − p²x</code></b> · 435 theorems and lemmas · ~8,700 lines of Lean</summary>

For every prime `p ≡ 3 (mod 8)`, the curve `E_p : y² = x³ − p²x` has an entire L-function with
`L(E_p, 1) ≠ 0`, and `E_p(ℚ)` is finite: the rank-zero case of weak Birch–Swinnerton-Dyer, for
infinitely many curves. The non-vanishing follows Razar (1974), with the Eisenstein–Kronecker
identity proved by a new route through a cotangent series; finiteness is a 2-isogeny descent.
[weak-bsd-32a](https://github.com/tristan-mrtn/weak-bsd-32a)

</details>

<details>
<summary><b>Erdős problem #372</b></summary>

There are infinitely many `n` whose largest prime factors satisfy `P(n) > P(n+1) > P(n+2)`, a
question of Erdős and Pomerance (1978) answered by Balog (2001); the Lean proof follows an
elementary argument. [erdos-372](https://github.com/tristan-mrtn/erdos-372)

</details>

---

The proofs were written with AI agents (Claude Code) and checked by the Lean kernel; see each
repository for how it was made.
