### simultaneity property
- solution of nth-order ode equal solution of system of $n$ 1st-order odes

---
### simultaneity property formula
$$
\begin{lgathered}
a_{n}(t)\frac{d^{n}y}{dt^{n}}+a_{n-1}(t)\frac{d^{n-1}y}{dt^{n-1}}+\dots+a_{0}y=0\\
\begin{cases}
x_{1}(t)=y\\
x_{2}(t)=\frac{dy}{dt}\\
\ \ \ \vdots\\
x_{n}(t)=\frac{d^{n-1}y}{dt^{n-1}}
\end{cases}\implies\begin{cases}\frac{dx_{1}}{dt}=x_{2}\\
\frac{dx_{2}}{dt}=x_{3}\\
\ \ \ \vdots\\
\frac{dx_{n-1}}{dt}=x_{n}\\
\frac{dx_{n}}{dt}=-(\frac{a_{n-1}(t)x_{n}+a_{n-2}(t)x_{n-1}+\dots+a_{0}x_{1}}{a_{n}(t)})
\end{cases}\\
\end{lgathered}
$$

---
### linear system ode
- matrix equal system of $n$ 1st-order homogeneous linear constant coefficient odes

---
### linear system ode formula
$$
\begin{lgathered}
\frac{d\vec x}{dt}=A\vec x(t)\\
\vec x=\text{solution}\\
t=\text{independent variable}\\
A=\text{coefficient matrix}
\end{lgathered}
$$

---
### general solution of linear system ode
- eigensolution of matrix equal solution of linear system ode

---
### general solution of linear system ode formula
$$
\begin{lgathered}
\frac{d\vec x}{dt}=A\vec x\implies\vec x(t)=\exp(\lambda t)\vec v\\
\vec x=\text{solution}\\
t=\text{independent variable}\\
A=\text{coefficient matrix}\\
\lambda=\text{eigenvalue}\\
\vec v=\text{eigenvector}
\end{lgathered}
$$

---
### characteristic equation
- root of characteristic equation equal eigenvalue of matrix

---
### characteristic equation formula
$$
\begin{lgathered}
\det(A-\lambda I)=0\\
A=\text{coefficient matrix}\\
\lambda=\text{eigenvalue}\\
I=\text{identity matrix}
\end{lgathered}
$$

---
### distinct eigenvalues
- distinct roots of characteristic equation

---
### distinct eigenvalues formula
$$
\begin{lgathered}
\vec x(t)=\sum_{i=1}^{n}C_{i}e^{\lambda_{i}t}\vec v_{i}\\
\lambda=\text{eigenvalue}\\
t=\text{independent variable}\\
\vec v=\text{eigenvector}
\end{lgathered}
$$

---
### complex eigenvalues
- complex roots of characteristic equation

---
### complex eigenvalues formula
$$
\begin{lgathered}
\vec x(t)=C_{1}e^{\alpha t}(\vec p\cos\beta t-\vec q\sin\beta t)+C_{2}e^{\alpha t}(\vec p\sin\beta t+\vec q\cos\beta t)\\
\lambda=\alpha+\beta i\\
\vec v=\vec p+\vec qi\\
C=\text{constant}\\
\lambda=\text{eigenvalue}\\
\alpha,\vec p=\text{real part}\\
\beta,\vec q=\text{imaginary part}\\
t=\text{independent variable}\\
\vec v=\text{eigenvector}
\end{lgathered}
$$

---
### defective matrix
- number of linearly independent eigenvectors lesser algebraic multiplicity of eigenvalue

---
### defective matrix formula
$$
\begin{lgathered}
\dim\ker(A-\lambda I)<m\\
A=\text{coefficient matrix}\\
\lambda=\text{eigenvalue}\\
I=\text{identity matrix}\\
m=\text{algebraic multiplicity}
\end{lgathered}
$$

---
### generalized eigenvector
- additional linearly independent eigenvector for defective matrix

---
### generalized eigenvector formula
$$
\begin{lgathered}
(A-\lambda I)\vec v_{k}=\vec v_{k-1}\\
A=\text{coefficient matrix}\\
\lambda=\text{eigenvalue}\\
I=\text{identity matrix}\\
k=\text{generalized rank}\\
\vec v_k=\text{generalized eigenvector}\\
\vec v_{k-1}=\text{eigenvector}
\end{lgathered}
$$

---
### repeated eigenvalues
- repeated roots of characteristic equation

---
### repeated eigenvalues formula
$$
\begin{lgathered}
\vec x(t)=e^{\lambda t}\sum_{m=1}^{k}C_{m}\sum_{j=1}^{m}\frac{t^{m-j}}{(m-j)!}\vec v_{j}\\
\lambda=\text{eigenvalue}\\
t=\text{independent variable}\\
k=\text{number of generalized eigenvectors}\\
m=\text{generalized rank}\\
C=\text{constant}\\
\vec v=\text{generalized eigenvector}
\end{lgathered}
$$

---
### fundamental matrix
- matrix whose columns form the fundamental set

---
### fundamental matrix formula
$$
\begin{lgathered}
\Phi(t)=\begin{bmatrix}\vert&\vert&&\vert\\
\vec{x}_{1}(t)&\vec{x}_{2}(t)&\cdots&\vec{x}_{n}(t)\\
\vert&\vert&&\vert\end{bmatrix}\\
\vec x=\text{solution}\\
t=\text{independent variable}
\end{lgathered}
$$

---
### matrix exponential
- general solution of linear system ode

---
### matrix exponential formula
$$
\begin{lgathered}
e^{At}=\sum_{i=0}^{\infty}\frac{A^{i}t^{i}}{i!}=\Phi(t)\Phi^{-1}(0)\implies\vec x(t)=e^{At}\vec x(0)\\
A=\text{coefficient matrix}\\
t=\text{independent variable}\\
\Phi=\text{fundamental matrix}\\
\vec x=\text{solution}
\end{lgathered}
$$

---
