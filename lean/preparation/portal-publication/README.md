# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Asymptotic growth of the Hofstadter consecutive-sum sequence

## Original statement

    Does the Hofstadter consecutive-sum sequence satisfy $a_n=n+o(n)$ as $n\to\infty$? Equivalently, does $a_n/n$ tend to $1$?

## Source or original work

    Douglas Hofstadter’s asymptotic question as recorded by Paul Erdős, Problems and results on combinatorial number theory III, 1977, printed p. 71. The precise growth conjecture is stated in the discussion of Erdős Problem 423.

## Definitions and assumptions

    Index the Hofstadter consecutive-sum sequence by the positive integers. Set $a_1=1$ and $a_2=2$. For each $k\ge 3$, append the least integer strictly greater than $a_{k-1}$ that equals a sum of at least two consecutive earlier terms.
    
    $$a_k=\min\left\{\sum_{\ell=i}^{j} a_\ell \;\middle|\; 1\le i<j<k,\ \sum_{\ell=i}^{j}a_\ell>a_{k-1}\right\}.$$
    
    The sum of the last two earlier terms makes the set of candidates nonempty. The sequence begins $1,2,3,5,6,8,10,11,\ldots$.
