### fourier transform
- integral transform decompose function into continuous spectrum of sinusoidal waves
- convert from spatiotemporal domain to frequency domain

---
### fourier transform formula
$$
\begin{lgathered}
f(x)=\int_{-\infty}^\infty[C(k)\cos(kx)+S(k)\sin(kx)]dk\\
C(k)=\frac{1}{2\pi}\int_{-\infty}^\infty f(x)\cos(kx)dx\\
S(k)=\frac{1}{2\pi}\int_{-\infty}^\infty f(x)\sin(kx)dx
\end{lgathered}
$$

---
### traveling fourier transform
- integral transform decompose spatiotemporal function into continuous spectrum of traveling sinusoidal waves
- convert from spatiotemporal domain to frequency domain

---
### traveling fourier transform formula
$$
\begin{lgathered}
f(x,t)=\int_{-\infty}^\infty[C(k)\cos(kx-\omega t)+S(k)\sin(kx-\omega t)]dk\\
C(k)=\frac{1}{2\pi}\int_{-\infty}^\infty[f(x,0)\cos(kx)+\omega^{-1}\frac{\partial f}{\partial t}(x,0)\sin(kx)]dx\\
S(k)=\frac{1}{2\pi}\int_{-\infty}^\infty[f(x,0)\sin(kx)-\omega^{-1}\frac{\partial f}{\partial t}(x,0)\cos(kx)]dx
\end{lgathered}
$$

---
### symmetry
- property describing the parity of function under reflection of its argument

---
### symmetry formula
$$
\begin{lgathered}
f(-x)=f(x)\implies\int_{-\infty}^\infty f(x)dx=2\int_{0}^\infty f(x)dx\\
f(-x)=-f(x)\implies\int_{-\infty}^\infty f(x)dx=0\\
f(-x)=f(x)\implies\int_{-\infty}^0f(x)dx=\int_{0}^\infty f(x)dx\\
f(-x)=-f(x)\implies\int_{-\infty}^0f(x)dx=-\int_{0}^\infty f(x)dx
\end{lgathered}
$$

---
### dirac delta
- generalized function concentrated at single point with unit integral

---
### dirac delta formula
$$
\begin{lgathered}
H(x)=\begin{cases}
0,&x<a\\
1,&x>a
\end{cases}\\
\delta(x)=\frac{d}{dx}H(x)\\
\int_{-\infty}^{\infty}f(ax\pm b)\delta(cx\pm d)\,dx
=\frac{1}{|c|}f\left(\mp\frac{ad}{c}\pm b\right)\\
\int_{-\infty}^{\infty}f(h(x))\delta(g(x))dx
=\sum_{i=1}^n\frac{f(h(x_i))}{|g'(x_i)|}\\
\forall i\in(1,\dots,n):g(x_i)=0
\end{lgathered}
$$

---
### orthogonality
- property of two functions whose inner product equal zero, generalizing the geometric concept of perpendicularity to function spaces

---
### orthogonality formula
$$
\begin{lgathered}
\frac{1}{2\pi}\int_{-\infty}^\infty\cos(px)\cos(qx)dx=\frac{1}{2}[\delta(p-q)+\delta(p+q)]\\
\frac{1}{2\pi}\int_{-\infty}^\infty\sin(px)\sin(qx)dx=\frac{1}{2}[\delta(p-q)-\delta(p+q)]\\
\frac{1}{2\pi}\int_{-\infty}^\infty\cos(px)\sin(qx)dx=0
\end{lgathered}
$$

---
### phasor
- complex number representing the amplitude and phase of sinusoidal oscillation

---
### phasor formula
$$
\begin{lgathered}
\tilde f=\sum_{j=1}^nA_je^{i\phi_j}\\
A=\sqrt{(\sum_{j=1}^nA_j\cos\phi_j)^2+(\sum_{j=1}^nA_j\sin\phi_j)^2}\\
\phi=\arctan\frac{\sum_{j=1}^nA_j\sin\phi_j}{\sum_{j=1}^nA_j\cos\phi_j}\\
f(t)=A\cos(\omega t+\phi)\\
A=\text{amplitude}\\
\phi=\text{phase angle}\\
t=\text{time}
\end{lgathered}
$$

---
