---


---
### system of linear equations
- collection of $m$ linear equations, each with linear combination of the same $n$ variables

---
### system of linear equations formula
$$
\begin{lgathered}
A\vec x=\vec b\\
\begin{bmatrix}
a_{11}&a_{12}&\cdots&a_{1n}\\
a_{21}&a_{22}&\cdots&a_{2n}\\
\vdots&\vdots&\ddots&\vdots\\
a_{m1}&a_{m2}&\cdots&a_{\text{mn}}\\
\end{bmatrix}\begin{bmatrix}
x_{1}\\
x_{2}\\
\vdots\\
x_{n}
\end{bmatrix}=\begin{bmatrix}
b_{1}\\
b_{2}\\
\vdots\\
b_{m}
\end{bmatrix}\\
\begin{array}{l}

a_{11}x_{1}+a_{12}x_{2}+\cdots+a_{1n}x_{n}=b_{1}\\
a_{21}x_{1}+a_{22}x_{2}+\cdots+a_{2n}x_{n}=b_{2}\\
\quad\vdots\quad\qquad\vdots\quad\qquad\ddots\qquad\vdots\qquad\vdots\\
a_{m1}x_{1}+a_{m2}x_{2}+\cdots+a_{\text{mn}}x_{n}=b_{m}
\end{array}\\
A=\text{coefficient matrix}\\
\vec x=\text{solution vector}\\
\vec b=\text{constant vector}
\end{lgathered}
$$

---
### naive gaussian elimination
- transform linear system into equivalent upper triangular system that can be solved using backward substitution

---
### naive gaussian elimination formula
$$
\begin{lgathered}
A^{(1)}=A\\
\vec b^{(1)}=\vec b\\
k=1,\dots,n-1\\
p_k=a_{\text{kk}}^{(k)}\\
m_{\text{ik}}=\frac{a_{\text{ik}}^{(k)}}{a_{\text{kk}}^{(k)}}\\
\langle R_i\rangle\leftarrow\langle R_i\rangle-m_{\text{ik}}\langle R_k\rangle\\
U=A^{(n)}\\
\vec c=\vec b^{(n)}\\
A\vec x=\vec b\rightarrow U\vec x=\vec c\\
x_i=\frac{c_i-\sum_{j=i+1}^nu_{\text{ij}}x_j}{u_{\text{ii}}}
\end{lgathered}
$$

---
### naive gaussian elimination complexity
- number of  naive gaussian elimination operations performed as function of input size

---
### naive gaussian elimination complexity formula
$$
\begin{lgathered}
T_{\text{elim}}(n)=\frac{2}{3}n^3+\frac{1}{2}n^2-\frac{7}{6}n\\
T_{\text{back}}(n)=n^2\\
T(n)=\frac{2}{3}n^3+\frac{3}{2}n^2-\frac{7}{6}n
\end{lgathered}
$$

---
### partial pivoting
- select pivot entry according to its size along pivot column

---
### partial pivoting formula
$$
\begin{lgathered}
p=\arg\max_{k\le i\le n}|a_{\text{ik}}^{(k)}|\\
\langle R_k\rangle\leftrightarrow\langle R_p\rangle\\
\forall i>k:|m_{\text{ik}}|\le1
\end{lgathered}
$$

---
### scaled partial pivoting
- select pivot entry according to its size relative to the scale of its row along pivot column

---
### scaled partial pivoting formula
$$
\begin{lgathered}
s_i=\max\limits_{1\le j\le n}|a_{\text{ij}}|\\
r_i=\frac{|a_{\text{ik}}^{(k)}|}{s_i}\\
p=\arg\max_{k\le i\le n}r_i\\
\langle R_k\rangle\leftrightarrow\langle R_p\rangle\\
\forall i>k:|m_{\text{ik}}|\le1
\end{lgathered}
$$

---
### complete pivoting
- select pivot entry according to its size along matrix

---
### complete pivoting formula
$$
\begin{lgathered}
(p,q)=\arg\max_{k\le i,j\le n}|a_{\text{ij}}^{(k)}|\\
\langle R_k\rangle\leftrightarrow\langle R_p\rangle\\
\langle C_k\rangle\leftrightarrow\langle C_q\rangle\\
PAQ=LU
\end{lgathered}
$$

---
### permutation matrix
- type III row operation with identity matrix
- permutation matrix multiplication with coefficient matrix equal type III row operation

---
### permutation matrix formula
$$
\begin{lgathered}
P^T=P^{-1}\\
PP^T=P^TP=I\\
P=P_rP_{r-1}\dots P_2P_1\\
\det(P)=(-1)^r
\end{lgathered}
$$

---
### matrix factorization
- separate the elimination process from the right-hand side, allowing the same matrix factorization to be reused for multiple systems

---
### matrix factorization formula
$$
\begin{lgathered}
A=LU
\end{lgathered}
$$

---
### LU factorization
- perform naive gaussian elimination
- put multiplier into lower triangular matrix
- put eliminated matrix into upper triangular matrix
- setup matrix equation
- solve first system of equations with forward substitution
- solve second system of equations with back substitution

---
### LU factorization formula
$$
\begin{lgathered}
A\vec x=\vec b\rightarrow A=LU\\
L^{(1)}=I\\
U^{(1)}=A\\
m_{\text{ik}}=\frac{u_{\text{ik}}}{u_{\text{kk}}}\\
L_{\text{ik}}=m_{\text{ik}}\\
U_{i}\leftarrow U_i-m_{\text{ik}}U_k\\
L\vec y=\vec b\rightarrow y_i=\frac{b_i-\sum_{j=1}^{i-1}l_{\text{ij}}y_j}{l_{\text{jj}}}\\
U\vec x=\vec y\rightarrow x_i=\frac{y_i-\sum_{j=i+1}^nu_{\text{ij}}x_j}{u_{\text{ii}}}\\
\end{lgathered}
$$

---
### LU factorization complexity
- speed of LU factorization

---
### LU factorization complexity formula
$$
\begin{lgathered}
T(n)_{\text{elim}}=\frac{2}{3}n^3-\frac{1}{2}n^2-\frac{1}{6}n\\\\
T(n)_{\text{for}}=n^2-n\\
T(n)_{\text{back}}=n^2\\
T(n)=\frac{2}{3}n^3+\frac{3}{2}n^2-\frac{7}{6}n
\end{lgathered}
$$

---
### PLU factorization
- extend LU factorization to general nonsingular matrices while improving numerical stability

---
### PLU factorization formula
$$
\begin{lgathered}
A\vec x=\vec b\\
p=\arg\max_{i\ge k}|a_{\text{ik}}|\\
\forall a\in A:\langle R_k\rangle\iff\langle R_p\rangle\\
\forall m\in L:\langle R_k\rangle\iff\langle R_p\rangle\\
m_{\text{ij}}=\frac{a_{\text{ij}}}{a_{\text{jj}}}\\
\langle R_i\rangle\implies\langle R_i\rangle-m_{\text{ij}}\langle R_j\rangle\\
A\vec x=\vec b\rightarrow PA=LU\\
L^{(1)}=I\\
U^{(1)}=A\\
m_{\text{ik}}=\frac{u_{\text{ik}}}{u_{\text{kk}}}\\
L_{\text{ik}}=m_{\text{ik}}\\
U_{i}\leftarrow U_i-m_{\text{ik}}U_k\\
L\vec y=P\vec b\implies y_i=\frac{\sum_{j=1}^{n}p_{\text{ij}}b_i-\sum_{j=1}^{i-1}m_{\text{ij}}y_j}{m_{\text{jj}}}\\
U\vec x=\vec y\impliedby x_i=\frac{y_i-\sum_{j=i+1}^nu_{\text{ij}}x_j}{u_{\text{jj}}}\\
\end{lgathered}
$$

---
### norm
- measure of the magnitude of object

---
### norm formula
$$
\begin{lgathered}
\|v\|\ge0\\
\|v\|=0\iff v=0\\
c\in\mathbb R\implies\|cv\|=(|c|)(\|v\|)\\
\|v_{1}+v_{2}\|\le\|v_{1}\|+\|v_{2}\|
\end{lgathered}
$$

---
### vector norm
- measure of the magnitude of vector

---
### vector norm formula
$$
\begin{lgathered}
\|\vec x\|_p=\left(\sum_{i=1}^n|x_i|^p\right)^{1/p}\\
\|\vec x\|_\infty=\max_{1\le i\le n}|x_i|\\
\vec x=\text{real vector}
\end{lgathered}
$$

---
### matrix norm
- measure of the magnitude of matrix

---
### matrix norm formula
$$
\begin{lgathered}
\|A\|_1=\max_{1\le j\le n}\sum_{i=1}^n|a_{\text{ij}}|\\
\|A\|_\infty=\max_{1\le i\le n}\sum_{j=1}^n|a_{\text{ij}}|\\
A=\text{coefficient matrix}\\
i=\text{row index}\\
j=\text{column index}\\
a=\text{entry}
\end{lgathered}
$$

---
### operator norm
- maximum scaling factor of linear transformation

---
### operator norm formula
$$
\begin{lgathered}
\|A\|=\max_{x\ne0}\frac{\|A\vec x\|}{\|\vec x\|}\implies\|A\vec x\|\le(\|A\|)(\|\vec x\|)\\
A=\text{coefficient matrix}\\
\vec x=\text{real vector}
\end{lgathered}
$$

---
### forward error
- absolute distance between real vector and computed vector

---
### forward error formula
$$
\begin{lgathered}
e_f=\|\vec x-\vec x_c\|_\infty\\
\vec x=\text{real vector}\\
\vec x_c=\text{computed vector}\\
\end{lgathered}
$$

---
### backward error
- absolute distance between real solution and computed solution

---
### backward error formula
$$
\begin{lgathered}
e_b=\|\vec b-A\vec x_c\|_\infty\\
\vec b=\text{constant vector}\\
A=\text{coefficient matrix}\\
\vec x_c=\text{computed vector}
\end{lgathered}
$$

---
### relative error
- relative distance between real vector and computed vector
- relative distance between real solution and computed solution

---
### relative error formula
$$
\begin{lgathered}
e_f'=\frac{\|\vec x-\vec x_c\|_\infty}{\|\vec x\|_\infty}\\
e_b'=\frac{\|\vec b-A\vec x_c\|_\infty}{\|\vec b\|_\infty}\\
\vec x_c=\text{computed vector}\\
\vec x=\text{real vector}\\
\vec b=\text{constant vector}\\
A=\text{coefficient matrix}
\end{lgathered}
$$

---
### error magnification factor
- ratio between relative solution error and relative input error

---
### error magnification factor formula
$$
\begin{lgathered}
M=\frac{e_f'}{e_b'}=\frac{(\|\vec x-\vec x_c\|_\infty)(\|\vec b\|_\infty)}{(\|\vec b-A\vec x_c\|_\infty)(\|\vec x\|_\infty)}\\
e_f'=\text{relative forward error}\\
e_b'=\text{relative backward error}\\
\vec x=\text{real vector}\\
\vec x_c=\text{computed vector}\\
\vec b=\text{constant vector}\\
A=\text{coefficient matrix}\\
\end{lgathered}
$$

---
### condition number
- maximum possible error magnification factor

---
### condition number formula
$$
\begin{lgathered}
M=\frac{e_f'}{e_b'}\le\text{cond}(A)=(\|A\|)(\|A^{-1}\|)\\
M=\text{error magnification factor}\\
e_f'=\text{relative forward error}\\
e_b'=\text{relative backward error}\\
A=\text{coefficient matrix}
\end{lgathered}
$$

---
### well-conditioned
- small perturbation of input equal small solution error

---
### well-conditioned formula
$$
\begin{lgathered}
\text{cond}(A)\approx1\\
A=\text{coefficient matrix}
\end{lgathered}
$$

---
### ill-conditioned
- small perturbation of input equal large solution error

---
### ill-conditioned formula
$$
\begin{lgathered}
\text{cond}(A)\gg1\\
A=\text{coefficient matrix}
\end{lgathered}
$$

---
