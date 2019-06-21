# Documentation
A quick note, we define the set of _natural numbers_ to be equivalent to the set of positive integers.

### Basic Functions
- [Greatest Common Denominator](#gcda-b)
- [Least Common Multiple](#lcma-b)
- [Extended Euclidean Algorithm](#extended_euclida-b)
- [Euler's Phi Function (Euler's Totient Function)](#eulers_phinat)
### Generative Functions
- [Pythagorean Triple](#pyth_tripleu-v)
- [Primitive Pythagorean Triple](#prim_triples-t)
- [Mersenne Number](#mersenne_numn)
- [Mersenne Prime](#mersenne_primen)
### Congruences
- [Linear Congruence](#lin_congruencea-b-m)
- [Chinese Remainder Theorem](#chinese_remainderlin_cons)
- [Inverse Modulo m](#inva-m)
### Divisors
- [Prime Factors](#prime_factorsnat)
- [Positive Divisors](#divisorsn)
- [Sum of Positive Divisors Function](#sum_divisorsn-x)
### Tests on Compositeness and Primality
- [Rabin-Miller Test for Composite Numbers](#rabin_millern-a2-t1)
- [Trial Division](#trial_divisionn)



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

#### ```mersenne_num(n)```
Parameters:
- ```n``` : Natural number

Returns the ```n```th Mersenne number.

#### ```mersenne_prime(n)```
Parameters:
- ```n``` : Natural number

Returns the ```n```th Mersenne prime.



## Congruences
#### ```lin_congruence(a, b, m)```
Parameters
- ```a``` : Integer
- ```b``` : Integer
- ```m``` : Natural number

Returns ```x``` such that ```ax ≡ b (mod m)```.

#### ```chinese_remainder(lin_cons)```
Parameters
- ```lin_cons``` : A non-empty list of tuples ```(b_i, m_i)``` where ```x ≡ b_i (mod m_i)```, the moduli are pairwise coprime, and all ```b_i``` are natural numbers.

Returns a simultaneous solution ```x``` to the list of linear congruences.

#### ```inv(a, m)```
Parameters
- ```a``` : Non-zero integer relatively prime to ```m```.
- ```m``` : Natural number relatively prime to ```a```.

Returns the inverse of ```a``` modulo ```m```.



## Divisors
#### ```prime_factors(nat)```
Parameters
- ```nat``` : Natural number

Returns a list of tuples, ```(p_i, e_i)```, such that ```n = Π (p_i)^(e_i)```, and the tuples are ordered with the primes ```p_i``` in increasing order.

#### ```divisors(n)```
Parameters
- ```n``` : Non-zero integer

Returns a set of all positive divisors of ```n```. Credit to [this](https://stackoverflow.com/questions/171765/what-is-the-best-way-to-get-all-the-divisors-of-a-number) post.

#### ```sum_divisors(n, x)```
Parameters
- ```n``` : Non-zero integer
- ```x``` : Natural number

Returns the sum of the positive divisors of ```n``` raised to the ```x```th power, i.e. ```sum_divisors(6, 2) = 1² + 2² + 3² + 6² = 50```.



## Tests on Compositeness and Primality
#### ```rabin_miller(n, a=2, t=1)```
Parameters
- ```n``` : Odd integer greater than or equal to 3.
- ```a``` : Integer in the range [2, n-1]
- ```t``` : Natural number

Runs the test on ```n``` for compositeness ```t``` times. The base, ```a```, is randomly generated for each round of testing after the first.

Returns ```True``` if ```n``` is composite. ```False``` indicates the test was inconclusive.

#### ```trial_division(n)```
Parameters
- ```n``` : Natural number

Checks to see if ```n``` is a prime by checking all possible divisors (from 2 to the square root of x).

Returns ```True``` if ```n``` is a prime, and ```False``` otherwise.