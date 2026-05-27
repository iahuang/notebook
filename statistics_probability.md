# Statistics and Probability

---

## Elements of Random Variables

Let $X$ be a function or *random variable*. The notation $x\in X$ denotes “all elements in the image of $X$”. 

## The Gamma Function

The gamma function is an extension of the factorial function to the real (and complex) numbers, defined as

$$
\Gamma(z)=\int_0^\infty t^{z-1}e^{-t}\,dt
$$

where, for all $n\in\Z^+$,

$$
\Gamma(n)=(n-1)!
$$

# Basic Terminology

---

## Random Experiment

A **random experiment** is any process by which an outcome can be observed. A random experiment can be repeated a theoretically infinite number of times and has a well-defined set of possible outcomes, called the *sample space*.

## Sample Space

The **sample space (of a random experiment)** is the set of all possible outcomes of a random experiment, usually denoted $\Omega$ or $S$.

For instance, a random experiment involving a coin flip has a sample space $\{H,T\}$ where $H$ denotes “heads” and $T$ denotes “tails.”

Elements of $\Omega$ are usually written $\omega$.

# Events

---

## Event

An **event (of a sample space)** is a subset of that sample space.

For instance, one possible event of a random experiment involving a six-sided die roll might be the event that the die comes up even.

$$
\{2,4,6\}\subseteq\{1,2,3,4,5,6\}
$$

## Event Unions and Intersections

Let $A$ and $B$ be events of a sample space $\Omega$

The **union of $A$ and $B$** is the set of all outcomes in $\Omega$ that are in *either $A$ or $B$.*

Furthermore, the **intersection of $A$ and $B$** is the set of all outcomes in $\Omega$ that are in *both $A$ and $B$.*

## Event Complements

The **complement (of an event $A$)** of a sample space $\Omega$, denoted $A^c$, $\bar A$, or $A'$, is the set of all elements in $\Omega$ that are not in $A$:

$$
A^c=\Omega\setminus A
$$

Furthermore,

$$
A\cup A^c=\Omega
$$

## Disjoint Events

Events $A$ and $B$ are called **disjoint** if

$$
A\cap B=\emptyset
$$

That is, $A$ and $B$ cannot occur simultaneously as the outcome of a random experiment. Disjoint events are also called **mutually exclusive**.

## DeMorgan’s Laws

The complement of the union of events is the intersection of the events’ complements.

For two events $A$ and $B$, this means that

$$
(A\cup B)^c=A^c\cap B^c
$$

For $n$ events $A_1,A_2,\dots,A_n$,

$$
\left(\bigcup_{i=1}^n A_i\right)^c=\bigcap_{i=1}^n (A_i)^c
$$

Likewise, the intersection of events is the union of the event’s complements.

# Probability

---

## The Probability Function

Let $\Omega$ be a countable sample space of a random experiment. Then the **probability function $P$ on $\Omega$** is a function satisfying

1.  
    
    $$
    \forall \omega\in\Omega,~P(\omega)\geq 0
    $$
    
2.  
    
    $$
    \sum_{\omega\in\Omega} P(\omega)=1
    $$
    
3.  
    
    $$
    \forall A\subseteq \Omega,~P(A)=\sum_{\omega\in A} P(\omega)
    $$
    

## Inclusion-Exclusion Principle

The inclusion exclusion principle is a method of counting the elements in the union of finite sets.

### Two Elements

Let $A$ and $B$  be sets. Then,

$$
|A\cup B|=|A|+|B|-|A\cap B|
$$

### Three Elements

Let $A$, $B$ and $C$ be sets. Then,

$$
|A\cup B\cup C|=|A|+|B|+|C|-|A\cap B|-|A\cap C|- |B\cap C|+|A\cap B\cap C|
$$

### Applications to Probability

While the inclusion-exclusion principle fundamentally applies to the magnitude of sets, the same properties hold for the probabilities of *events*; for instance,

$$
P(A\cup B)=P(A)+P(B)-P(A\cap B)
$$

where $A$ and $B$ are events of the same sample space.

## Probability Properties

### Probability of an Event Complement

Let $A$ be an event.

$$
P(A^c)=1-P(A)
$$

### Probability of the Empty Set

The probability of the empty set is defined to be 0:

$$
P(\emptyset):=0
$$

### Probability of Disjoint Events

Let $A$ and $B$ be disjoint events.

Then,

$$
P(A\cup B)=P(A)+P(B)
$$

More generally, let $A_1,A_2,\dots,A_n$ be a sequence of pairwise disjoint events. Then,

$$
P(A_1\cup A_2\cup\dots\cup A_n)=\sum_{i=1}^nP(A_i)
$$

## Conditional Probability

The probability that an event $A$ has occurred under the condition that event $B$ has occurred, written $P(A\mid B)$ is

$$
P(A\mid B)=\frac{P(A\cap B)}{P(B)}
$$

or

$$
P(A\cap B)=P(A\mid B)\cdot P(B)
$$

## Event Independence

Events $A$ and $B$ are called **independent** if the occurrence of one event does not affect the probability of occurrence of the other. In other words,

$$
P(A\mid B)=P(A)~~\text{and}~~P(B\mid A)=P(B)
$$

This property can also be verified using the following theorem.

> **Theorem.**
> 
> 
> Let $A$ and $B$ be events.
> 
> $$
> P(A\cap B)=P(A)\cdot P(B)
> $$
> 
> *if and only if* $A$ and $B$ are independent.
> 

## Bayes’ Theorem

Let $A$ and $B$ be events.

$$
P(A\mid B)=\frac{P(B\mid A)\cdot P(A)}{P(B)}
$$

### General Form

Let $A$ be an event and let $B_1,B_2,\dots B_n$ be a sequence of pairwise disjoint events whose union is the sample space. Then,

$$
P(B_i\mid A)=\frac{P(A\cap B_i)}{P(A)}
$$

and

$$
P(B_i\mid A)=\frac{P(A\mid B_i)\cdot P(B_i)}{\sum_{i=1}^n P(A\mid B_i)\cdot P(B_i)}
$$

for any $B_i$.

## Law of Total Probability

Let $A$ be an event and let $B_1,B_2,\dots B_n$ be a sequence of pairwise disjoint events whose union is the sample space. Then,

$$
P(A)=\sum_{i=1}^nP(A\cap B_i)=\sum_{i=1}^nP(A\mid B_i)P(B_i)
$$

# Counting

---

## Fundamental Principle of Counting

Consider an $n$-tuple $(a_1,a_2,\dots,a_n)$. If there are $k_1$ possible values for the first element, $k_2$ possible values for the second element, and so on, there are

$$
\prod_{i=1}^n k_i
$$

possible $n$-tuples.

## Distinct Items

Items $a$ and $b$ are called *distinct* if the ordering $(a,b)$ is not equivalent to the ordering $(b,a)$.

## Permutations

The number of ways to order $n$ distinct items is

$$
n!=n\cdot(n-1)\cdot(n-2)\cdot...\cdot 2\cdot 1=\prod_{i=1}^ni
$$

The number of ways to select an *ordered* subset of $k$ items from a group of $n$ distinct items is

$$
\begin{aligned}_nP_k &= \frac{n!}{(n-k)!}\\ &=\frac{n\cdot(n-1)\cdot ...\cdot \cancel{(n-k)}\cdot \cancel{(n-k-1)}\cdot \cancel{...\cdot 1}}{\cancel{(n-k)}\cdot\cancel{(n-k-1)}\cdot\cancel{...\cdot 1}} \\ &=n\cdot(n-1)\cdot ...\cdot(n-k+1)\\&=\prod_{i=n-k+1}^{n}i\end{aligned}
$$

This is consistent with the fundamental principle of counting.

## Combinations

The number of ways to select an *unordered* subset of $k$ items from a group of $n$ distinct items is

$$
\binom{n}{k}={}_nC_k=\frac{n!}{(n-k)!\cdot k!}
$$

## Miscounting

> **Example.**
> 
> 
> A two-pair in poker is a five-card hand consisting of two pairs of two distinct ranks and a single card of a third rank. For instance,
> 
> $$
> \newcommand{\card}[2]{\boxed{\overset{\displaystyle #2}{\overset{\frac{}{}}{#1}}}}\card{9}{\clubs}~\card{9}{\hearts}~\card{8}{\spades}~\card{2}{\diamonds}~\card{2}{\clubs}
> $$
> 
> represents a two-pair hand. How many distinct two pair poker hands are there?
> 

### Correct Solution

Consider a hand of the form

$$
\newcommand{\card}[2]{\boxed{\overset{\displaystyle #2}{\overset{\frac{}{}}{#1}}}}\card{A}{?}~\card{A}{?}~\card{B}{?}~\card{B}{?}~\card{C}{?}
$$

where $A$, $B$, and $C$ are ranks in $\{\text{A},2,3,\dots,9,10,\text{J},\text{Q},\text{K}\}$.

1. The number of ways to select the ranks of two pairs is $_{13}C_2=78$.
2. The number of ways to select the rank of the remaining single card is $_{11}C_1=11$.
3. The number of ways to select the suits of the cards is $_4C_2\cdot {}_4 C_2\cdot {}_4C_1=144$

The total number of two-pair poker hands is $123,552$.

### Incorrect Solution

1. There are **52** choices for the first card.
2. There are **3** choices for the second card to match the first.
3. There are **50** choices for the third card.
4. There are **3** choices for the fourth card to match the third.
5. There are **48** choices for the fifth card.

The total number of two-pair poker hands is $1,123,200$.

## Permutations of Non-Distinct Objects

The number of ways to arrange a complete group of $n$ distinct items where the $k$th item $o_j$ has multiplicity $i_k$ (all items $o_{j_n}$ are indistinguishable)

$$
(o_{1_1},o_{1_2},\dots,o_{1_{i_1}},o_{2_1},o_{2_2},\dots,o_{2_{i_2}},\dots,\dots,o_{n_1},o_{n_2},\dots,o_{n_{i_n}})
$$

is

$$
\frac{n!}{i_1!\cdot i_2!\cdot ...\cdot i_n!}=\frac{n!}{\prod_{j=1}^n i_j!}
$$

## Probability as Relative Frequency

Let $\Omega$ be a sample space and let $A\subseteq \Omega$ be an event. If all elements of $\Omega$ are equally likely to occur, then

$$
P(A)=\frac{n(A)}{n(\Omega)}
$$

# Discrete Random Variables

---

## Random Variable

Let $\Omega$ be a sample space.

A **random variable $X:\Omega\to\R$** is a function such that assigns each value of the sample space to a real number.

### Random Variable Probability Notation

Let $\Omega$ be a sample space, and let $X$ be a random variable of $\Omega$. Let $E$ be an event. The probability that $X$ takes on a value in $E$ is written $P(X\in E)$ and denotes

$$
P(X\in E):=P(\{\omega\in\Omega :X(\omega)\in E\})
$$

Similarly, let $x\in\Omega$. The probability that $X$ takes the value $x$ is written $P(X=x)$ and denotes

$$
P(X=x):=P(\{\omega\in\Omega :X(\omega)=x\})
$$

### Discrete Random Variable

Let $X$ be a random variable. $X$ is called **discrete** if the *image* of $X$ is a countable set. For instance, if $X:\Omega\to S$ where $S\subseteq \Z$, then $X$ is a discrete random variable.

## Probability Mass Function

Let $X$ be a *discrete* random variable. A **probability mass function $m:\R\to[0,1]$ of** $X$ is a function such that

$$
m(x)=\begin{cases}P(X=x)&\text{where $x\in S$}\\0&\text{otherwise}\end{cases}
$$

satisfying

$$
\left(\sum_{x\in X} m(x)\right)=1
$$

In other words,

$$
\left(\sum_{x\in X}P(X=x)\right)=1
$$

## Expected Value

Let $X$ be a discrete random variable.

The **expected value of $X$**, commonly denoted $\mu$ or $E[X]$ is the theoretical long-run average value of $X$, given as

$$
E[X]=\sum_{x\in X} x\cdot P(X=x)
$$

Expected value can also be thought of as the “center” of the distribution of the values of $X$.

## Variance

Let $X$ be a discrete random variable.

The **variance of** $X$, written $\sigma^2$ or $V[X]$, measures the *spread* of $X$ and is defined as

$$
V[X]=E[(X-E[X])^2]=\sum_{x\in X}(x-E[X])^2\cdot P(X=x)
$$

In other words, variance is the average squared deviation of the values of $X$ from the expected value (the “center”).

### Alternate Method for Computing Variance

Because variance is defined as $V[X]=E[(X-E[X])^2]$, we may expand the expression $(X-E[X])^2$ to yield

$$
V[X]=E[X^2]-E[X]^2
$$

## Standard Deviation

Let $X:\Omega\to S$ be a discrete random variable.

The **standard deviation of** $X$, written $\sigma$ or $\text{SD}[X]$ is defined as the square root of the variance

$$
\text{SD}[X]=\sqrt{V[X]}
$$

The standard deviation may be used as opposed to the variance as a measure of spread as standard deviation takes the same unit as $X$ when the values of $X$ represent measurable values in some unit.

## Cumulative Distribution Function

Let $X$ be a discrete random variable with probability mass function $P$.

The **cumulative distribution function (CDF) of $X$**, is a function $F:\R\to[0,1]$ defined by

$$
F(b)=P(x\leq b)=\sum_{x\in\{x\leq b\}}P(x)
$$

where $\{x\leq b\}$ denotes the set of all values of $x\in X$ where $x\leq b$.

### Properties

Let $F$ be a cumulative distribution function. Then,

1. $F$ is non-decreasing

$$
\forall a,b\in\R,~a<b\implies F(a)\leq F(b)
$$

1. $F$ is *right-continuous*
    
    $$
    \lim_{x\to c^+}F(x)=F(c)
    $$
    
2.  
    
    $$
    \lim_{x\to\infty} F(x)=1~~\text{and}~~\lim_{x\to -\infty}F(x)=0
    $$
    

## Bernoulli Trials, Distributions, and Processes

### Bernoulli Trial / Bernoulli Random Variable

A **Bernoulli trial** is a random experiment with exactly two possible outcomes, often denoted “success” or “failure”.

### Bernoulli Distribution

A **Bernoulli distribution with parameter $p$** which describes a random variable $X$ is described by the probability distribution

$$
P(X=1)=p~~\text{and}~~P(X=0)=1-p
$$

### Bernoulli Process / Bernoulli Sequence

A **Bernoulli process** is an arbitrary-length or infinite sequence of independent and evenly distributed Bernoulli random variables.

Random population samples are often modeled by Bernoulli sequences; for instance, a random survey of STA247 students asking whether or not they enjoy the course (the correct answer is *no*).

# Discrete Probability Distributions

---

## Binomial Distribution

A **binomial distribution with parameters $n$ and $p$** which describes a random variable $X$, denoted $X\sim \text{Bin}(n,p)$  or $X\sim B(n,p)$, is described by the probability mass function

$$
P(X=k)=\binom{n}{k}\cdot p^k\cdot (1-p)^{n-k}
$$

<aside>
💡 **Binomial Coefficients**

Recall that

$$
\binom{n}{k}={}_nC_k=\frac{n!}{(n-k)!\cdot k!}
$$

describes the number of ways there are to choose an unordered subset of $k$ elements from $n$ elements.

</aside>

### Expected Value and Variance

1. $E[X]=np$
2. $V[X]=np(1-p)$

### Interpretation, Usage, and Examples of Modeling Applications

The binomial distribution models the probability $P(X=k)$ of there being $k$ “successes” over a sample of size $n$ with a probability of success $p$. Some examples include finding the probability that: 

1. $k$ heads turn up when flipping a biased coin that has a probability $p$ of turning up heads.

## Poisson Distribution

A **Poisson distribution with parameter $\lambda$**  which describes a discrete random variable $X$, denoted $X\sim \text{Pois}(\lambda)$, is described by the probability mass function

$$
P(X=k)=\frac{\lambda^ke^{-\lambda}}{k!}
$$

where $\lambda >0$ and $k\in\N$.

### Expected Value and Variance

1. $E[X]=V[X]=\lambda$ 

### Interpretation, Usage, and Examples of Modeling Applications

The Poisson distribution models the probability $P(X=k)$ of there being $k$ number of occurrences of some event over a fixed period of time or space when these events occur independently at some fixed rate $\lambda$. Some examples include finding the probability that:

1. The number of meteorites that strike Earth in a year is $k$ when the average number of meteorites that strike the in a year is $\lambda$.
2. The number of chocolate chips in a cookie is $k$ when the average number of chips in a cookie is $\lambda$.

## Geometric Distribution

A **geometric distribution with *success parameter $p$*** which describes a discrete random variable $X$, denoted $X\sim \text{Geom}(p)$, is described by the probability mass function

$$
P(X=k)=(1-p)^{k-1}p
$$

where $k\in\N$.

### Expected Value and Variance

1. $E[X]=\frac{1-p}{p}$
2. $V[X]=\frac{1-p}{p^2}$

### Interpretation, Usage, and Examples of Modeling Applications

The geometric distribution models the probability $P(X=k)$ of there being $k$ “failures” *before* the first success, where success occurs at some fixed probability $p$. Some examples include:

1. The probability that a die comes up $k$ times on a number 1-5, before it comes up on a six.

### Memorylessness Property

A random variable $X$ described by geometric distribution is somewhat unique that it satisfies the property

$$
P(X>m+n\mid X>n)=P(X>m)
$$

for all $m,n\geq 0$.

## Negative Binomial Distribution - Course Definition

***Note**: This distribution has two conventional interpretations that differ slightly. This is the one used in the course. The differences between the two will be highlighted in red.*

A **negative binomial distribution with parameters $r$ and $p$** which describes a discrete random variable $X$ is described by the probability mass function

$$
P(X=k)=\color{red}\binom{k+r-1}{r-1}p^r(1-p)^{k}
$$

where $r\in\N$ and $k\in\N$.

### Expected Value and Variance

1. $E[X]=\frac{r(1-p)}{p}$
2. $V[X]=\frac{r(1-p)}{p^2}$

### Interpretation, Usage, and Examples of Modeling Applications

The negative binomial distribution is a generalization of the geometric distribution in that it models the probability $P(X=k)$ of there being $k$ “failures” and $k+r$ overall trials before the $r$th “success”, where success occurs at some fixed probability $p$. Some examples include:

1. The probability that one will have to survey $k$ male students at UCLA before finding $r$ female students, assuming a proportion $p$ of female students.

## Negative Binomial Distribution - Alternate Definition

A **negative binomial distribution with parameters $r$ and $p$** which describes a discrete random variable $X$ is described by the probability mass function

$$
P(X=k)=\color{red}\binom{k-1}{r-1}p^r(1-p)^{k-r}
$$

where $r\in\N$ and $k\in\N,~k\geq r$.

### Expected Value and Variance

1. $E[X]=\frac{r(1-p)}{p}$
2. $V[X]=\frac{r(1-p)}{p^2}$

### Interpretation, Usage, and Examples of Modeling Applications

The negative binomial distribution is a generalization of the geometric distribution in that it models the probability $P(X=k)$ of there being $k$ trials before the $r$th “success”, where success occurs at some fixed probability $p$. Some examples include:

1. The probability that one will have to survey $k$ students at UCLA before finding $r$ female students, assuming a proportion $p$ of female students.

## Hypergeometric Distribution

A **hypergeometric distribution with parameters $r$, $N$, and $n$** which describes a discrete random variable $X$ is described by the probability mass function

$$
P(X=k)=\frac{\binom{r}{k}\binom{N-r}{n-k}}{\binom{N}{n}}
$$

where $\max(0,~n-(N-r))\leq k\leq \min(n,r)$.

### Expected Value and Variance

1. $E[X]=n\cdot\frac{r}{N}$
2. $V[X]=n\cdot\frac{r}{N}\cdot\left(1-\frac{r}{N}\right)\left(\frac{N-n}{N-1}\right)$

### Interpretation, Usage, and Examples of Modeling Applications

Consider a bag of $N$ balls, $r$ white balls, and $N-r$ black balls, and a sample of $n$ balls is drawn *without replacement*. A hypergeometric distribution models the probability $P(X=k)$ that $k$ white balls are drawn from the bag.

# Continuous Random Variables

---

## Probability Density Function

Let $X$ be a continuous random variable. A **probability density function $f$ of** $X$ is a function satisfying

1.  
    
    $$
    \forall x\in\R,~f(x)\geq 0
    $$
    
2.  
    
    $$
    \int_{-\infty}^{\infty} f(x)\,dx=1
    $$
    
3.  
    
    $$
    P(a\leq X\leq b)=\int_a^b f(x)\,dx
    $$
    

more generally,

$$
\forall \mathcal S\subseteq\R,~\int_{\mathcal S} f(x)\,dx
$$

## Expected Value

Let $X$ be a continuous random variable described by a probability density function $f$. The **expected value of $X$**, denoted $E[X]$, is given by

$$
E[X]=\int_{-\infty}^\infty xf(x)\,dx
$$

More generally, for any real valued, function composition $g(X)$ of $X$,

$$
E[g(X)]=\int_{-\infty}^\infty g(x)f(x)\,dx
$$

## Variance

Let $X$ be a continuous random variable described by a probability density function $f$. The **variance of $X$**, denoted $V[X]$, is given by

$$
V[X]=E[(X-E[X])^2]=\int_{-\infty}^\infty (x-E[X])^2f(x)\,dx
$$

or equivalently,

$$
V[X]=E[X^2]-(E[X])^2
$$

## Cumulative Distribution Function

Let $X$ be a random continuous variable. with probability density function $f$. The **cumulative distribution function of $X$** is the function $F$ satisfying

$$
F(x)=P(X\leq x)
$$

given as

$$
F(x)=\int_{-\infty}^x f(t)\,dt
$$

## CDF Percentiles

Let $X$ be a random continuous variable with probability density function $f(x)$. The $k$**th percentile of $X$,** is the value $q$ satisfying

$$
P(x\leq q)=\frac{k}{100}
$$

# Common Properties of Discrete and Continuous Random Variables

---

## Markov’s Inequality

Let $X:\Omega\to S$ be a *non-negative *****random variable. Then for all $a>0$,

$$
P(X\geq a)\leq \frac{E[X]}{a}
$$

## Chebyshev’s Inequality

Let $X$ be a random variable with a *finite* mean and variance. Then for all $a>0$,

$$
P(|X-E[X]|\geq a\,\text{SD}[X])\leq \frac{1}{a^2}
$$

Chebyshev’s inequality is a corollary of Markov’s inequality.

## Properties of Expected Value and Variance

Let $X$ and $Y$ be random variables. And let $a,b\in\R$.

### Expected Value

- $E[aX+b]=a\cdot E[X]+b$
- $E[X+Y]=E[X]+E[Y]$
- $E[aX+bY]=a\cdot E[X]+b\cdot E[Y]$
- $\text{$X$ and $Y$ are independent}\implies E[XY]=E[X]E[Y]$

### Variance

- $V[aX+b]=a^2\cdot V[X]$
- $\text{$X$ and $Y$ are independent}\implies V[X+Y]=V[X]+V[Y]$
- $\text{$X$ and $Y$ are independent}\implies V[aX+bY]=a^2\cdot V[X]+b^2\cdot V[Y]$

# Common Continuous Distributions

---

## Exponential Distribution

An **Exponential distribution with parameter $\lambda$**  which describes a continuous random variable $X$, denoted $X\sim \text{Exp}(\lambda)$, is described by the probability density function

$$
f(x)=\begin{cases} \lambda e^{-\lambda x}& x\geq 0\\0& x< 0\end{cases}
$$

where $\lambda >0$.

### Expected Value and Variance

1. $E[X]=\frac{1}{\lambda}$
2. $V[X]=\frac{1}{\lambda^2}$

### Interpretation, Usage, and Examples of Modeling Applications

The exponential distribution models the probability $P(a\leq X \leq b)=\int_a^b f(x)\,dx$ of an event occurring between $a$ and $b$ units of space or time when the number of occurrences of such events occur independently at some fixed rate $\lambda$. Some examples include finding the probability that:

1. The probability that you receive a letter within the mail in the next $k$ days when you receive, on average, $\lambda$ letters per day is given as
    
    $$
    P(X\leq k)=\int_0^kf(t)\,dt
    $$
    
    where the random variable $X$ describes the time until your next letter, and
    
    $$
    X\sim \text{Exp}(\lambda)
    $$
    

## Gamma Distribution

A **Gamma distribution with shape parameter $\alpha$ and scale parameter $\beta$** which describes a continuous random variable $X$, denoted $X\sim \Gamma(\alpha,\beta)$ or $X\sim\text{Gamma}(\alpha,\beta)$, is described by the probability density function

$$
f(x)=\begin{cases}\displaystyle\frac{x^{\alpha-1}e^{-x/\beta}}{\Gamma(\alpha)\beta^\alpha}  &x>0\\0&x\leq 0\end{cases}
$$

where $\alpha,\beta>0$, and $\Gamma$ denotes the gamma function.

### Expected Value and Variance

1. $E[X]=\alpha\beta$
2. $V[X]=\alpha\beta^2$

### Interpretation, Usage, and Examples of Modeling Applications

The gamma distribution is a useful model for a wide variety of applications. One common one is:

1. The probability $P(a\leq X\leq b)$ that $\alpha$ events occur between $a$ and $b$ units of time where, on average, the events occur $\beta$ units of time apart, and such events occur independently. In this case, the gamma distribution is a generalization of the exponential distribution.

# Multivariate / Joint Distributions

---

## Joint Probability Mass Function

Let $X$ and $Y$ be discrete random variables defined on the same sample space. Then, the **joint probability mass function** **of $X$ and $Y$** is the function $f:\R^2\to\R$ satisfying

$$
f(x,y)=P(X=x,Y=y)=P(X=x\cap Y=y)
$$

## Joint Probability Density Function

Let $X$ and $Y$ be continuous random variables defined on the same common space. The **joint probability density function of $X$ and $Y$** is the function $f:\R^2\to\R$ satisfying

1.  
    
    $$
    \forall x,y,~f(x,y)\geq 0
    $$
    
2.  
    
    $$
    \int_{-\infty}^\infty\int_{-\infty}^\infty f(x,y)\,dy\,dx=1
    $$
    
3.  
    
    $$
    \forall S\subseteq\R^2,~P((X,Y)\in S)=\iint_S f(x,y)\,dy\,dx
    $$
    

## Joint Cumulative Distribution Functions

### Discrete

Let $X$ and $Y$ be discrete random variables. Let $f$ be their joint mass function. The **joint cumulative distribution function** **of $X$ and $Y$** is the function $F$ given as

$$
F(x,y)=P(X\leq x,Y\leq y)=\sum_{a=-\infty}^x\sum_{b=-\infty}^y f(a,b)
$$

### Continuous

Let $X$ and $Y$ be continuous random variables. Let $f$ be their joint density function. The **joint cumulative distribution function of $X$ and $Y$** is the function $F$ given as

$$
F(x,y)=P(X\leq x,Y\leq y)=\int_{-\infty}^x\int_{-\infty}^y f(s,t)\,dt\,ds
$$

Additionally,

$$
\frac{\partial ^2}{\partial x\,\partial y}F(x,y)=f(x,y)
$$

## Marginal Probability Mass Function

Let $X$ and $Y$ be discrete random variables of the same sample space. The **marginal probability function of $X$** is the function $f_X$ given as

$$
f_X(x)=P(X=x)=\sum_{y\in Y}P(X=x,Y=y)
$$

similarly, the **marginal probability function of $Y$** is the function $f_Y$ given as

$$
f_Y(y)=P(Y=y)=\sum_{x\in X}P(X=x,Y=y)
$$

## Marginal Probability Density Function

Let $X$ and $Y$ be continuous random variables of the same sample space. The **marginal probability function of $X$** is the function $f_X$ given as

$$
f_X(x)=\int_{y\in Y}f(x,y)\,dy
$$

similarly, the **marginal probability function of $Y$** is the function $f_Y$ given as

$$
f_Y(y)=\int_{x\in X}f(x,y)\,dx
$$

## Determining Independence of Variables

Let $X$ and $Y$ be random variables with marginal probability functions $f_X$ and $f_Y$.

Then, if

$$
\forall (x,y)\in X'\cup Y',~f(x,y)=f_X(x)\cdot f_Y(y)
$$

where $X'$ and $Y'$ denote the supports of $f_X$ and $f_Y$ respectively if $X$ and $Y$ are continuous, and their domains otherwise, then $X$ and $Y$ are independent.

## Expected Value

### Discrete

Let $X$ and $Y$ be discrete random variables defined on the same sample space. Then, the **expected value of $g(X,Y)$** is given as

$$
E[g(X,Y)]=\sum_{x\in X}\sum_{y\in Y} g(x,y)\cdot P(x=X,y=Y)
$$

### Continuous

$$
E[g(X,Y)]=\int_{-\infty}^\infty\int_{-\infty}^\infty g(x,y)\cdot f(x,y)\,dy\,dx
$$

## Covariance

Let $X$ and $Y$ be random variables. Then, the **covariance of $X$ and $Y$** is given as

$$
\sigma_{XY}=\text{Cov}(X,Y)=E[(X-E[X])(Y-E[Y])]=E[XY]-E[X]E[Y]
$$

### Properties

Let $a,b,c,d$ be constants, and let $X$, $Y$, and $Z$ be continuous random variables:

- $\text{Cov}(X,X)=V[X]$
- $\text{Cov}(aX+b,cY+d)=ac\,\text{Cov}(X,Y)$
- $\text{Cov}(X,Y)=\text{Cov}(Y,X)$
- $\text{Cov}(aX,bY+cZ)=ab\,\text{Cov}(X,Y)+ac\,\text{Cov}(X,Z)$
- If $X$ and $Y$ are independent, then $\text{Cov}(X,Y)=0$
    - **Note**: If $\text{Cov}(X,Y)=0$, then $X$ and $Y$ may or may not be independent

## Correlation

Let $X$ and $Y$ be random variables. Then, the **correlation between $X$ and $Y$** is given as

$$
\rho =\frac{\text{Cov}(X,Y)}{\sqrt{V[X]V[Y]}}
$$

## Properties of Expected Value and Variance

Let $X$ and $Y$ be random variables, and let $a$ and $b$ be constants:

- $E[aX+bY+c]=aE[X]+bE[Y]+c$
- $\text{$X$ and $Y$ are independent}\implies E[XY]=E[X]\cdot E[Y]$
- $V[X+Y]=V[X]+V[Y]+2\text{Cov}(X,Y)$
- $V[aX+bY]=a^2V[X]+b^2V[Y]+2ab\text{Cov}(X,Y)$

## Conditional Distributions

### Conditional Probability Mass Function

Let $X$ and $Y$ be discrete random variables. Let $f$ be a joint probability mass function defined by

$$
f(x,y)=P(X=x,Y=y)
$$

then,

$$
P(X=x\mid Y=y)=f_{X|Y}(x\mid Y=y)=\frac{f(x,y)}{f_Y(y)}=\frac{P(X=x,Y=y)}{P(Y=y)}
$$

and

$$
P(Y=y\mid X=x)=f_{Y|X}(y\mid X=x)=\frac{f(x,y)}{f_X(x)}=\frac{P(X=x,Y=y)}{P(X=x)}
$$

where $f_{Y|X}(y\mid X=x)$ is the probability mass function of $Y$ given a fixed value $x$ of $X$ and $f_{X|Y}(x\mid Y=y)$ is the probability mass function of $X$ given a fixed value $y$ of $Y$.

### Conditional Probability Density Function

Let $X$ and $Y$ be continuous random variables with joint probability density function $f(x,y)$. Then,

$$
f_{Y|X}(y\mid X=x)=\frac{f(x,y)}{f_X(x)}\quad\text{and}\quad f_{X|Y}(x\mid Y=y)=\frac{f(x,y)}{f_Y(y)}
$$

where $f_{Y|X}(y\mid X=x)$ is the probability density function of $Y$ given a fixed value $x$ of $X$ and $f_{X|Y}(x\mid Y=y)$ is the probability density function of $X$ given a fixed value $y$ of $Y$.

## Conditional Expected Value

### Discrete

Let $X$ and $Y$ be discrete random variables. Then, the **condional expected value** of $Y$ given $X=x$ is

$$
E[Y\mid X=x]=\sum_{y\in Y}y\cdot P(Y=y\mid X=x)
$$

and vice versa.

### Continuous

Let $X$ and $Y$ be continuous random variables. Then, the **condional expected value** of $Y$ given $X=x$ is

$$
E[Y\mid X=x]=\int_{y\in Y}y\cdot f_{Y|X}(y\mid X=x)\,dy
$$

and vice versa.

# The Normal Distribution

---

## Normal Distribution

A **normal distribution** with location parameter $\mu$ and scale parameter $\sigma^2>0$ which describes a continuous random variable $X$, denoted $X\sim \text{Norm}(\mu,\sigma^2)$, is described by the probability density function

$$
f(x)=\frac{1}{\sigma \sqrt{2\pi}}e^{-(x-\mu)^2/2\sigma^{2}}
$$

where $\sigma^2 >0$.

### Expected Value and Variance

1. $E[X]=\mu$
2. $V[X]=\sigma^2$

### Standard Normal Distribution

A standard normal distribution is defined by the normal distribution with parameters $\mu=0$ and $\sigma^2=1$.

Let $X$ be a random variable with $X\sim \text{Norm}(\mu,\sigma^2)$, then $Z\sim\text{Norm}(0,1)$ where

$$
Z=\frac{X-\mu}{\sigma}
$$

### Linear Combination of Normal Variables

> **Theorem.**
> 
> 
> Let $X_1,X_2,\dots X_n$ be continuous random variables. Let $x_1,x_2,\dots ,x_n$ be constants. Let $c$ be a constant.
> 
> Then,
> 
> $$
> x_1X_1+x_2X_2+\dots +x_nX_n+c
> $$
> 
> is also normally distributed.
> 

# Central Limit Theorem

---

## Statistic

A **statistic** is a function  $T$ of random variables $X_1,X_2,\dots,X_n$. Let $x_1,x_2,\dots x_n$ be observations for these random variables. Then, the corresponding observation fo the sample statistic is given as

$$
T(x_1,x_2,\dots,x_n)
$$

## Random Sample

A sample of random variables $X_1,X_2,\dots,X_n$ is called **random** if $X_1,X_2,\dots, X_n$ are independent and identically distributed.

## Sample Statistic

A **sample statistic** is a statistic computed from the observations from a sample of size $n$.

When taking multiple samples of size $n$ of the same population, the sample statistics are likely to vary.

**Examples:**

- Sample mean, median, mode, standard deviation, variance

## Sample Distribution

Let $X$ be sample statistic of random variables $X_1,X_2,\dots X_n$. The probability distribution that describes $X$ is called its **sampling distribution**.

## Sample Mean

Let $X_1,X_2,\dots, X_n$ be a random sample. The sample mean of $X_n$, written, $\overline{X_n}$, is given by

$$
\overline{X_n}=\frac{1}{n}\sum_{i=1}^nX_i
$$

## Central Limit Theorem

Let $X_1,X_2,\dots,X_n$ be independent and identically distributed random variables $E[X_i]=\mu$ and $V[X_i]=\sigma^2$ for some fixed $\mu$ and $\sigma^2$. Then,

$$
Y_n=\frac{\overline{X_n}-\mu}{\sigma}\sqrt{n}
$$

converges in distribution to $Y\sim\text{Norm}(0,1)$ as $n$ approaches infinity.