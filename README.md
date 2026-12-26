# Sands–Sauer–Woodrow Theorem for Two-Coloured Tournaments (Lean 4)

Formalization in Lean 4 (`v4.36.0`) of the two-colour Sands–Sauer–Woodrow theorem (`SandsSauerWoodrow.sands_sauer_woodrow.variants.two_colours`) from [google-deepmind/formal-conjectures](https://github.com/google-deepmind/formal-conjectures/blob/main/FormalConjectures/Other/SandsSauerWoodrow.lean).

## Theorem

In every finite nonempty tournament $G$ whose arcs are coloured with two colours (`Fin 2`), there exists a vertex $v$ from which every vertex $w$ is reachable by a monochromatic directed path:

```lean
theorem sands_sauer_woodrow.variants.two_colours {V : Type} [Fintype V] [Nonempty V]
    (G : Digraph V) (c : V → V → Fin 2) (hG : G.IsTournament) :
    ∃ v, ∀ w, MonoReachable G c v w
```

## Proof Outline

The proof proceeds by strong induction on $|S|$ for nonempty subsets $S \subseteq V$:

1. Pick $x \in S$ and apply the induction hypothesis to $S' = S \setminus \{x\}$ to obtain a vertex $y \in S'$ reaching every vertex of $S'$ by a monochromatic directed path.
2. If $y \to x$, then $y$ reaches all of $S$.
3. Otherwise $x \to y$ has some colour $c_0$. Let $B \subseteq S'$ consist of all vertices not reachable from $y$ by a $c_0$-monochromatic path, and set $T = \{x\} \cup B$. Since $y \notin T$, $|T| < |S|$, so the induction hypothesis gives a vertex $z \in T$ reaching all of $T$ by monochromatic paths.
4. Considering the colour of the monochromatic path from $z$ to $x$:
   - If it has colour $c_0$, then $z$ reaches all of $S \setminus T$ through $x \xrightarrow{c_0} y$, so $z$ works.
   - If it has the opposite colour $c_1$ and $z = x$, then $x$ reaches all of $S \setminus T$ via $x \xrightarrow{c_0} y$, so $x$ works.
   - If it has colour $c_1$ and $z \in B$, then $y$ reaches $z$ by colour $c_1$, so $y \xrightarrow{c_1^*} z \xrightarrow{c_1^*} x$ and $y$ works.

## Verification

```bash
lake build
```

- Toolchain: `leanprover/lean4:v4.36.0`
- Axioms: `propext`, `Classical.choice`, `Quot.sound`
- `Solution.lean` compiles with 0 `sorry` and 0 warnings, and matches `Challenge.lean` identically under `set_option pp.all true`.

## References

- B. Sands, N. Sauer, and R. Woodrow, *On monochromatic paths in edge-coloured digraphs*, J. Combin. Theory Ser. B **33** (1982), 271–275.
- Google DeepMind, [`formal-conjectures`](https://github.com/google-deepmind/formal-conjectures), `FormalConjectures/Other/SandsSauerWoodrow.lean`.

## Contributions and license

- Project lead and maintainer: 洪浩淼 (Hong Haomiao) ([@dumbjack](https://github.com/dumbjack))
- License: Apache-2.0

Hong Haomiao directed the project and maintains the repository. Gemini Neon generated and debugged the Lean proofs. Codex reviewed the metadata, recompiled the Lean files and checked the target signatures and axioms. The intentional placeholders in `Challenge.lean` specify the comparison targets.
