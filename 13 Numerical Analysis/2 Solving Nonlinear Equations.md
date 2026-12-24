---


---
### bisection method
- repeatedly halve bracketing interval and choose endpoint with opposite sign

---
### bisection method formula
$$
\begin{lgathered}
f\in C\left[a_0,b_0\right]\\
f(a_0)f(b_0)<0\\
c_n=\frac{a_n+b_n}{2}\\
[a_{n+1},b_{n+1}]=\begin{cases}
[a_n,c_n],\quad f(a_n)f(c_n)<0\\
[c_n,b_n],\quad f(c_n)f(b_n)<0
\end{cases}\\
\frac{b_n-a_n}{2}<\epsilon\implies\hat r=c_{n+1}\\
f(\hat r)\approx0
\end{lgathered}
$$

---
### bisection convergence
- upper bound on error decrease by half every iteration

---
### bisection convergence formula
$$
\begin{lgathered}
|r-\hat r|\le\frac{b_0-a_0}{2^{n+1}}=\frac{b_n-a_n}{2^{n}}\\
\frac{b_{n+1}-a_{n+1}}{b_n-a_n}=\frac{1}{2}\\
\lim_{n\rightarrow\infty}(b_n-a_n)=0
\end{lgathered}
$$

---
### false position method
- repeatedly halve bracketing interval where secant line intersect x-axis and choose endpoint with opposite sign

---
### false position method formula
$$
\begin{lgathered}
f\in C\left[a_0,b_0\right]\\
f(a_0)f(b_0)<0\\
c_n=\frac{a_nf(b_n)-b_nf(a_n)}{f(b_n)-f(a_n)}\\
[a_{n+1},b_{n+1}]=\begin{cases}
[a_n,c_n],\quad f(a_n)f(c_n)<0\\
[c_n,b_n],\quad f(c_n)f(b_n)<0
\end{cases}\\
|c_{n+1}-c_n|<\epsilon\implies\hat r=c_{n+1}\\
f(\hat r)\approx0
\end{lgathered}
$$

---
### false position convergence
- error decrease by linear factor every iteration

---
### false position convergence formula
$$
\begin{lgathered}
\lim_{n\rightarrow\infty}\frac{e_{n+1}}{e_n}=C\\
\end{lgathered}
$$

---
### fixed point method
- repeatedly evaluate function at previous output until input equal output

---
### fixed point method formula
$$
\begin{lgathered}
x_0\\
g(x)=x\\
x_{n+1}=g(x_n)\\
|x_{n+1}-x_n|<\epsilon\implies\hat r=x_{n+1}\\
g(\hat r)\approx\hat r
\end{lgathered}
$$

---
### fixed point convergence
- error decrease by linear factor every iteration

---
### fixed point convergence formula
$$
\begin{lgathered}
\lim_{n\rightarrow\infty}\frac{e_{n+1}}{e_n}=|g'(r)|\\
g'(r)=g''(r)=\dots=g^{(p-1)}(r)=0\ne g^{(p)}(r)\implies\lim_{n\rightarrow\infty}\frac{e_{n+1}}{e_n^p}=\frac{|g^{(p)}(r)|}{p!}
\end{lgathered}
$$

---
### forward error
- absolute distance between real root and computed root

---
### forward error formula
$$
\begin{lgathered}
e_f=|r-\hat r|\\
r=\text{real root}\\
\hat r=\text{computed root}
\end{lgathered}
$$

---
### backward error
- absolute distance between zero and computed root

---
### backward error formula
$$
\begin{lgathered}
e_b=|f(\hat r)|\\
\hat r=\text{computed root}
\end{lgathered}
$$

---
### simple root
- multiplicity of root equal 1

---
### simple root formula
$$
\begin{lgathered}
f(r)=0\ne f'(r)\\
f=\text{function}\\
r=\text{real root}
\end{lgathered}
$$

---
### multiple root
- first nonzero derivative at root equal multiplicity of root

---
### multiple root formula
$$
\begin{lgathered}
f(r)=f'(r)=f''(r)=\dots=f^{(m-1)}(r)=0\ne f^{(m)}(r)\\
f=\text{function}\\
r=\text{real root}\\
m=\text{multiplicity}
\end{lgathered}
$$

---
### perturbed equation
- equation containing small parameter

---
### perturbed equation formula
$$
\begin{lgathered}
f(x)+\epsilon g(x)=0\\
f,g=\text{function}\\
\epsilon=\text{parameter}
\end{lgathered}
$$

---
### root sensitivity
- if small change of function equal small change of solution then well-conditioned
- if small change of function equal large change of solution then ill-conditioned

---
### root sensitivity formula
$$
\begin{lgathered}
|r-\hat r|\approx\frac{|g(r)|}{|f'(r)|}|\epsilon|\\
m>1\implies|r-\hat r|\approx(\frac{|g(r)|m!}{|f^{(m)}(r)|}|\epsilon|)^{1/m}
\end{lgathered}
$$

---
### newton method
- repeatedly evaluate function where tangent line intersect x-axis

---
### newton method formula
$$
\begin{lgathered}
x_0\\
x_{n+1}=x_n-\frac{f(x_n)}{f'(x_n)}\\
|x_{n+1}-x_n|<\epsilon\implies\hat r=x_{n+1}\\
f(\hat r)=0
\end{lgathered}
$$

---
### newton convergence
- error decrease by quadratic factor every iteration

---
### newton convergence formula
$$
\begin{lgathered}
\lim_{n\rightarrow\infty}\frac{e_{n+1}}{e_n^2}=|\frac{f''(r)}{2f'(r)}|\\
m>1\implies\lim_{n\rightarrow\infty}\frac{e_{n+1}}{e_n}=|\frac{m-1}{m}|\\
e=\text{absolute error}\\
f,g=\text{function}\\
r=\text{real root}\\
m=\text{multiplicity}
\end{lgathered}
$$

---
### modified newton method
- repeatedly evaluate multiple function where tangent line intersect x-axis

---
### modified newton method formula
$$
\begin{lgathered}
x_0\\
x_{n+1}=x_n-m\frac{f(x_n)}{f'(x_n)}\\
|x_{n+1}-x_n|<\epsilon\implies\hat r=x_{n+1}\\
f(\hat r)=0
\end{lgathered}
$$

---
### modified newton convergence
- multiple error decrease by quadratic factor every iteration

---
### modified newton convergence formula
$$
\begin{lgathered}
f(x)=(x-r)^mg(x)\implies\lim_{n\rightarrow\infty}\frac{e_{n+1}}{e_n^2}=|\frac{g'(r)}{mg(r)}|
\end{lgathered}
$$

---
### secant method
- repeatedly evaluate function where secant line intersect x-axis

---
### secant method formula
$$
\begin{lgathered}
x_0,x_1\\
x_{n+1}=x_n-f(x_n)\frac{x_n-x_{n-1}}{f(x_n)-f(x_{n-1})}\\
|x_{n+1}-x_n|<\epsilon\implies\hat r=x_{n+1}\\
f(\hat r)=0
\end{lgathered}
$$

---
### secant convergence
- error decrease by superlinear factor every iteration

---
### secant convergence formula
$$
\begin{lgathered}
\lim_{n\rightarrow\infty}\frac{e_{n+1}}{e_n^{\varphi}}=|\frac{f''(r)}{2f'(r)}|^{\varphi-1}\\
\varphi=\frac{1+\sqrt5}{2}\approx1.618\\
e=\text{absolute error}\\
f=\text{function}\\
r=\text{real root}
\end{lgathered}
$$

---
### muller method
- repeatedly evaluate function where fitted quadratic intersect x-axis

---
### muller method formula
$$
\begin{lgathered}
x_0,x_1,x_2\\
h_1=x_{n-1}-x_{n-2}\\
h_2=x_n-x_{n-1}\\
\delta_1=\frac{f(x_{n-1})-f(x_{n-2})}{h_1}\\
\delta_2=\frac{f(x_{n})-f(x_{n-1})}{h_2}\\
\Delta=\frac{\delta_2-\delta_1}{h_2-h_1}\\
b=\delta_2+\Delta h_2\\
D=\sqrt{b^2-4\Delta f(x_n)}\\
M=\begin{cases}
b+D,\quad|b+D|>|b-D|\\
b-D,\quad\text{otherwise}
\end{cases}\\
x_{n+1}=x_n-f(x_n)\frac{2}{M}\\
|x_{n+1}-x_n|<\epsilon\implies\hat r=x_{n+1}\\
f(\hat r)=0
\end{lgathered}
$$

---
### muller convergence
- error decrease by superlinear factor every iteration

---
### muller convergence formula
$$
\begin{lgathered}
\lim_{n\rightarrow\infty}\frac{e_{n+1}}{e_n^{1.8393}}=C\\
(1.8392)^3-(1.8392)^2-1.8392-1=0\\
e=\text{absolute error}\\
C=\text{constant}
\end{lgathered}
$$

---
### inverse quadratic interpolation method
- repeatedly evaluate function where fitted inverse quadratic intersect x-axis

---
### inverse quadratic interpolation method formula
$$
\begin{lgathered}
x_0,x_1,x_2\\
A=f(x_n)\\
B=f(x_{n+1})\\
C=f(x_{n+2})\\
P(y)=x_n\frac{(y-B)(y-C)}{(A-B)(A-C)}+x_{n+1}\frac{(y-A)(y-C)}{(B-A)(B-C)}+x_{n+2}\frac{(y-A)(y-B)}{(C-A)(C-B)}\\
q_0=\frac{f(x_n)}{f(x_{n+1})}\\
q_1=\frac{f(x_{n+2})}{f(x_{n+1})}\\
q_2=\frac{f(x_{n+2})}{f(x_n)}\\
x_{n+3}=x_{n+2}-\frac{q_1(q_1-q_0)(x_{n+2}-x_{n+1})+q_2(1-q_1)(x_{n+2}-x_n)}{(q_0-1)(q_1-1)(q_2-1)}\\
|x_{n+3}-x_{n+2}|<\epsilon\implies\hat r=x_{n+3}\\
f(\hat r)=0
\end{lgathered}
$$

---
### inverse quadratic interpolation convergence
- error decrease by superlinear factor every iteration

---
### inverse quadratic interpolation convergence formula
$$
\begin{lgathered}
\lim_{n\rightarrow\infty}\frac{e_{n+1}}{e_n^{1.8393}}=C\\
(1.8392)^3-(1.8392)^2-1.8392-1=0\\
e=\text{absolute error}\\
C=\text{constant}
\end{lgathered}
$$

---
### brent method
- try IQI method, try secant method, fallback bisection method
- tradeoff between fast whenever possible and safe whenever necessary
- fast because smarter guess and safe because guaranteed progress

---
### brent method formula
$$
\begin{lgathered}
x_0,x_1,x_2\\
x_{n+3}=x_{n+2}-\frac{q_1(q_1-q_0)(x_{n+2}-x_{n+1})+q_2(1-q_1)(x_{n+2}-x_n)}{(q_0-1)(q_1-1)(q_2-1)}\\
x_0,x_1\\
x_{n+1}=x_n-f(x_n)\frac{x_n-x_{n-1}}{f(x_n)-f(x_{n-1})}\\
f\in C\left[a_0,b_0\right]\\
f(a_0)f(b_0)<0\\

[a_{n+1},b_{n+1}]=\begin{cases}
[a_n,c_n],\quad f(a_n)f(c_n)<0\\
[c_n,b_n],\quad f(c_n)f(b_n)<0
\end{cases}\\
\end{lgathered}
$$

---
### brent convergence
- error decrease by superlinear factor every iteration
- error decrease by golden factor every iteration
- error decrease by half every iteration

---
### brent convergence formula
$$
\begin{lgathered}
\lim_{n\rightarrow\infty}\frac{e_{n+1}}{e_n^{1.8393}}=C\\
\lim_{n\rightarrow\infty}\frac{e_{n+1}}{e_n^{\varphi}}=|\frac{f''(r)}{2f'(r)}|^{\varphi-1}\\
\lim_{n\rightarrow\infty}\frac{e_{n+1}}{e_n}=\frac{1}{2}\\
\end{lgathered}
$$

---
