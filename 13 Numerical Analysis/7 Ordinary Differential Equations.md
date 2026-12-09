### linear ode
- definition

---
### linear ode formula
$$
\begin{lgathered}
\frac{dy}{dt}+P(t)y=Q(t)\\
\mu(t)=e^{\int_a^tP(s)ds}\\
y(t)=\frac{y_0+\int_a^t\mu(s)Q(s)ds}{\mu(t)}
\end{lgathered}
$$

---
### separable ode formula
- definition

---
### separable ode formula formula
$$
\begin{lgathered}
\frac{dy}{dt}=g(t)q(y)\\
\frac{dy}{q(y)}=g(t)dt\\
\int_{y_0}^{y(t)}\frac{du}{q(u)}
=\int_a^tg(s)ds
\end{lgathered}
$$

---
### initial value problem
- ordinary differential equation together with initial condition

---
### initial value problem formula
$$
\begin{lgathered}
y(t)=y_0+\int_a^tf(s,y)ds\\
y(t_{i+1})=y(t_i)+\int_{t_i}^{t_{i+1}}f(s,y)ds\\
y(a)=y_0\\
t\in[a,b]
\end{lgathered}
$$

---
### local truncation error
- error after single time step

---
### local truncation error formula
$$
\begin{lgathered}
e_{i+1}=O(h^{p+1})=y_{i+1}-[y_i+h\Phi(t_i,y_i,h)]
\end{lgathered}
$$

---
### global truncation error
- error after multiple time steps

---
### global truncation error formula
$$
\begin{lgathered}
E_i=O(h^p)=y_i-\hat y_i
\end{lgathered}
$$

---
### one-step method
- numerical methods that approximate the next state entirely from the current state and intermediate evaluations within the current time step

---
### one-step method formula
$$
\begin{lgathered}
y_{i+1}=y_i+h\Phi(t_i,y_i,h)
\end{lgathered}
$$

---
### explicit method
- numerical methods that approximate next state entirely from known quantities

---
### explicit method formula
$$
\begin{lgathered}
y_{i+1}=G(t_i,y_i,h)
\end{lgathered}
$$

---
### implicit method
- numerical methods where the next state appears on both sides of the defining equation, requiring algebraic equation solution

---
### implicit method formula
$$
\begin{lgathered}
y_{i+1}=G(t_i,y_i,y_{i+1},h)
\end{lgathered}
$$

---
### existence and uniqueness
- sufficient conditions under which there exists unique solution of initial value problem

---
### existence and uniqueness formula
$$
\begin{lgathered}
f\in C([a,b]\times\mathbb R)\\
\exists L\ge0:\frac{|f(t,y_1)-f(t,y_2)|}{|y_1-y_2|}\leq L\\
\implies\exists!y\in C^1([a,b]):\begin{cases}
\dfrac{dy}{dt}=f(t,y)\\
y(a)=y_0\\
\end{cases}
\end{lgathered}
$$

---
### well-posedness
- there exists unique solution of initial value problem with continuous dependence on initial condition

---
### well-posedness formula
$$
\begin{lgathered}
|y(t)-z(t)|\le e^{L(t-a)}|y(a)-z(a)|
\end{lgathered}
$$

---
### forward euler method
- approximate the solution at the next time step using the tangent line at the current point
- aka explicit euler method

---
### forward euler method formula
$$
\begin{lgathered}
y_{i+1}=y_i+hf(t_i,y_i)\\
|e_{i+1}|=O(h^2)\leq\frac{h^2}{2}\max_{t\in[t_i,t_{i+1}]}|y''(t)|\\
|E_i|=O(h)\le\frac{h}{2L}(e^{L(t_i-a)}-1)\max\limits_{t\in[a,b]}|y''(t)|
\end{lgathered}
$$

---
### explicit trapezoid method
- approximate the next state using the average of the initial slope and the predicted endpoint slope
- aka improved euler method
- aka heun method

---
### explicit trapezoid method formula
$$
\begin{lgathered}
\hat y_{i+1}=y_i+hf(t_i,y_i)\\
y_{i+1}=y_i+\frac{h}{2}\left[f(t_i,y_i)+f(t_{i+1},\hat y_{i+1})\right]\\
e_{i+1}=O(h^3)\\
E_i=O(h^2)
\end{lgathered}
$$

---
### taylor method
- approximate the next state by truncating the taylor expansion of the exact solution about the current state

---
### taylor method formula
$$
\begin{lgathered}
y_{i+1}=y_i+\sum_{j=1}^{p}\frac{h^j}{j!}D^{j-1}f(t_i,y_i)\\
D=\frac{\partial}{\partial t}+f(t,y)\frac{\partial}{\partial y}\\
\frac{dy}{dt}=f\\
\frac{d^2y}{dt^2}=Df\\
\vdots\\
y^{(j)}=D^{j-1}f\\
|e_{i+1}|\leq\frac{h^{p+1}}{(p+1)!}\max_{t\in[t_i,t_{i+1}]}|y^{(p+1)}(t)|\\
E_i=O(h^p)
\end{lgathered}
$$

---
### system method
- solution of nth-order ode equal solution of system of $n$ 1st-order odes

---
### system method formula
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
### explicit midpoint method
- approximate the next state using the slope evaluated at predicted midpoint
- aka modified euler method
- aka second-order runge-kutta

---
### explicit midpoint method formula
$$
\begin{lgathered}
k_1=f(t_i,y_i)\\
k_2=f\left(t_i+\frac h2,y_i+\frac h2k_1\right)\\
y_{i+1}=y_i+hk_2\\
e_{i+1}=O(h^3)\\
E_i=O(h^2)\\
\end{lgathered}
$$

---
### fourth-order runge-kutta
- approximate the next state using weighted average of four slope evaluations at intermediate states within time step

---
### fourth-order runge-kutta formula
$$
\begin{lgathered}
k_1=f(t_i,y_i)\\
k_2=f(t_i+\frac h2,y_i+\frac h2k_1)\\
k_3=f(t_i+\frac h2,y_i+\frac h2k_2)\\
k_4=f(t_i+h,y_i+hk_3)\\
y_{i+1}=y_i+\frac h6(k_1+2k_2+2k_3+k_4)\\
e_{i+1}=O(h^5)\\
E_i=O(h^4)\\
\end{lgathered}
$$

---
### backward euler method
- approximate the next state using the slope evaluated at the unknown endpoint
- aka implicit euler method

---
### backward euler method formula
$$
\begin{lgathered}
y_{i+1}=y_i+hf(t_{i+1},y_{i+1})\\
z_0=y_i+hf(t_i,y_i)\\
z_{k+1}=z_k-\frac{z_k-y_i-hf(t_{i+1},z_k)}{1-h\frac{\partial}{\partial y}f(t_{i+1},z_k)}\\
g(z)=z-y_i-hf(t_{i+1},z)=0\\
e_{i+1}=O(h^2)\\
E_i=O(h)
\end{lgathered}
$$

---
### implicit trapezoid method
- approximate the next state using the average of the slopes evaluated at the current and next states

---
### implicit trapezoid method formula
$$
\begin{lgathered}
y_{i+1}=y_i+\frac{h}{2}[f(t_i,y_i)+f(t_{i+1},y_{i+1})]\\
z_0=y_i+hf(t_i,y_i)\\
z_{k+1}=z_k-\frac{z_k-y_i-\frac{h}{2}[f(t_i,y_i)+f(t_{i+1},z_k)]}{1-\frac{h}{2}\frac{\partial}{\partial y}f(t_{i+1},z_k)}\\
g(z)=z-y_i-\frac{h}{2}[f(t_i,y_i)+f(t_{i+1},z)]=0\\
e_{i+1}=O(h^3)\\
E_i=O(h^2)
\end{lgathered}
$$

---
### lipschitz condition
- how rapidly function can change with respect to its input

---
### lipschitz condition formula
$$
\begin{lgathered}
\frac{|f(t,y_1)-f(t,y_2)|}{|y_1-y_2|}\leq L\\
L=\sup_{(t,y)\in\Omega}|\frac{\partial}{\partial y}f(t,y)|
\end{lgathered}
$$

---
### test ode
- analyze the numerical stability of ODE solver

---
### test ode formula
$$
\begin{lgathered}
\frac{dy}{dt}=\lambda y\\
y(a)=y_0\\
y(t)=y_0e^{\lambda(t-a)}\\
\operatorname{Re}(\lambda)<0
\end{lgathered}
$$

---
### amplification factor
- change of existing error after each time step

---
### amplification factor formula
$$
\begin{lgathered}
z=h\lambda\\
y_{i+1}=R(z)y_i\\
y_i=[R(z)]^iy_0
\end{lgathered}
$$

---
### absolute stability
- zero growth of existing error after each time step

---
### absolute stability formula
$$
\begin{lgathered}
|R(z)|\leq1\\
|R(z)|<1\implies\lim_{i\to\infty}y_i=0\\
S=\{z\in\mathbb C:|R(z)|\leq1\}
\end{lgathered}
$$

---
### forward euler stability
- step size condition where the forward euler method absolutely stable

---
### forward euler stability formula
$$
\begin{lgathered}
y_{i+1}=y_i+h\lambda y_i\\
y_{i+1}=(1+h\lambda)y_i\\
R(z)=1+z\\
|1+z|\leq1\\
-2\leq h\lambda\leq0\\
0<h\leq\frac{2}{|\lambda|}\\
\lambda<0
\end{lgathered}
$$

---
### backward euler stability
- step size condition where the backward euler method absolutely stable

---
### backward euler stability formula
$$
\begin{lgathered}
y_{i+1}=y_i+h\lambda y_{i+1}\\
y_{i+1}=\frac{1}{1-h\lambda}y_i\\
R(z)=\frac{1}{1-z}\\
\left|\frac{1}{1-z}\right|\leq1\\
h>0\\
\lambda<0
\end{lgathered}
$$

---
### explicit trapezoid stability
- step size condition where the explicit trapezoid method absolutely stable

---
### explicit trapezoid stability formula
$$
\begin{lgathered}
\hat y_{i+1}=(1+h\lambda)y_i\\
y_{i+1}=y_i+\frac{h\lambda}{2}(y_i+\hat y_{i+1})\\
y_{i+1}=\left(1+h\lambda+\frac{h^2\lambda^2}{2}\right)y_i\\
R(z)=1+z+\frac{z^2}{2}\\
\left|1+z+\frac{z^2}{2}\right|\leq1\\
-2\leq h\lambda\leq0\\
0<h\leq\frac{2}{|\lambda|}\\
\lambda<0
\end{lgathered}
$$

---
### implicit trapezoid stability
- step size condition where the implicit trapezoid method absolutely stable

---
### implicit trapezoid stability formula
$$
\begin{lgathered}
y_{i+1}=y_i+\frac{h\lambda}{2}(y_i+y_{i+1})\\
y_{i+1}=\frac{1+h\lambda/2}{1-h\lambda/2}y_i\\
R(z)=\frac{2+z}{2-z}\\
\left|\frac{2+z}{2-z}\right|\leq1\\
h>0\\
\lambda<0
\end{lgathered}
$$

---
### stiff ode
- step size of numerically stable ode much less step size of numerically accurate ode

---
### stiff ode formula
$$
\begin{lgathered}
h_{\text{stability}}\ll h_{\text{accuracy}}\\
\frac{d\vec y}{dt}=A\vec y\\
\kappa_{\text{stiff}}=
\frac{\max_j|\operatorname{Re}(\lambda_j)|}
{\min_j|\operatorname{Re}(\lambda_j)|}
\end{lgathered}
$$

---
### A-stability
- property of numerical method thats absolutely stable through the left half of the complex plane

---
### A-stability formula
$$
\begin{lgathered}
|R(z)|\leq1\\
\forall z\in\mathbb C:
\operatorname{Re}(z)\leq0
\end{lgathered}
$$

---
