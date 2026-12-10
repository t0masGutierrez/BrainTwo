---


---
### first-order first forward difference
- approximate first derivative with first order of accuracy using function values at and to the right of the target

---
### first-order first forward difference formula
$$
\begin{lgathered}
f'(x)\approx\frac{f(x+h)-f(x)}{h}\\
|e_T|\le\frac{h}{2}\max\limits_{t\in[x,x+h]}|f''(t)|\\
|e_R|\le\frac{2\epsilon_{\text{mach}}}{h}
\end{lgathered}
$$

---
### first-order first backward difference
- approximate first derivative with first order of accuracy using function values at and to the left of the target

---
### first-order first backward difference formula
$$
\begin{lgathered}
f'(x)\approx\frac{f(x)-f(x-h)}{h}\\
|e_T|\le\frac{h}{2}\max\limits_{t\in[x-h,x]}|f''(t)|\\
|e_R|\le\frac{2\epsilon_{\text{mach}}}{h}
\end{lgathered}
$$

---
### second-order first forward difference
- approximate first derivative with second order of accuracy using function values at and to the right of the target

---
### second-order first forward difference formula
$$
\begin{lgathered}
f'(x)\approx\frac{-3f(x)+4f(x+h)-f(x+2h)}{2h}\\
|e_T|\le\frac{h^2}{3}\max\limits_{t\in[x,x+2h]}|f'''(t)|\\
|e_R|\le\frac{4\epsilon_{\text{mach}}}{h}
\end{lgathered}
$$

---
### second-order first backward difference
- approximate first derivative with second order of accuracy using function values at and to the left of the target

---
### second-order first backward difference formula
$$
\begin{lgathered}
f'(x)\approx\frac{3f(x)-4f(x-h)+f(x-2h)}{2h}\\
|e_T|\le\frac{h^2}{3}\max\limits_{t\in[x-2h,x]}|f'''(t)|\\
|e_R|\le\frac{4\epsilon_{\text{mach}}}{h}
\end{lgathered}
$$

---
### second-order first centered difference
- approximate first derivative with second order of accuracy using function values on both sides of the target

---
### second-order first centered difference formula
$$
\begin{lgathered}
f'(x)\approx\frac{f(x+h)-f(x-h)}{2h}\\
|e_T|\le\frac{h^2}{6}\max\limits_{t\in[x-h,x+h]}|f'''(t)|\\
|e_R|\le\frac{\epsilon_{\text{mach}}}{h}
\end{lgathered}
$$

---
### second-order second centered difference
- approximate second derivative with second order of accuracy using function values on both sides of the target

---
### second-order second centered difference
$$
\begin{lgathered}
f''(x)\approx\frac{f(x-h)-2f(x)+f(x+h)}{h^2}\\
|e_T|\le\frac{h^2}{12}\max\limits_{t\in[x-h,x+h]}f^{(4)}(t)\\
|e_R|\le\frac{4\epsilon_{\text{mach}}}{h^2}
\end{lgathered}
$$

---
### fourth-order first centered difference
- approximate first derivative with fourth order of accuracy using function values on both sides of the target

---
### fourth-order first centered difference formula
$$
\begin{lgathered}
f'(x)\approx\frac{f(x-2h)-8f(x-h)+8f(x+h)-f(x+2h)}{12h}\\
|e_T|\le\frac{h^4}{30}\max\limits_{t\in[x-2h,x+2h]}|f^{(5)}(t)|\\
|e_R|\le\frac{3\epsilon_{\text{mach}}}{2h}
\end{lgathered}
$$

---
### fourth-order second centered difference
- approximate second derivative with fourth order of accuracy using function values at and to the left of the target

---
### fourth-order second centered difference
$$
\begin{lgathered}
f''(x)\approx\frac{-f(x-2h)+16f(x-h)-30f(x)+16f(x+h)-f(x+2h)}{12h^2}\\
|e_T|\le\frac{h^4}{90}\max\limits_{t\in[x-2h,x+2h]}|f^{(6)}(t)|\\
|e_R|\le\frac{16\epsilon_{\text{mach}}}{3h^2}
\end{lgathered}
$$

---
### taylor expansion
- approximate function locally using its derivatives

---
### taylor expansion formula
$$
\begin{lgathered}
f(x+h)\approx\sum_{k=0}^{m}\frac{f^{(k)}(x)}{k!}h^k+\frac{f^{(m+1)}(t)}{(m+1)!}h^{m+1}\\
t\in(x,x+h)
\end{lgathered}
$$

---
### general finite difference
- construct finite difference approximation of arbitrary derivative using weighted linear combination of discrete function values

---
### general finite difference formula
$$
\begin{lgathered}
f^{(k)}(x)\approx\frac{1}{h^k}\sum_{i=1}^nw_if(x+a_ih)\\
k=\text{derivative order}\\
n=\text{number of stencil points}\\
w=\text{stencil weight}\\
a=\text{stencil location}\\
h=\text{step size}
\end{lgathered}
$$

---
### truncation error
- error because of approximating the derivative with finite step size

---
### truncation error formula
$$
\begin{lgathered}
e_T(h)=O(h^p)\\
h=\text{step size}
\end{lgathered}
$$

---
### rounding error
- error because of approximating the derivative with finite-precision

---
### rounding error formula
$$
\begin{lgathered}
e_R(h)=O(\frac{\epsilon_{\text{mach}}}{h^k})\\
\epsilon_{\text{mach}}=\text{machine precision}\\
h=\text{step size}\\
k=\text{derivative order}
\end{lgathered}
$$

---
### total error bound
- bound the total error

---
### total error bound formula
$$
\begin{lgathered}
|e|\le|e_T|+|e_R|
\end{lgathered}
$$

---
### first optimal step size
- step size of first derivative with the smallest total error bound
- balance decreasing truncation error with increasing rounding error

---
### first optimal step size formula
$$
\begin{lgathered}
h_*^+=\sqrt{\frac{4\epsilon_{\text{mach}}}{\max\limits_{t\in[x,x+h]}|f''(t)|}}\\[8pt]
h_*^-=\sqrt{\frac{4\epsilon_{\text{mach}}}{\max\limits_{t\in[x-h,x]}|f''(t)|}}\\[8pt]
h_*^0=\sqrt[3]{\frac{3\epsilon_{\text{mach}}}{\max\limits_{t\in[x-h,x+h]}|f^{(3)}(t)|}}
\end{lgathered}
$$

---
### general optimal step size
- step size of general derivative with the smallest total error bound
- balance decreasing truncation error with increasing rounding error

---
### general optimal step size formula
$$
\begin{lgathered}
h_*=(\frac{kR\epsilon_{\text{mach}}}{pT})^{1/(p+k)}\\
k=\text{derivative order}\\
R=\text{rounding error coefficient}\\
\epsilon_{\text{mach}}=\text{machine precision}\\
p=\text{accuracy order}\\
T=\text{truncation error coefficient}
\end{lgathered}
$$

---
### richardson extrapolation
- combining approximations at different step sizes cancel the leading truncation error
- increase the order of accuracy without deriving new finite difference stencil

---
### richardson extrapolation formula
$$
\begin{lgathered}
f^{(k)}(x)=D_h^{(k)}f(x)+Kh^p+O(h^{q})\\
D_{\mathrm{ext}}^{(k)}f(x)=\frac{2^pD_{h/2}^{(k)}f(x)-D_h^{(k)}f(x)}{2^p-1}\\
f^{(k)}(x)=D_{\mathrm{ext}}^{(k)}f(x)+O(h^{q})\\
h=\text{step size}\\
k=\text{derivative order}\\
K=\text{leading coefficient}\\
p,q=\text{accuracy order}\\
\end{lgathered}
$$

---
