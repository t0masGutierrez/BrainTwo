### electric gauss law
- electric charge generate electric field
- positive electric charge charge equal electric field source
- negative electric charge charge equal electric field sink
- net electric flux through closed surface proportional net electric charge enclosed

---
### electric gauss law formula
$$
\begin{lgathered}
\oint_{\partial V}\vec E\cdot d\vec A=\frac{Q_{\text{enc}}}{\epsilon_0}\\
\nabla\cdot\vec E=\frac{dQ/dV}{\epsilon_0}\\
V=\text{volume}\\
\vec E=\text{electric field}\\
\vec A=\text{area}\\
Q=\text{electric charge}\\
\epsilon_0=8.85\times10^{-12}\\
\end{lgathered}
$$

---
### magnetic gauss law
- magnetic fields have no isolated sources or sinks
- net magnetic flux through closed surface equal zero

---
### magnetic gauss law formula
$$
\begin{lgathered}
\oint_{\partial V}\vec B\cdot d\vec A=0\\
\nabla\cdot\vec B=0\\
V=\text{volume}\\
\vec B=\text{magnetic field}\\
\vec A=\text{area}
\end{lgathered}
$$

---
### faradays law of induction
- changing magnetic field generate circulating electric field

---
### faradays law of induction formula
$$
\begin{lgathered}
\oint_{\partial A}\vec E\cdot d\vec L=\frac{-d}{dt}\int_{A}\vec B\cdot d\vec A\\
\nabla\times\vec E=\frac{-\partial\vec B}{\partial t}\\
A=\text{area}\\
\vec E=\text{electric field}\\
\vec L=\text{length}\\
t=\text{time}\\
\vec B=\text{magnetic field}\\

\end{lgathered}
$$

---
### ampere-maxwell law
- electric current generate magnetic field
- changing electric field generate magnetic field

---
### ampere-maxwell law formula
$$
\begin{lgathered}
\oint_{\partial A}\vec B\cdot d\vec L=\mu_0I_{\text{enc}}+\mu_0\epsilon_0\frac{d}{dt}\int_A\vec E\cdot d\vec A\\
\nabla\times\vec B=\mu_0\vec J+\mu_0\epsilon_0\frac{\partial\vec E}{\partial t}\\
A=\text{area}\\
\vec B=\text{magnetic field}\\
\vec L=\text{length}\\
\mu_0=1.26\times10^{-6}\\
I=\text{electric current}\\
\epsilon_0=8.85\times10^{-12}\\
t=\text{time}\\
\vec E=\text{electric field}\\
\vec J=\text{electric current density}
\end{lgathered}
$$

---
### electromagnetic wave
- relationship between electric field, magnetic field, and wavevector

---
### electromagnetic wave formula
$$
\begin{lgathered}
\vec B=\frac{1}{v}(\frac{\vec k}{\|\vec k\|}\times\vec E)\\
\vec E=v(\vec B\times\frac{\vec k}{\|\vec k\|})\\
\frac{\vec k}{\|\vec k\|}=\frac{\vec E\times\vec B}{\|\vec E\times\vec B\|}\\
v=\frac{E}{B}=\frac{\omega}{\|\vec k\|}\\
\hat E\times\hat B=\hat k\\
\hat B\times\hat k=\hat E\\
\hat k\times\hat E=\hat B\\
\end{lgathered}
$$

---
### interface
- boundary between two media

---
### interface formula
$$
\begin{lgathered}
\theta_1=\theta_r\\
\theta_1=\arccos(\frac{|\vec k_1\cdot\hat n|}{\|\vec k_1\|})\\
n_{1}\sin(\theta_{1})=n_{2}\sin(\theta_{2})\\
\theta_{c}=\arcsin(\frac{n_{2}}{n_{1}})\\
f_1=f_r=f_2\\
\frac{\lambda_2}{\lambda_1}=\frac{n_2}{n_1}\\
\|\vec k_1\|=\|\vec k_r\|\\
\|\vec k_2\|=\frac{n_2}{n_1}\|\vec k_1\|\\
\hat n=\hat z\implies\begin{cases}
k_{1x}=k_{\text{rx}}=k_{2x}\\
k_{1y}=k_{\text{ry}}=k_{2y}\\
k_{\text{rz}}=-k_{\text{1z}}\\
k_{2z}k_{\text{1z}}>0\\
\end{cases}
\end{lgathered}
$$

---
### normal wave interface
- interaction between incident EM wave, reflected EM wave, and transmitted EM wave at normal interface

---
### normal wave interface formula
$$
\begin{lgathered}
E_2=E_1+E_r
\end{lgathered}
$$

---
### normal amplitude reflection coefficient
- fraction of incident normal electric field amplitude reflected into the first medium

---
### normal amplitude reflection coefficient formula
$$
\begin{lgathered}
\frac{E_r}{E_1}=\frac{n_1-n_2}{n_1+n_2}\\
\end{lgathered}
$$

---
### normal amplitude transmission coefficient
- fraction of incident normal electric field amplitude transmitted into the second medium

---
### normal amplitude transmission coefficient formula
$$
\begin{lgathered}
\frac{E_2}{E_1}=\frac{2n_1}{n_1+n_2}\\
\end{lgathered}
$$

---
### normal reflectance
- fraction of incident normal intensity reflected into the first medium

---
### normal reflectance formula
$$
\begin{lgathered}
\frac{I_r}{I_1}=(\frac{E_r}{E_1})^2=(\frac{n_1-n_2}{n_1+n_2})^2\\
\end{lgathered}
$$

---
### normal transmittance
- fraction of incident normal intensity transmitted into the second medium

---
### normal transmittance formula
$$
\begin{lgathered}
\frac{I_2}{I_1}=1-(\frac{E_r}{E_1})^2=\frac{4n_1n_2}{(n_1+n_2)^2}\\
\end{lgathered}
$$

---
### plane of incidence
- plane containing both the incident wavevector and the surface normal

---
### plane of incidence formula
$$
\begin{lgathered}
\mathcal P=\text{span}\set{\vec k,\hat n}\\
\vec k=\text{wavevector}\\
\hat n=\text{normal direction}
\end{lgathered}
$$

---
### s polarization
- electric field perpendicular plane of incidence
- aka transverse electric field

---
### s polarization formula
$$
\begin{lgathered}
\vec E\perp\mathcal P\\
\hat s=\frac{\vec k\times\hat n}{\|\vec k\times\hat n\|}\\
E_s=\vec E\cdot\hat s
\end{lgathered}
$$

---
### p polarization
- electric field parallel plane of incidence
- aka transverse magnetic field

---
### p polarization formula
$$
\begin{lgathered}
\vec E\parallel\mathcal P\\
\hat p=\hat s\times\frac{\vec k}{\|\vec k\|}\\
E_p=\vec E\cdot\hat p
\end{lgathered}
$$

---
### polarization
- orientation of the electric field relative to the plane of incidence

---
### polarization formula
$$
\begin{lgathered}
\text{polarized}\implies E=E_s+E_p\\
\text{unpolarized}\implies E_s=E_p=\frac{1}{\sqrt2}E
\end{lgathered}
$$

---
### general wave interface
- interaction between incident EM wave, reflected EM wave, and transmitted EM wave at general interface

---
### general wave interface formula
$$
\begin{lgathered}
\alpha=\frac{\cos\theta_2}{\cos\theta_1}\\
\beta=\frac{n_2}{n_1}
\end{lgathered}
$$

---
### general amplitude reflection coefficient
- fraction of incident general electric field amplitude reflected into the first medium

---
### general amplitude reflection coefficient formula
$$
\begin{lgathered}
\vec E_1\perp\mathcal P\implies\frac{E_r}{E_1}=\frac{1-\alpha\beta}{1+\alpha\beta}\\
\vec E_1\parallel\mathcal P\implies\frac{E_r}{E_1}=\frac{\beta-\alpha}{\beta+\alpha}
\end{lgathered}
$$

---
### general amplitude transmission coefficient
- fraction of incident general electric field amplitude transmitted into the second medium

---
### general amplitude transmission coefficient formula
$$
\begin{lgathered}
\vec E_1\perp\mathcal P\implies\frac{E_2}{E_1}=\frac{2}{1+\alpha\beta}\\
\vec E_1\parallel\mathcal P\implies\frac{E_2}{E_1}=\frac{2}{\alpha+\beta}
\end{lgathered}
$$

---
### general reflectance
- fraction of incident general intensity reflected into the first medium

---
### general reflectance formula
$$
\begin{lgathered}
\vec E_1\perp\mathcal P\implies\frac{I_r}{I_1}=(\frac{E_r}{E_1})^2=(\frac{1-\alpha\beta}{1+\alpha\beta})^2\\
\vec E_1\parallel\mathcal P\implies\frac{I_r}{I_1}=(\frac{E_r}{E_1})^2=(\frac{\alpha-\beta}{\alpha+\beta})^2
\end{lgathered}
$$

---
### general transmittance
- fraction of incident general intensity transmitted into the second medium

---
### general transmittance formula
$$
\begin{lgathered}
\vec E_1\perp\mathcal P\implies\frac{I_2}{I_1}=1-(\frac{E_r}{E_1})^2=\frac{4\alpha\beta}{(1+\alpha\beta)^2}\\
\vec E_1\parallel\mathcal P\implies\frac{I_2}{I_1}=1-(\frac{E_r}{E_1})^2=\frac{4\alpha\beta}{(\alpha+\beta)^2}
\end{lgathered}
$$

---
### cross product
- vector quantity of dissimilarity between two vectors

---
### cross product formula
$$
\begin{lgathered}
\left[a,b,c\right]\times\hat x=[0,c,-b]\\
[a,b,c]\times\hat y=[-c,0,a]\\
[a,b,c]\times\hat z=[b,-a,0]\\
\begin{bmatrix}
a_x\\
a_y\\
a_z
\end{bmatrix}
\times
\begin{bmatrix}
b_x\\
b_y\\
b_z
\end{bmatrix}
=
\begin{bmatrix}
a_yb_z-a_zb_y\\
a_zb_x-a_xb_z\\
a_xb_y-a_yb_x
\end{bmatrix}
\end{lgathered}
$$

---
