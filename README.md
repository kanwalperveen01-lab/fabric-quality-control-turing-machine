# Fabric Quality Control Using Turing Machine (Automata Theory)

An academic project combining **Automata Theory** and **Textile Manufacturing** to simulate automated defect detection in fabric using a deterministic Turing Machine.

## 🧠 Formal Definition
- **Machine:** $M = (Q, \Sigma, \Gamma, \delta, q_0, \diamond, F)$
- **States ($Q$):** $\{q_0, q_1, q_2, q_3\}$
- **Input Alphabet ($\Sigma$):** $\{W, B, R\}$ (White, Blue/Base, Red stain defect)
- **Tape Alphabet ($\Gamma$):** $\{W, B, R, X, P, \diamond\}$

## ⚙️ How It Works
1. Scans the fabric tape from left to right.
2. Detects defects marked as `'R'` (Red stain) and replaces them with fixed marker `'X'`.
3. Marks inspected, passed fabric sections with `'P'` before moving to the accepting state ($q_3$).

## 📄 Documentation
View **`final project automata.pdf`** in this repository for the complete state transition diagram, formal transition rules ($\delta$), and tape simulation examples.

