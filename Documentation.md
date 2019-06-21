# Documentation
A quick note, the set of _natural numbers_ does not include the number 0.

### Basic Functions
- [Greatest Common Denominator](#gcda-b)
- [Least Common Multiple](#lcma-b)
- [Extended Euclidean Algorithm](#extended_euclida-b)
- [Euler's Phi Function (Euler's Totient Function)](#eulers_phinat)
### Generative Functions
- [Pythagorean Triple](#pyth_tripleu-v)
- [Primitive Pythagorean Triple](#prim_triples-t)
### Congruences
- [Linear Congruence](#lin_congruencea-b-m)
- [Chinese Remainder Theorem](#chinese_remainderlin_cons)
- [Inverse Modulo m](#inva-m)
### Other
- [Prime Factors](#prime_factorsnat)



## Basic Functions
#### ```gcd(a, b)```
Parameters
- ```a``` : Integer
- ```b``` : Integer

Returns the largest positive non-negative integer that divides both ```a``` and ```b```.

#### ```lcm(a, b)```
Parameters
- ```a``` : Integer
- ```b``` : Integer

Returns the largest positive non-negative integer that divides both ```a``` and ```b```.

#### ```extended_euclid(a, b)```
Parameters
- ```a``` : Integer
- ```b``` : Integer

Returns the tuple ```(gcd(a, b), x, y)``` such that ```ax + by = gcd(a, b)```.

#### ```eulers_phi(nat)```
Parameters
- ```nat``` : Natural number

Returns the number of positive integers not exceeding ```nat``` that are relatively prime to ```nat```.



## Generative Functions
#### ```pyth_triple(u, v)```
Parameters
- ```u``` : Natural number greater than ```v```.
- ```v``` : Natural number greater than or equal to 1.

Returns a Pythagorean triple, ```(a, b, c)```, with ```a``` odd and ```b``` even, of the form ```(u² - v², 2uv, u² + v²)```.

#### ```prim_triple(s, t)```
Parameters
- ```s``` : Odd natural number relatively prime to and greater than ```t```.
- ```t``` : Odd natural number relatively prime to ```s```, and greater than or equal to 1.

Returns a primitive Pythagorean triple, ```(a, b, c)```, with ```a``` odd and ```b``` even, of the form ```(st, (s² - t²)/2, (s² + t²)/2)```.



## Congruences
#### ```lin_congruence(a, b, m)```
Parameters
- ```a``` : Integer
- ```b``` : Integer
- ```m``` : Natural number

Returns ```x``` such that ```ax ≡ b (mod m)```.

#### ```chinese_remainder(lin_cons)```
Parameters
- ```lin_cons``` : A non-empty list of tuples ```(b_i, m_i)``` where ```x ≡ b_i (mod m_i)```.

Returns a simultaneous solution ```x``` to the list of linear congruences.

#### ```inv(a, m)```
Parameters
- ```a``` : Non-zero integer relatively prime to ```m```.
- ```m``` : Natural number relatively prime to ```a```.

Returns the inverse of ```a``` modulo ```m```.



## Other
#### ```prime_factors(nat)```
Parameters
- ```nat``` : Natural number

Returns a list of tuples, ```(p_i, e_i)```, such that ```n = Σ (p_i)^(e_i)```, and the tuples are ordered with the primes ```p_i``` in increasing order.