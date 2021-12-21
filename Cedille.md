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
-- Declare type with kind
False ◂ ★
= ∀ X: ★. X.

-- Declare term with type
unit : ∀ X: ★. X ➔ X
= Λ X. λ x. x.

-- Local definitions

-- Trivial equality proof with implicit term
refl : ∀ X: ★. ∀ x: X. {x ≃ x}
= Λ X. Λ x. β.

-- Rewriting via an equality

-- Casting via an equality

-- Declaring a datatype

-- Case destruction with motive

-- Induction with motive
```