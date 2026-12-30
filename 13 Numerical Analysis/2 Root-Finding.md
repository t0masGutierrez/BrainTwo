---


---
### bisection method
- repeatedly halve bracketing interval and retain subinterval with opposite endpoint signs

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
\frac{b_n-a_n}{2}<\epsilon\implies\hat r=c_n\\
f(\hat r)\approx0
\end{lgathered}
$$

---
### bisection convergence
- error bound halves every iteration

---
### bisection convergence formula
$$
\begin{lgathered}
|r-\hat r|\le\frac{b_0-a_0}{2^{n+1}}=\frac{b_n-a_n}{2}\\
\frac{b_{n+1}-a_{n+1}}{b_n-a_n}=\frac{1}{2}\\
\lim_{n\rightarrow\infty}(b_n-a_n)=0
\end{lgathered}
$$

---
### false position method
- repeatedly intersect secant line through bracketing interval with x-axis and retain subinterval with opposite endpoint signs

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
- error decreases asymptotically by constant factor

---
### false position convergence formula
$$
\begin{lgathered}
\lim_{n\rightarrow\infty}\frac{e_{n+1}}{e_n}=C\\
\end{lgathered}
$$

---
### fixed point method
- repeatedly evaluate function at previous output to approximate fixed point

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
- error decreases asymptotically by first derivative at fixed point
- order of convergence equal order of first nonzero derivative at fixed point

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
f(r)=0\ne f'(r)
\end{lgathered}
$$

---
### multiple root
- multiplicity of root equal order of first nonzero derivative at root

---
### multiple root formula
$$
\begin{lgathered}
f(r)=f'(r)=f''(r)=\dots=f^{(m-1)}(r)=0\ne f^{(m)}(r)
\end{lgathered}
$$

---
### perturbed equation
- equation containing small parameter

---
### perturbed equation formula
$$
\begin{lgathered}
f(x)+\epsilon h(x)=0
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
|r-\hat r|\approx\frac{|h(r)|}{|f'(r)|}|\epsilon|\\
m>1\implies|r-\hat r|\approx(\frac{|h(r)|m!}{|f^{(m)}(r)|}|\epsilon|)^{1/m}
\end{lgathered}
$$

---
### newton method
- repeatedly approximate root by x-intercept of tangent line at current approximation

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
- quadratic convergence for simple root
- linear convergence for multiple root

---
### newton convergence formula
$$
\begin{lgathered}
\lim_{n\rightarrow\infty}\frac{e_{n+1}}{e_n^2}=|\frac{f''(r)}{2f'(r)}|\\
m>1\implies\lim_{n\rightarrow\infty}\frac{e_{n+1}}{e_n}=|\frac{m-1}{m}|
\end{lgathered}
$$

---
### modified newton method
- modify newton method to account for root multiplicity

---
### modified newton method formula
$$
\begin{lgathered}
x_0\\
x_{n+1}=x_n-m\frac{f(x_n)}{f'(x_n)}\\
x_{n+1}=x_n-\frac{f(x_n)f'(x_n)}{f'(x_n)^2-f(x_n)f''(x_n)}\\
|x_{n+1}-x_n|<\epsilon\implies\hat r=x_{n+1}\\
f(\hat r)\approx0
\end{lgathered}
$$

---
### modified newton convergence
- restore quadratic convergence for multiple root

---
### modified newton convergence formula
$$
\begin{lgathered}
f(x)=(x-r)^mh(x)\implies\lim_{n\rightarrow\infty}\frac{e_{n+1}}{e_n^2}=|\frac{h'(r)}{mh(r)}|
\end{lgathered}
$$

---
### secant method
- repeatedly approximate root by x-intercept of secant line through two most recent approximations

---
### secant method formula
$$
\begin{lgathered}
x_0,x_1\\
x_{n+1}=x_n-f(x_n)\frac{x_n-x_{n-1}}{f(x_n)-f(x_{n-1})}\\
|x_{n+1}-x_n|<\epsilon\implies\hat r=x_{n+1}\\
f(\hat r)\approx0
\end{lgathered}
$$

---
### secant convergence
- superlinear convergence with order approximately 1.618

---
### secant convergence formula
$$
\begin{lgathered}
\lim_{n\rightarrow\infty}\frac{e_{n+1}}{e_n^{\varphi}}=|\frac{f''(r)}{2f'(r)}|^{1/\varphi}\\
\varphi=\frac{1+\sqrt5}{2}\approx1.618
\end{lgathered}
$$

---
### inverse quadratic interpolation method
- repeatedly interpolate inverse function through three most recent approximations and evaluate interpolant at zero

---
### inverse quadratic interpolation method formula
$$
\begin{lgathered}
x_0,x_1,x_2\\
A=f(x_n)\\
B=f(x_{n+1})\\
C=f(x_{n+2})\\
p(y)=x_n\frac{(y-B)(y-C)}{(A-B)(A-C)}+x_{n+1}\frac{(y-A)(y-C)}{(B-A)(B-C)}+x_{n+2}\frac{(y-A)(y-B)}{(C-A)(C-B)}\\
x_{n+3}=x_n\frac{BC}{(A-B)(A-C)}+x_{n+1}\frac{AC}{(B-A)(B-C)}+x_{n+2}\frac{AB}{(C-A)(C-B)}\\
|x_{n+3}-x_{n+2}|<\epsilon\implies\hat r=x_{n+3}\\
f(\hat r)\approx0
\end{lgathered}
$$

---
### inverse quadratic interpolation convergence
- superlinear convergence of order approximately 1.839

---
### inverse quadratic interpolation convergence formula
$$
\begin{lgathered}
\lim_{n\rightarrow\infty}\frac{e_{n+1}}{e_n^{1.839287}}=|\frac{3f''(r)^2-f'(r)f'''(r)}{6f'(r)^2}|^{0.4196}\\
(1.839287)^3-(1.839287)^2-1.839287-1=0\\
e=\text{absolute error}\\
C=\text{constant}
\end{lgathered}
$$

---
### newton-bisection method
- combine newton method with bisection method to accelerate convergence while maintaining safety

---
### newton-bisection method formula
$$
\begin{lgathered}
x_{n+1}=
\begin{cases}
\displaystyle x_n-\frac{f(x_n)}{f'(x_n)}\\[12pt]
\displaystyle\frac{a_n+b_n}{2}
\end{cases}
\end{lgathered}
$$

---
### newton-bisection convergence
- guaranteed convergence through bisection method
- quadratic convergence for simple root through newton method

---
### newton-bisection convergence formula
$$
\begin{lgathered}
\lim_{n\rightarrow\infty}\frac{e_{n+1}}{e_n^2}=|\frac{f''(r)}{2f'(r)}|\\
m>1\implies\lim_{n\rightarrow\infty}\frac{e_{n+1}}{e_n}=|\frac{m-1}{m}|\\
\frac{b_{n+1}-a_{n+1}}{b_n-a_n}=\frac{1}{2}
\end{lgathered}
$$

---
### brent method
- combine inverse quadratic interpolation, secant, and bisection to accelerate convergence while maintaining safety
- tradeoff between fast whenever possible and safe whenever necessary
- fast because smarter guess and safe because guaranteed root

---
### brent method formula
$$
\begin{lgathered}
A=f(a_n)\\
B=f(b_n)\\
C=f(c_n)\\
x_n=
\begin{cases}
\displaystyle
a_n\frac{BC}{(A-B)(A-C)}
+b_n\frac{AC}{(B-A)(B-C)}
+c_n\frac{AB}{(C-A)(C-B)}\\[12pt]
\displaystyle
b_n-B\frac{b_n-a_n}{B-A}\\[12pt]
\displaystyle
\frac{a_n+b_n}{2}
\end{cases}
\end{lgathered}
$$

---
### brent convergence
- guaranteed convergence through bisection method
- superlinear convergence through inverse quadratic interpolation method

---
### brent convergence formula
$$
\begin{lgathered}
\lim_{n\rightarrow\infty}\frac{e_{n+1}}{e_n^{1.8393}}=|\frac{3f''(r)^2-f'(r)f'''(r)}{6f'(r)^2}|^{0.4196}\\
\lim_{n\rightarrow\infty}\frac{e_{n+1}}{e_n^{\varphi}}=|\frac{f''(r)}{2f'(r)}|^{1/\varphi}\\
\frac{b_{n+1}-a_{n+1}}{b_n-a_n}=\frac{1}{2}\\
\end{lgathered}
$$

---
