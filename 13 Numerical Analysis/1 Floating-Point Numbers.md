### big-O notation
- upper bound on relative magnitude

---
### big-O notation formula
$$
\begin{lgathered}
f(h)=O(g(h))\iff\lim_{h\rightarrow0}\sup|\frac{f(h)}{g(h)}|<\infty
\end{lgathered}
$$

---
### little-o notation
- relative magnitude equal zero

---
### little-o notation formula
$$
\begin{lgathered}
f(h)=o(g(h))\iff\lim_{h\rightarrow0}|\frac{f(h)}{g(h)}|=0
\end{lgathered}
$$

---
### time complexity
- number of operations performed as function of input size

---
### time complexity formula
$$
\begin{lgathered}
T(n)=O(f(n))
\end{lgathered}
$$

---
### space complexity
- maximum amount of memory required as function of input size

---
### space complexity formula
$$
\begin{lgathered}
S(n)=O(g(n))
\end{lgathered}
$$

---
### polynomial evaluation
- compute output of polynomial at particular input

---
### polynomial evaluation formula
$$
\begin{lgathered}
p(x)=\sum_{k=0}^{n}c_kx^k\\
c=\text{coefficient}\\
x=\text{variable}
\end{lgathered}
$$

---
### direct polynomial evaluation
- evaluate each power directly

---
### direct polynomial evaluation formula
$$
\begin{lgathered}
x,x^2=x\cdot x,x^3=x\cdot x\cdot x,\dots,x^n=\prod_{k=1}^nx\\
T(\cdot)=\frac{n(n+1)}{2}\\
T(+)=n\\
T(n)=O(n^2)\\
S(n)=O(1)\\
x=\text{variable}\\
T=\text{time complexity}\\
S=\text{space complexity}
\end{lgathered}
$$

---
### succesive polynomial evaluation
- evaluate each power successively

---
### succesive polynomial evaluation formula
$$
\begin{lgathered}
x,x^2=x\cdot x,x^3=x^2\cdot x,\dots,x^n=x^{n-1}\cdot x\\
T(\cdot)=2n-1\\
T(+)=n\\
T(n)=O(n)\\
S(n)=O(1)\\
x=\text{variable}\\
T=\text{time complexity}\\
S=\text{space complexity}
\end{lgathered}
$$

---
### horners polynomial evaluation
- evaluate factorized polynomial

---
### horners polynomial evaluation formula
$$
\begin{lgathered}
p(x)=c_0+x(c_1+x(c_2+\dots+xc_{n}))\iff\begin{cases}
b_n=c_n\\
b_k=c_k+xb_{k+1}\\
k=n-1,n-2,\dots,0\\
p(x)=b_0
\end{cases}\\
T(\cdot)=n\\
T(+)=n\\
T(n)=O(n)\\
S(n)=O(1)\\
x=\text{variable}\\
T=\text{time complexity}\\
S=\text{space complexity}
\end{lgathered}
$$

---
### binary number
- base-2 number system

---
### binary number formula
$$
\begin{lgathered}
x=\pm\sum_{k=-\infty}^{m}b_k2^{k}\in\set{0,1,2,3,4,5,6,7,8,9}\iff b_k=\lfloor\frac{x}{2^{k}}\rfloor\text{ mod }2\in\set{0,1}\\
k=0,\dots,\lfloor\frac{\log x}{\log2}\rfloor\\
x<(\cdot)\implies k>0\\
x>(\cdot)\implies k<0\\
x=\text{digit}\\
b=\text{bit}
\end{lgathered}
$$

---
### half precision
- represent floating-point number with 16 bits

---
### half precision formula
$$
\begin{lgathered}
\#s=1\\
\#p=5\implies B=15\\
\#f=10\\
t=11\\
\#=\text{number of bits}\\
s=\text{sign}\\
p=\text{real exponent}\\
B=\text{bias}\\
f=\text{fraction}\\
t=\text{significand}
\end{lgathered}
$$

---
### single precision
- represent floating-point number with 32 bits

---
### single precision formula
$$
\begin{lgathered}
\#s=1\\
\#p=8\implies B=127\\
\#f=23\\
t=24\\
\#=\text{number of bits}\\
s=\text{sign}\\
p=\text{real exponent}\\
B=\text{bias}\\
f=\text{fraction}\\
t=\text{significand}
\end{lgathered}
$$

---
### double precision
- represent floating-point number with 64 bits

---
### double precision formula
$$
\begin{lgathered}
\#s=1\\
\#p=11\implies B=1023\\
\#f=52\\
t=53\\
\#=\text{number of bits}\\
s=\text{sign}\\
p=\text{real exponent}\\
B=\text{bias}\\
f=\text{fraction}\\
t=\text{significand}
\end{lgathered}
$$

---
### floating-point arithmetic
- arithmetic with numerical approximation of real number

---
### floating-point arithmetic formula
$$
\begin{lgathered}
\text{fl}(a\circ b)=(a\circ b)(1+\delta)\\
\circ\in\{+,-,\times,\div\}\\
|\delta|\le\frac{1}{2}\epsilon_{\text{mach}}
\end{lgathered}
$$

---
### normal floating-point number
- binary scientific notation

---
### normal floating-point number formula
$$
\begin{lgathered}
x=(-1)^s(1+\sum_{i=1}^{\#f}f_i2^{-i})2^{P-B}=\pm1.b_1b_2\dots b_n\times2^p\\
s=\text{sign}\\
f=\text{fraction}\\
P=\text{stored exponent}\\
B=\text{bias}\\
b=\text{bit}\\
p=\text{real exponent}
\end{lgathered}
$$

---
### subnormal floating-point number
- nonzero floating-point number whose leading bit not equal 1

---
### subnormal floating-point number formula
$$
\begin{lgathered}
x=(-1)^s(\sum_{i=1}^{\#f}f_i2^{-i})2^{1-B}=\pm0.b_1b_2\dots b_n\times2^p\\
s=\text{sign}\\
f=\text{fraction}\\
B=\text{bias}\\
b=\text{bit}\\
p=\text{real exponent}
\end{lgathered}
$$

---
### special floating-point number
- zero
- minimum positive subnormal
- maximum positive subnormal
- minimum positive normal
- maximum positive finite
- infinity

---
### special floating-point number formula
$$
\begin{lgathered}
\pm0\\
2^{-1074}\approx4.94\times10^{-324}\\
(1-2^{-52})2^{-1022}\approx2.23\times10^{-308}\\
2^{-1022}\approx2.23\times10^{-308}\\
(2-2^{-52})2^{1023}\approx1.80\times10^{308}\\
\pm\infty
\end{lgathered}
$$

---
### rounding
- round down
- round up
- tie

---
### rounding formula
$$
\begin{lgathered}
0.b_{k+1}b_{k+2}\cdots<\frac12\implies(1.b_1b_2\dots b_k)'=1.b_1b_2\dots b_k\\
0.b_{k+1}b_{k+2}\cdots>\frac12\implies(1.b_1b_2\dots b_k)'=1.b_1b_2\dots b_k+\epsilon_{\text{mach}}\\
(0.b_{k+1}b_{k+2}\cdots=\frac12)\land(b_k=0)\implies(1.b_1b_2\dots b_k)'=1.b_1b_2\dots b_k\\
(0.b_{k+1}b_{k+2}\cdots=\frac12)\land(b_k=1)\implies(1.b_1b_2\dots b_k)'=1.b_1b_2\dots b_k+\epsilon_{\text{mach}}\\
\end{lgathered}
$$

---
### absolute error
- absolute distance between real number and approximate number

---
### absolute error formula
$$
\begin{lgathered}
e=|x-\hat x|\\
x=\text{real number}\\
\hat x=\text{approximate number}
\end{lgathered}
$$

---
### relative error
- relative distance between real number and approximate number

---
### relative error formula
$$
\begin{lgathered}
e'=\frac{|x-\hat x|}{|x|}\\
x=\text{real number}\\
\hat x=\text{approximate number}
\end{lgathered}
$$

---
### significant-digit accuracy
- approximation correct to p significant digits after rounding

---
### significant-digit accuracy formula
$$
\begin{lgathered}
e'<5\times10^{-p}\\
e=\text{error}\\
p=\text{real exponent}
\end{lgathered}
$$

---
### machine precision
- distance between 1 and the next largest representable floating-point number

---
### machine precision formula
$$
\begin{lgathered}
\epsilon_{\text{mach}}=2^{1-t}\\
t=\text{significand}
\end{lgathered}
$$

---
### underflow
- nonzero result below the smallest representable normal floating-point number

---
### underflow formula
$$
\begin{lgathered}
0<|x|<2^{-1022}\\
x=\text{real number}
\end{lgathered}
$$

---
### overflow
- result above the largest representable finite normal floating-point number

---
### overflow formula
$$
\begin{lgathered}
|x|>1.80\times10^{308}\\
x=\text{real number}
\end{lgathered}
$$

---
### catastrophic cancellation
- subtraction of two nearly equal floating-point numbers amplify the existing relative error

---
### catastrophic cancellation formula
$$
\begin{lgathered}
x\approx y\implies\frac{|x|+|y|}{|x-y|}\gg1\\
x=\text{real number}
\end{lgathered}
$$

---
