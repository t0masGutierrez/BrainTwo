### quadrature
- approximate definite integral using weighted sum of discrete function values

---
### quadrature formula
$$
\begin{lgathered}
I(f)=\int_a^bf(x)dx\\
Q(f)=\sum_{i=0}^nw_if(x_i)\\
f=\text{function}\\
w=\text{weight}
\end{lgathered}
$$

---
### quadrature error
- absolute distance between integral and quadrature

---
### quadrature error formula
$$
\begin{lgathered}
|e(f)|=|I(f)-Q(f)|\\
I=\text{integral}\\
Q=\text{quadrature}
\end{lgathered}
$$

---
### order of accuracy
- how quickly truncation error decreases as step size approaches zero

---
### order of accuracy formula
$$
\begin{lgathered}
|e(f)|=O(h^p)\\
h=\text{step size}\\
p=\text{accuracy order}
\end{lgathered}
$$

---
### experimental order of accuracy
- order of accuracy convergence

---
### experimental order of accuracy formula
$$
\begin{lgathered}
e(h)=Ch^p+o(h^p)\\
\lim_{h\rightarrow0}\frac{e(h)}{e(h/2)}=2^p\\
p\approx\log_2|\frac{e(h)}{e(h/2)}|\approx\log_2|\frac{Q(h)-Q(h/2)}{Q(h/2)-Q(h/4)}|
\end{lgathered}
$$

---
### degree of precision
- highest polynomial degree whose quadrature equal integral

---
### degree of precision formula
$$
\begin{lgathered}
\forall f\in\mathcal P_d:I(f)=Q(f)\\
P=\text{polynomial}\\
d=\text{precision degree}
\end{lgathered}
$$

---
### bias-variance
- relationship between accuracy and precision

---
### bias-variance formula
$$
\begin{lgathered}
d=\begin{cases}
n,&n=2m+1\\
n-1,&n=2m
\end{cases}\\
m\in\mathbb N\\
p=d+1\\
n=\text{number of nodes}
\end{lgathered}
$$

---
### newton-cotes
- construct numerical integration formula using interpolating polynomial

---
### newton-cotes formula
$$
\begin{lgathered}
\int_a^bf(x)dx\approx\sum_{i=0}^nw_iy_i\\
w_i=\int_a^bL_i(x)dx\\
L_i(x)=\prod_{j=0\\j\ne i}^n\frac{x-x_j}{x_i-x_j}\\
x_i=a+ih\\
h=\frac{b-a}{n}\\
f(x_i)=y_i
\end{lgathered}
$$

---
### trapezoid rule
- approximate the integrand using linear interpolation between two nodes
![500](13%20Numerical%20Analysis/Images/trapezoid%20rule.png)

---
### trapezoid rule formula
$$
\begin{lgathered}
\int_{x_0}^{x_1}f(x)dx\approx\frac{h}{2}(y_0+y_1)\\
h=x_1-x_0\\
x_i=x_0+ih\\
f(x_i)=y_i
\end{lgathered}
$$

---
### trapezoid error
- absolute distance between integral and trapezoid quadrature

---
### trapezoid error formula
$$
\begin{lgathered}
|e_1(f)|\le\frac{h^3}{12}\max\limits_{x\in[x_0,x_1]}|f''(x)|\\
n=2\\
d=1\\
p=2
\end{lgathered}
$$

---
### simpsons 1/3 rule
- approximate the integrand using quadratic interpolation between three nodes
![500](13%20Numerical%20Analysis/Images/simpsons%20rule.png)

---
### simpsons 1/3 rule formula
$$
\begin{lgathered}
\int_{x_0}^{x_2}f(x)dx\approx\frac{h}{3}(y_0+4y_1+y_2)\\
h=\frac{x_2-x_0}{2}\\
f(x_i)=y_i
\end{lgathered}
$$

---
### simpsons 1/3 error
- absolute distance between integral and simpsons 1/3 quadrature

---
### simpsons error formula
$$
\begin{lgathered}
|e_1(f)|\le\frac{h^5}{90}\max\limits_{x\in[x_0,x_2]}|f^{(4)}(x)|\\
n=3\\
d=3\\
p=4
\end{lgathered}
$$

---
### simpsons 3/8 rule
- approximate the integrand using cubic interpolation between four nodes

---
### simpsons 3/8 rule formula
$$
\begin{lgathered}
\int_{x_0}^{x_3}f(x)dx\approx\frac{3h}{8}(y_0+3y_1+3y_2+y_3)\\
h=\frac{x_3-x_0}{3}\\
f(x_i)=y_i
\end{lgathered}
$$

---
### simpsons 3/8 error
- absolute distance between integral and simpsons 3/8 quadrature

---
### simpsons 3/8 error formula
$$
\begin{lgathered}
|e_1(f)|\le\frac{3h^5}{80}\max\limits_{x\in[x_0,x_3]}|f^{(4)}(x)|\\
n=4\\
d=3\\
p=4
\end{lgathered}
$$

---
### midpoint rule
- approximate the integrand using constant at node
![500](13%20Numerical%20Analysis/Images/midpoint%20rule.png)

---
### midpoint rule formula
$$
\begin{lgathered}
\int_{x_0}^{x_1}f(x)dx\approx hy_1\\
h=x_1-x_0\\
f(x_0+\frac{h}{2})=y_1
\end{lgathered}
$$

---
### midpoint error
- absolute distance between integral and midpoint quadrature

---
### midpoint error formula
$$
\begin{lgathered}
|e_1(f)|\le\frac{h^3}{24}\max\limits_{x\in[x_0,x_1]}|f''(x)|\\
n=1\\
d=1\\
p=2
\end{lgathered}
$$

---
### composite quadrature
- approximate definite integral by partitioning the integration interval into multiple subintervals and summing the quadrature approximations over each subinterval
![500](13%20Numerical%20Analysis/Images/composite%20quadrature.png)

---
### composite quadrature formula
$$
\begin{lgathered}
\int_a^bf(x)dx=\sum_{j=1}^m\int_{z_{j-1}}^{z_j}f(x)dx\\
Q_n(f)=\sum_{j=1}^mQ_j(f)\\
|e_n(f)|\le\sum_{j=1}^m|e_j(f)|\\
m=\text{number of subintervals}
\end{lgathered}
$$

---
### composite trapezoid rule
- approximate the integrand using piecewise linear interpolation between two nodes
![500](13%20Numerical%20Analysis/Images/composite%20trapezoid%20rule.png)

---
### composite trapezoid rule formula
$$
\begin{lgathered}
\int_{x_0}^{x_n}f(x)dx\approx\frac{h}{2}(y_0+2\sum_{i=1}^{n-1}y_i+y_n)\\
h=\frac{x_n-x_0}{n}\\
f(x_i)=y_i
\end{lgathered}
$$

---
### composite trapezoid error
- absolute distance between integral and piecewise trapezoid quadrature

---
### composite trapezoid error formula
$$
\begin{lgathered}
|e_n(f)|\le\frac{(x_n-x_0)^3}{12n^2}\max\limits_{x\in[x_0,x_n]}|f''(x)|\\
n=2\\
d=1\\
p=2
\end{lgathered}
$$

---
### composite simpsons 1/3 rule
- approximate the integrand using piecewise quadratic interpolation between three nodes
![500](13%20Numerical%20Analysis/Images/composite%20simpsons%20rule.png)

---
### composite simpsons 1/3 rule formula
$$
\begin{lgathered}
\int_{x_0}^{x_n}f(x)dx\approx\frac{h}{3}(y_0+4\sum_{i=1}^{n/2}y_{2i-1}+2\sum_{i=1}^{n/2-1}y_{2i}+y_n)\\
n=2m\\
h=\frac{x_n-x_0}{n}\\
f(x_i)=y_i
\end{lgathered}
$$

---
### composite simpsons 1/3 error
- absolute distance between integral and piecewise simpsons 1/3 quadrature

---
### composite simpsons 1/3 error formula
$$
\begin{lgathered}
|e_n(f)|\le\frac{(x_n-x_0)^5}{180n^4}\max\limits_{x\in[x_0,x_n]}|f^{(4)}(x)|\\
n=3\\
d=3\\
p=4
\end{lgathered}
$$

---
### composite simpsons 3/8 rule
- approximate the integrand using piecewise cubic interpolation between four nodes

---
### composite simpsons 3/8 rule formula
$$
\begin{lgathered}
\int_{x_0}^{x_n}f(x)dx\approx\frac{3h}{8}(y_0+3\sum_{i=1}^{n/3}(y_{3i-2}+y_{3i-1})+2\sum_{i=1}^{n/3-1}y_{3i}+y_n)\\
n=3m\\
h=\frac{x_n-x_0}{n}\\
f(x_i)=y_i
\end{lgathered}
$$

---
### composite simpsons 3/8 error
- absolute distance between integral and piecewise simpsons 3/8 quadrature

---
### composite simpsons 3/8 error formula
$$
\begin{lgathered}
|e_n(f)|\le\frac{(x_n-x_0)^5}{80n^4}\max\limits_{x\in[x_0,x_n]}|f^{(4)}(x)|\\
n=4\\
d=3\\
p=4
\end{lgathered}
$$

---
### composite midpoint rule
- approximate the integrand using piecewise midpoint interpolation
![500](13%20Numerical%20Analysis/Images/composite%20midpoint%20rule.png)

---
### composite midpoint rule formula
$$
\begin{lgathered}
\int_{x_0}^{x_n}f(x)dx\approx h\sum_{i=0}^{n-1}y_i\\
h=\frac{x_n-x_0}{n}\\
f(x_i+\frac{h}{2})=y_i
\end{lgathered}
$$

---
### composite midpoint error
- absolute distance between integral and piecewise midpoint quadrature

---
### composite midpoint error formula
$$
\begin{lgathered}
|e_n(f)|\le\frac{(x_n-x_0)^3}{24n^2}\max\limits_{x\in[x_0,x_n]}|f''(x)|\\
n=n\\
d=1\\
p=2
\end{lgathered}
$$

---
### three point open rule
- approximate the integrand using quadratic interpolation between three nodes excluding endpoints

---
### three point open rule formula
$$
\begin{lgathered}
\int_{x_0}^{x_4}f(x)dx\approx\frac{4h}{3}(2y_1-y_2+2y_3)\\
h=\frac{x_4-x_0}{4}\\
f(x_i)=y_i\\
\end{lgathered}
$$

---
### three point open error
- absolute distance between integral and three point open quadrature

---
### three point open error formula
$$
\begin{lgathered}
|e_3(f)|\le\frac{14h^5}{45}\max\limits_{x\in[x_0,x_n]}|f^{(4)}(x)|\\
n=3\\
d=3\\
p=4
\end{lgathered}
$$

---
### gaussian quadrature rule
- approximate the integrand using legendre interpolation with optimal degree of precision

---
### gaussian quadrature rule formula
$$
\begin{lgathered}
\int_a^bf(x)dx\approx\frac{b-a}{2}\sum_{i=1}^nw_if(\frac{b-a}{2}x_i+\frac{a+b}{2})\\
w_i=\frac{2}{(1-x_i^2)P_n'(x_i)^2}\\
P_0(x)=1\\
P_1(x)=x\\
P_{i+1}(x)=\frac{x(2i+1)P_i(x)-iP_{i-1}(x)}{i+1}
\end{lgathered}
$$

---
### gaussian quadrature error
- absolute distance between integral and gaussian quadrature

---
### gaussian quadrature error formula
$$
\begin{lgathered}
|e_n(f)|\le\frac{(b-a)^{2n+1}(n!)^4}{(2n+1)(2n)!^3}\max\limits_{x\in[a,b]}|f^{(2n)}(x)|\\
d=2n-1\\
p=2n
\end{lgathered}
$$

---
