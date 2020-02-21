Welcome to the Kalman-filter wiki!

## Centralized Kalman Filtering

Consider a centralized agent that observes
$$y(1{:}t-1)$$ to generate an estimate $\hat z^\cen(t)$ to minimize
\begin{equation*} %\label{eq:cent-cost}
	\EXP[(Lx(t) - \hat z^\cen(t))^\TRANS(Lx(t) - \hat z^\cen(t))].
\end{equation*}
Again from~\cite{Caines1987},
\begin{equation*}
\hat z^\cen(t) = L \hat x(t),
\end{equation*}
where $\hat x(t) = \EXP[x(t)|y(1{:}t-1)]$ is the delayed centralized estimate
of the state. We have that $\hat x(1) = 0$
and for $t \ge 1$,
\begin{equation} \label{eq:cent-1}
\hat x(t+1) = A \hat x(t) + A K(t) [y(t) - C \hat x(t)],
\end{equation}
where
\begin{equation} \label{eq:cent-2}
  K(t) = P(t)C^\TRANS [CP(t)C^\TRANS + R]^{-1},
\end{equation}
and
\(
  P(t) = \VAR(x(t) - \hat x(t))
\)
is the covariance of the error $\tilde x(t) \DEFINED x(t)- \hat x(t)$. $P(t)$
can be pre-computed recursively using the forward Riccati equation: $P(1) =
\Sigma_x$ and for $t \ge 1$,
\begin{equation} \label{eq:cent-3}
  P(t+1) = A \Delta(t) P(t)\Delta(t)^\TRANS A^\TRANS + AK(t)RK(t)^\TRANS A^\TRANS
  + Q,
\end{equation}
where $\Delta(t) = I - K(t) C$.