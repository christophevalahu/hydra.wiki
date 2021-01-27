Fortunately, the effects of heating on the MS gate is well known and the infidelities are analytically derived in the original MS paper [1]:

\begin{equation}
\epsilon_H = 1 - \frac{1}{8} (3 + 4 e^{-\frac{\dot{n}\pi}{2\sqrt{q}\eta\Omega}} + e^{-\frac{2\dot{n}\pi}{\sqrt{q}\eta\Omega}})
\end{equation}

Here $\dot{n}$ is the heating rate in quanta/s, $\eta$ is the Lamb-Dicke parameter and $\Omega$ is the power of the sideband fields. The parameter $q$ is the number of loops completed by the MS gate. In general, we simply set this to $q=1$. 

The MS gate can be performed on any vibrational mode with sufficient spin-motion coupling. For a chain of 2 ions, we have two modes of motion appearing in every axis of vibration. The simplest motion, center of mass (COM), describes two ions vibrating in phase. Alternatively, the stretch mode (STR) is the out of phase motion. The heating rate is a function of the secular frequency, and also depends on which vibrational mode is used. The heating rate primarily depends on the electric field noise density $S_E$. We can make a fair assumption that the electric field PSD scales as 1/f, and can then talk about a scaled E-field spectral density, $\nu S_E(\nu)$. This is equivalent to quoting the value of the noise at 1 Hz. 

The heating rate functions for the COM and STR modes are [3]:

\begin{equation}
\dot{n}_{COM}(\nu_C) = \frac{e^2}{4 m \hbar \nu^2} \nu S_E(\nu)
\end{equation}

\begin{equation}
\dot{n}_{STR}(\nu_S) = \frac{e^2}{4 m }
\end{equation}

We now have all the functions necessary to compute errors due to heating in terms of the secular frequency $\nu$ and the scaled noise density $\nu S_E(\nu)$.