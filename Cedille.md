# Cedille 1

## Unicode shortcuts

These can be entered in Emacs using `\◌`, replacing the hole with the bolded, underlined character of the mnemonic.

| Mnemonic | Character |
|----------|-----------|
| <u>**h**</u>ole           | ● |
| <u>**l**</u>ambda         | λ |
| <u>**L**</u>ambda         | Λ |
| <u>**r**</u>ight arrow    | ➔ |
| for<u>**a**</u>ll         | ∀ |
| <u>**s**</u>tar           | ★ |
| period<u>**.**</u>        | · |
| <u>**f**</u>uck if I know | ◂ |
| <u>**k**</u>              | 𝒌 |
| **=**                     | ≃ |
| <u>**i**</u>ntersection   | ι |
| <u>**b**</u>eta           | β |
| <u>**R**</u>ho            | ρ |
| <u>**F**</u>i             | φ |
| <u>**m**</u>u             | μ |
| <u>**c**</u>ase           | σ |
| <u>**x**</u>              | χ |

## Syntax

```cedille
{- Preliminaries
   The following are the basic forms of quantification, abstraction, and application.

   Quant.       Abstract.    Appl.
   ---------    ---------    -----
   Π x: ★. ★    λ X: ★. U    T ·U
   Π x: T. ★    λ x: T. U    T  e
   ∀ X: ★. U    Λ X: ★. e    t ·U
   ∀ x: T. U    Λ x: T. e    t -e
   Π x: T. U    λ x: T. e    t  e
-}

-- Declare type with kind
Unit ◂ ★
= ∀ X: ★. X ➔ X.

-- Declare term with type
unit : Unit
= Λ X. λ x. x.

-- Local definitions
true : ∀ X: ★. X ➔ X ➔ X
= Λ X. λ x.
  -- Erased definition
  {Y: ★ = X} -
  -- Non-erased definition
  [ignore: Y ➔ Y = λ y. x] -
  ignore.

-- Trivial equality proof with implicit term
refl : ∀ X: ★. ∀ x: X. {x ≃ x}
= Λ X. Λ x. β.

-- Rewriting via an equality
-- Given a goal type T and an equality p: {e ≃ e'},
-- ρ p - u will rewrite T containing e to T' containing e'
-- in place of e, proving T' with u.
sym : ∀ X: ★. ∀ x: X. ∀ y: X. {x ≃ y} ➔ {y ≃ x}
= Λ X. Λ x. Λ y. λ p. ρ p - β.

-- Equality with explicit erasure term
-- The erasure of an equality proof β{|e|} is e;
-- this allows the type of d to match the goal type
-- after rewriting by (sym p) from y to x.
J : ∀ X: ★. ∀ x: X. ∀ P: (Π y: X. {x ≃ y} ➔ ★).
   ∀ y: X. Π p: {x ≃ y}. Π d: P x β{|p|}. P y p
= Λ X. Λ x. Λ P. Λ y. λ p. λ d. ρ (sym ·X -x -y p) - d.

-- Casting via an equality
-- Given terms e: T, e': T', and equality p: {e ≃ e'},
-- φ p - e {|e'|} erases to e' but has type T.
omega : {λ x. x ≃ λ x. x x} ➔ Unit
= λ p. [omega = φ p - unit {|λ x. x x|}] -
  omega ·Unit omega.

-- Declaring a datatype

-- Case destruction with motive

-- Induction with motive
```