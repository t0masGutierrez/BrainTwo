### double phasor
- complex number representing the amplitude and phase of two waves

---
### double phasor formula
$$
\begin{lgathered}
\tilde f=A_1e^{i\phi_1}+A_2e^{i\phi_2}\\
A=\sqrt{A_1^2+A_2^2+2A_1A_2\cos(\phi_2-\phi_1)}\\
\phi=\arctan(\frac{A_1\sin\phi_1+A_2\sin\phi_2}{A_1\cos\phi_1+A_2\cos\phi_2})\\
f(t)=A\cos(\omega t+\phi)\\
A=\text{amplitude}\\
\phi=\text{phase angle}\\
t=\text{time}
\end{lgathered}
$$

---
### multiple phasor
- complex number representing the amplitude and phase of multiple waves

---
### multiple phasor formula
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
### constructive interference
- combination of two or more waves equal larger wave

---
### constructive interference formula
$$
\begin{lgathered}
\Delta\phi=k\Delta r=\frac{2\pi d\sin\theta}{\lambda}=0\\
k=\text{wavenumber}\\
r=\text{path length}\\
d=\text{slit distance}\\
\lambda=\text{wavelength}
\end{lgathered}
$$

---
### destructive interference
- combination of two or more waves equal smaller wave

---
### destructive interference formula
$$
\begin{lgathered}
\Delta\phi=k\Delta r=\frac{2\pi d\sin\theta}{\lambda}=\pi\\
k=\text{wavenumber}\\
r=\text{path length}\\
d=\text{slit distance}\\
\lambda=\text{wavelength}
\end{lgathered}
$$

---
### diffraction grating
- array of equally spaced slits which separates polychromatic light into its constituent wavelengths

---
### diffraction grating formula
$$
\begin{lgathered}
d=\frac{1}{\sigma}\\
d\sin\theta_m=m\lambda\implies\text{bright}\\
d\sin\theta_m=(m+\frac{1}{2})\lambda\implies\text{dark}\\
m_{\max}=\left\lfloor\frac{d}{\lambda}\right\rfloor\\
\#m=2m_{\max}+1\\
\frac{\Delta\theta}{\Delta\lambda}\approx\frac{m}{d\cos\theta_m}\\
\Delta\theta_{\text{half}}\approx\frac{\lambda}{Nd\cos\theta}\\
\Delta\lambda>\frac{0.5(\lambda_1+\lambda_2)}{|m|N}\\
m\in\mathbb Z
\end{lgathered}
$$

---
### double slit interference
- superposition of waves from two coherent slits producing alternating bright and dark fringes

---
### double slit interference formula
$$
\begin{lgathered}
I(\theta)=I_0\cos^2(\frac{\pi d\sin\theta}{\lambda})\\
I=\text{intensity}\\
d=\text{slit spacing}\\
\lambda=\text{wavelength}
\end{lgathered}
$$

---
### multiple slit interference
- superposition of waves from multiple coherent slits producing principal maxima and secondary maxima

---
### multiple slit interference formula
$$
\begin{lgathered}
I(\theta)=(\frac{I_0}{N^2})\frac{\sin^2(N\frac{\pi d\sin\theta}{\lambda})}{\sin^2(\frac{\pi d\sin\theta}{\lambda})}\\
I=\text{intensity}\\
N=\text{number of slits}\\
d=\text{slit spacing}\\
\lambda=\text{wavelength}
\end{lgathered}
$$

---
### diffraction
- spreading and interference of waves passing through slit of finite width

---
### diffraction formula
$$
\begin{lgathered}
I(\theta)=I_0\frac{\sin^2(\frac{\pi a\sin\theta}{\lambda})}{(\frac{\pi a\sin\theta}{\lambda})^2}\\
I=\text{intensity}\\
a=\text{slit width}\\
\lambda=\text{wavelength}
\end{lgathered}
$$

---
### multiple slit diffraction-interference
- each slit produces diffraction pattern
- interference between the slits produces fringes within that diffraction pattern

---
### multiple slit diffraction-interference formula
$$
\begin{lgathered}
I(\theta)=(\frac{I_0}{N^2})(\frac{\sin^2(\frac{\pi a\sin\theta}{\lambda})}{(\frac{\pi a\sin\theta}{\lambda})^2})(\frac{\sin^2(N\frac{\pi d\sin\theta}{\lambda})}{\sin^2(\frac{\pi d\sin\theta}{\lambda})})\\
I=\text{intensity}\\
N=\text{number of slits}\\
d=\text{slit spacing}\\
\lambda=\text{wavelength}
\end{lgathered}
$$

---
### rayleigh criterion
- resolution where the principal maximum of one diffraction pattern coincide with the first minimum of another

---
### rayleigh criterion formula
$$
\begin{lgathered}
\theta_{\text{min}}\approx\frac{\lambda}{a}\\
\theta_{\text{min}}\approx1.22\frac{\lambda}{D}\approx\frac{\Delta x}{L}\\
\lambda=\text{wavelength}\\
a=\text{slit width}\\
D=\text{diameter}\\
\Delta x=\text{resolution}\\
L=\text{camera distance}
\end{lgathered}
$$

---
### interference extrema
- number of minima and secondary maxima between adjacent principal maxima of multiple slit interference

---
### interference extrema formula
$$
\begin{lgathered}
I(0)=N^2I_0\\
\text{\# minima}=N-1\\
\text{\# secondary maxima}=N-2\\
d\sin\theta_p=p\lambda\implies\text{bright}\\
d\sin\theta_q=\frac{q\lambda}{N}\implies\text{dark}\\
p\in\mathbb Z\\
q\in\mathbb Z\setminus N\mathbb Z\\
N=\text{number of slits}\\
I=\text{intensity}
\end{lgathered}
$$

---
### interference spacing
- position and separation of interference extrema on screen

---
### interference spacing formula
$$
\begin{lgathered}
y=L\tan\theta\approx L\sin\theta\\
y\approx\frac{m\lambda L}{d}\implies\text{bright}\\
y\approx\frac{(m+\frac{j}{2})\lambda L}{d}\implies\text{dark}\\
\Delta y=\frac{\lambda L}{d}\\
m\in\mathbb Z\\
j\in(1,\dots,N-1)\\
y=\text{position}\\
L=\text{screen distance}\\
\lambda=\text{wavelength}\\
d=\text{slit distance}
\end{lgathered}
$$

---
### diffraction width
- angular and spatial separation between the first diffraction minima on either side of the central maximum

---
### diffraction width formula
$$
\begin{lgathered}
\Delta\theta_1\approx\frac{2\lambda}{a}\\
\Delta y_1\approx\frac{2\lambda L}{a}\\
\lambda=\text{wavelength}\\
a=\text{slit width}\\
L=\text{screen distance}
\end{lgathered}
$$

---
