# <a name="inline-documentation"></a> Documentation
We define the set of _natural numbers_ to be equivalent to the set of positive integers.

### <a name="inline-section-basic-functions"></a> [Basic Functions](#inline-basic-functions)
- [Greatest Common Denominator](#inline-greatest-common-denominator)
- [Least Common Multiple](#inline-least-common-multiple)
- [Extended Euclidean Algorithm](#inline-extended-euclidian-algorithm)
- [Euler's Phi Function (Euler's Totient Function)](#inline-eulers-phi-function)
- [Möbius Function](#inline-mobius-function)

### <a name="inline-section-generative-functions"></a> [Generative Functions](#inline-generative-functions)
- [Pythagorean Triple](#inline-pythagorean-triple)
- [Primitive Pythagorean Triple](#inline-primitive-pythagorean-triple)
- [Mersenne Number](#inline-mersenne-number)
- [Mersenne Prime](#inline-mersenne-prime)
- [Sum of Two Squares](#inline-sum-of-two-squares)
- [Square-Triangular Number](#inline-square-triangular-number)
- [Polygonal Numbers](#inline-polygonal-numbers)

### <a name="inline-section-modular-arithmetic"></a> [Modular Arithmetic](#inline-modular-arithmetic)
- [Linear Congruence](#inline-linear-congruence)
- [Chinese Remainder Theorem](#inline-chinese-remainder-theorem)
- [Inverse Modulo m](#inline-inverse-modulo-m)
- [Multiplicative Order](#inline-multiplicative-order)
- [Index (Discrete Logarithm)](#inline-index)
- [Legendre Symbol](#inline-legendre-symbol)
- [Jacobi Symbol](#inline-jacobi-symbol)

### <a name="inline-section-divisors"></a> [Divisors](#inline-divisors)
- [Prime Factors](#inline-prime-factors)
- [Positive Divisors](#inline-positive-divisors)
- [Sum of Positive Divisors Function](#inline-sum-of-positive-divisors-function)

### <a name="inline-section-tests-on-composite-and-prime-numbers"></a> [Tests on Composite and Prime Numbers](#inline-tests-on-composite-and-prime-numbers)
- [Rabin-Miller Test for Composite Numbers](#inline-rabin-miller-test-for-composite-numbers)
- [Trial Division Test for Prime Numbers](#inline-trial-division-test-for-prime-numbers)

### <a name="inline-section-other"></a> [Other](#inline-other)
- [Continued Fraction of Square Roots](#inline-continued-fraction-of-square-roots)
- [Fundamental Solution of Pell's Equation](#inline-fundamental-solution-of-pells-equation)



## <a name="inline-basic-functions"></a> [Basic Functions](#inline-section-basic-functions)
#### <a name="inline-greatest-common-denominator"></a> ```gcd(a, b)```
Parameters
- ```a``` : Integer
- ```b``` : Integer

Returns the largest positive non-negative integer that divides both ```a``` and ```b```.

#### <a name="inline-least-common-multiple"></a> ```lcm(a, b)```
Parameters
- ```a``` : Integer
- ```b``` : Integer

Returns the largest positive non-negative integer that divides both ```a``` and ```b```.

#### <a name="inline-extended-euclidian-algorithm"></a> ```extended_euclid(a, b)```
Parameters
- ```a``` : Integer
- ```b``` : Integer

Returns the tuple ```(gcd(a, b), x, y)``` such that ```ax + by = gcd(a, b)```.

#### <a name="inline-eulers-phi-function"></a> ```eulers_phi(nat)```
Parameters
- ```nat``` : Natural number

Returns the number of positive integers not exceeding ```nat``` that are relatively prime to ```nat```.

#### <a name="inline-mobius-function"></a> ```mobius(n)```
Parameters
- ```n``` : Natural number

Returns the sum of the primitive ```n```th roots of unity.



## <a name="inline-generative-functions"></a> [Generative Functions](#inline-section-generative-functions)
#### <a name="inline-pythagorean-triple"></a> ```pyth_triple(u, v)```
Parameters
- ```u``` : Natural number greater than ```v```.
- ```v``` : Natural number greater than or equal to 1.

Returns a Pythagorean triple, ```(a, b, c)```, with ```a``` odd and ```b``` even, of the form ```(u² - v², 2uv, u² + v²)```.

#### <a name="inline-primitive-pythagorean-triple"></a> ```prim_triple(s, t)```
Parameters
- ```s``` : Odd natural number relatively prime to and greater than ```t```.
- ```t``` : Odd natural number relatively prime to ```s```, and greater than or equal to 1.

Returns a primitive Pythagorean triple, ```(a, b, c)```, with ```a``` odd and ```b``` even, of the form ```(st, (s² - t²)/2, (s² + t²)/2)```.

#### <a name="inline-mersenne-number"></a> ```mersenne_num(n)```
Parameters:
- ```n``` : Natural number

Returns the ```n```th Mersenne number.

#### <a name="inline-mersenne-prime"></a> ```mersenne_prime(n)```
Parameters:
- ```n``` : Natural number

Returns the ```n```th Mersenne prime.

#### <a name="inline-sum-of-two-squares"></a> ```two_squares(n)```
Parameters:
- ```n``` : Natural number

Returns a tuple of two non-negative numbers such that the sum of their squares is equal to the given natural number. Such a tuple is not generally unique. If such a thing is not possible, then ```(-1, -1)``` is returned.

#### <a name="inline-square-triangular-number"></a> ```square_triangular(n)```
Parameters:
- ```n```: Non-negative integer

Returns the ```n```th square triangular number, as well as the index of the triangular number and square number respectively.

#### <a name="inline-polygonal-numbers"></a> ```triangular(n), square(n), pentagonal(n), hexagonal(n), heptagonal(n), octagonal(n), nonagonal(n), decagonal(n)```
Parameters:
- ```n```: Non-negative integer

Returns the ```n```th polygonal number.



## <a name="inline-modular-arithmetic"></a> [Modular Arithmetic](#inline-section-modular-arithmetic)
#### <a name="inline-linear-congruence"></a> ```lin_congruence(a, b, m)```
Parameters
- ```a``` : Integer
- ```b``` : Integer
- ```m``` : Natural number

Returns ```x``` such that ```ax ≡ b (mod m)```.

#### <a name="inline-chinese-remainder-theorem"></a> ```chinese_remainder(lin_cons)```
Parameters
- ```lin_cons``` : A non-empty list of tuples ```(b_i, m_i)``` where ```x ≡ b_i (mod m_i)```, the moduli are pairwise coprime, and all ```b_i``` are natural numbers.

Returns a simultaneous solution ```x``` to the list of linear congruences.

#### <a name="inline-inverse-modulo-m"></a> ```inv(a, m)```
Parameters
- ```a``` : Non-zero integer relatively prime to ```m```.
- ```m``` : Natural number relatively prime to ```a```.

Returns the inverse of ```a``` modulo ```m```.

#### <a name="inline-multiplicative-order"></a> ```order(a, m)```
Parameters
- ```a``` : Non-zero integer relatively prime to ```m```.
- ```m``` : Natural number relatively prime to ```a```.

Returns the multiplicative order of ```a``` modulo ```m```. In other words, returns the smallest value ```e``` such that ```a^e = 1 (mod m)```.

#### <a name="inline-index"></a> ```ind(r, a, m)```
Parameters:
- ```r```: Primitive root of ```m```.
- ```a```: Integer relatively prime to ```m```.
- ```m```: Positive integer relatively prime to ```a```.

Returns the lowest positive integer solution of the congruence ```r^x = a (mod m)```.

#### <a name="inline-legendre-symbol"></a> ```legendre(a, p)```
Parameters
- ```a``` : Non-zero integer
- ```p``` : Odd prime

Returns the Legendre symbol ```(a/p)```.

#### <a name="inline-jacobi-symbol"></a> ```jacobi(a, m)```
Parameters
- ```a``` : Non-zero integer
- ```m``` : Odd natural number

Returns the Jacobi symbol ```(a/m)```.



## <a name="inline-divisors"></a> [Divisors](#inline-section-divisors)
#### <a name="inline-prime-factors"></a> ```prime_factors(nat)```
Parameters
- ```nat``` : Natural number

Returns a list of tuples, ```(p_i, e_i)```, such that ```n = Π (p_i)^(e_i)```, and the tuples are ordered with the primes ```p_i``` in increasing order.

#### <a name="inline-positive-divisors"></a> ```divisors(n)```
Parameters
- ```n``` : Non-zero integer

Returns a set of all positive divisors of ```n```. Credit to [this](https://stackoverflow.com/questions/171765/what-is-the-best-way-to-get-all-the-divisors-of-a-number) post.

#### <a name="inline-sum-of-positive-divisors-function"></a> ```sum_divisors(n, x)```
Parameters
- ```n``` : Non-zero integer
- ```x``` : Natural number

Returns the sum of the positive divisors of ```n``` raised to the ```x```th power, i.e. ```sum_divisors(6, 2) = 1² + 2² + 3² + 6² = 50```.



## <a name="inline-tests-on-composite-and-prime-numbers"></a> [Tests on Composite and Prime Numbers](#inline-section-tests-on-composite-and-prime-numbers)
#### <a name="inline-rabin-miller-test-for-composite-numbers"></a> ```rabin_miller(n, a=2, t=1)```
Parameters
- ```n``` : Odd integer greater than or equal to 3.
- ```a``` : Integer in the range [2, n-1].
- ```t``` : Natural number

Runs the test on ```n``` for compositeness ```t``` times. The base, ```a```, is randomly generated for each round of testing after the first.

Returns ```True``` if ```n``` is composite. ```False``` indicates the test was inconclusive.

#### <a name="inline-trial-division-test-for-prime-numbers"></a> ```trial_division(n)```
Parameters
- ```n``` : Natural number

Checks to see if ```n``` is a prime by checking all possible divisors (from 2 up to and including the square root of x).

Returns ```True``` if ```n``` is a prime, and ```False``` otherwise.



## <a name="inline-other"></a> [Other](#inline-section-other)
#### <a name="inline-continued-fraction-of-square-roots"></a> ```sqrt_frac(n)```
Parameters:
- ```n```: Non-negative integer

Returns the continued fraction representation of ```sqrt(d)``` in the form ```[i; a_1, a_2, ..., a_n]```.

#### <a name="inline-fundamental-solution-of-pells-equation"></a> ```fundamental_pell(n)```
Parameters:
- ```d```: Non-square positive integer (greater than 1).

Returns the fundamental solution to Pell's equation of the form ```x^2 - d*y^2 = 1```.