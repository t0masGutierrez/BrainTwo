### ordinary differential equation
- equation involving unknown function and its derivatives

---
### ordinary differential equation formula
$$
\begin{lgathered}
\frac{dy}{dt}=f(t,y(t))\\
t=\text{independent variable}\\
y=\text{solution}
\end{lgathered}
$$

---
### initial value problem
- ordinary differential equation together with initial condition

---
### initial value problem formula
$$
\begin{lgathered}
y(t)=y_0+\int_a^tf(s,y(s))ds\\
y(t_{i+1})=y(t_i)+\int_{t_i}^{t_{i+1}}f(s,y(s))ds\\
y(a)=y_0\\
t\in[a,b]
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
|e_{i+1}|\leq\frac{h^2}{2}\max_{t\in[t_i,t_{i+1}]}|y''(t)|\\
E_i=O(h)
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
e_i=O(h^3)\\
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
e_i=O(h^3)\\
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
e_i=O(h^5)\\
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
### global error recurrence
- definition

---
### global error recurrence formula
$$
\begin{lgathered}

\end{lgathered}
$$

---
### term
- definition

---
