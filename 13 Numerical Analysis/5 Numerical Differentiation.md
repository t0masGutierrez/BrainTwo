---


---
### symbolic differentiation
- compute the exact derivative of function using calculus

---
### symbolic differentiation formula
$$
\begin{lgathered}
f'(x)=\frac{d}{dx}f(x)
\end{lgathered}
$$

---
### finite difference
- approximate derivative using function values at finitely separated points

---
### finite difference formula
$$
\begin{lgathered}
D_h(x)=\frac{f(x+h)-f(x)}{h}\\
f'(x)=\lim_{h\rightarrow0}D_hf(x)\\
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
e_T(h)=D_h^{(k)}f(x)-f^{(k)}(x)\\
h=\text{step size}\\
k=\text{derivative order}
\end{lgathered}
$$

---
### order of accuracy
- how quickly truncation error decrease as the step size approach zero

---
### order of accuracy formula
$$
\begin{lgathered}
e_T(h)=O(h^p)\iff\exists C,h_0>0,\forall h\in(0,h_0):|e_T(h)|\le Ch^p\\
h=\text{step size}\\
p=\text{accuracy order}\\
C=\text{constant}
\end{lgathered}
$$

---
### first-order first forward difference
- approximate first derivative with first order of accuracy using function values at and to the right of the target

---
### first-order first forward difference formula
$$
\begin{lgathered}
D_h^+f(x)=\frac{f(x+h)-f(x)}{h}\\
e_T^+(h)=\frac{h}{2}f''(c)\\
c\in(x,x+h)\\
h=\text{step size}
\end{lgathered}
$$

---
### first-order first backward difference
- approximate first derivative with first order of accuracy using function values at and to the left of the target

---
### first-order first backward difference formula
$$
\begin{lgathered}
D_h^-f(x)=\frac{f(x)-f(x-h)}{h}\\
e_T^-(h)=\frac{-h}{2}f''(c)\\
c\in(x-h,x)\\
h=\text{step size}
\end{lgathered}
$$

---
### second-order first forward difference
- approximate first derivative with second order of accuracy using function values at and to the right of the target

---
### second-order first forward difference formula
$$
\begin{lgathered}
D_h^+f(x)=\frac{-3f(x)+4f(x+h)-f(x+2h)}{2h}\\
e_T^0(h)=\frac{-h^2}{3}f'''(c)\\
c\in(x,x+2h)\\
h=\text{step size}
\end{lgathered}
$$

---
### second-order first backward difference
- approximate first derivative with second order of accuracy using function values at and to the left of the target

---
### second-order first backward difference formula
$$
\begin{lgathered}
D_h^-f(x)=\frac{3f(x)-4f(x-h)+f(x-2h)}{2h}\\
e_T^-(h)=\frac{-h^2}{3}f'''(c)\\
c\in(x-2h,x)\\
h=\text{step size}
\end{lgathered}
$$

---
### second-order first centered difference
- approximate first derivative with second order of accuracy using function values on both sides of the target

---
### second-order first centered difference formula
$$
\begin{lgathered}
D_h^0f(x)=\frac{f(x+h)-f(x-h)}{2h}\\
e_T^0(h)=\frac{h^2}{6}f'''(c)\\
c\in(x-h,x+h)\\
h=\text{step size}
\end{lgathered}
$$

---
### second-order second centered difference
- approximate second derivative with second order of accuracy using function values on both sides of the target

---
### second-order second centered difference
$$
\begin{lgathered}
D_h^{(2)0}f(x)=\frac{f(x-h)-2f(x)+f(x+h)}{h^2}\\
e_T^{(2)0}(h)=\frac{h^2}{12}f^{(4)}(c)\\
c\in(x-h,x+h)\\
h=\text{step size}
\end{lgathered}
$$

---
### fourth-order first centered difference
- approximate first derivative with fourth order of accuracy using function values at and to the left of the target

---
### fourth-order first centered difference formula
$$
\begin{lgathered}
D_h^0f(x)=
\frac{f(x-2h)-8f(x-h)+8f(x+h)-f(x+2h)}{12h}\\
e_T^{0}(h)=\frac{-h^4}{30}f^{(5)}(c)\\
c\in(x-2h,x+2h)\\
h=\text{step size}
\end{lgathered}
$$

---
### fourth-order second centered difference
- approximate second derivative with fourth order of accuracy using function values at and to the left of the target

---
### fourth-order second centered difference
$$
\begin{lgathered}
D_h^{(2)0}f(x)=\frac{-f(x-2h)+16f(x-h)-30f(x)+16f(x+h)-f(x+2h)}{12h^2}\\
e_T^{(2)0}(h)=\frac{-h^4}{90}f^{(6)}(c)\\
c\in(x-2h,x+2h)\\
h=\text{step size}
\end{lgathered}
$$

---
### taylor expansion
- approximate function locally using its derivatives

---
### taylor expansion formula
$$
\begin{lgathered}
f(x+h)=\sum_{k=0}^{m}\frac{f^{(k)}(x)}{k!}h^k+R_m\\
R_m=\frac{f^{(m+1)}(c)}{(m+1)!}h^{m+1}\\
c\in(x,x+h)\\
h=\text{step size}\\
R=\text{remainder}
\end{lgathered}
$$

---
### general finite difference
- construct finite difference approximation of arbitrary derivative order and accuracy using weighted function values

---
### general finite difference formula
$$
\begin{lgathered}
D_h^{(k)}f(x)=\frac{1}{h^k}\sum_{i=1}^nw_if(x+a_ih)\\
k=\text{derivative order}\\
n=\text{number of stencil points}\\
w=\text{stencil weight}\\
a=\text{stencil location}\\
h=\text{step size}
\end{lgathered}
$$

---
### rounding error
- error because of finite-precision numerical calculations

---
### rounding error formula
$$
\begin{lgathered}
e_R(h)=O(\frac{\epsilon_{\text{mach}}}{h^k})\\
\epsilon_{\text{mach}}=\text{machine precision}\\
h=\text{step size}
\end{lgathered}
$$

---
### total error bound
- bound the total error

---
### total error bound formula
$$
\begin{lgathered}
|e(h)|\le|e_T(h)|+|e_R(h)|\\
|e^+(h)|\le\frac{h}{2}\max_{t\in[x,x+h]}|f''(t)|+\frac{2\epsilon_{\text{mach}}}{h}\\[6pt]
|e^-(h)|\le\frac{h}{2}\max_{t\in[x-h,x]}|f''(t)|+\frac{2\epsilon_{\text{mach}}}{h}\\[6pt]
|e^0(h)|\le\frac{h^2}{6}\max_{t\in[x-h,x+h]}|f^{(3)}(t)|+\frac{\epsilon_{\text{mach}}}{h}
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
h_*=(\frac{kR\epsilon_{\text{mach}}}{pT})^{p+k}\\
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
### interpolatory differentiation
- approximate function using polynomial interpolation and differentiate the interpolating polynomial

---
### interpolatory differentiation formula
$$
\begin{lgathered}
L_i(x)=\prod_{j=0\\j\ne i}\frac{x-x_j}{x_i-x_j}\\
P_n(x)=\sum_{i=0}^nf(x_i)L_i(x)\\
f^{(k)}(x)\approx P_n^{(k)}(x)\\
P_n^{(k)}(x)=\sum_{i=0}^nf(x_i)L_i^{(k)}(x)\\
P=\text{interpolating polynomial}\\
L=\text{lagrange polynomial}\\
k=\text{derivative order}
\end{lgathered}
$$

---
