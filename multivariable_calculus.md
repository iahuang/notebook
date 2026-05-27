# Multivariable Calculus

---

# Parametric Curves

---

## Area of Parametric Curves

Consider the parametric curve defined by

$$
\begin{cases}
        x = f(t) \\
        y = g(t)
    \end{cases}~~\text{where $\alpha\leq t\leq \beta$}
$$

The area under the curve from $t=\alpha$ to $t=\beta$ is given by

$$A=\int_\alpha^\beta g(t)f'(t)\,dt$$

## Length of Parametric Curves

Consider the parametric curve defined by

$$
\begin{cases}
        x = f(t) \\
        y = g(t)
    \end{cases}~~\text{where $\alpha\leq t\leq \beta$}
$$

The length of the curve from $t=\alpha$ to $t=\beta$ is given by

$$L=\int_\alpha^\beta \sqrt{f'(t)^2+g'(t)^2}\,dt$$

## Tangents of Parametric Curves

Consider the parametric curve defined by

$$
\begin{cases}
        x = f(t) \\
        y = g(t)
    \end{cases}
$$

Assuming $f$ and $g$ are differentiable functions, a function giving the slope of the tangent line of the curve at $t$ is given by

$$\frac{dy}{dx}=\frac{\frac{dy}{dt}}{\frac{dx}{dt}}=\frac{g'(t)}{f'(t)}$$

so long as $\frac{dx}{dt}\neq 0$.

# Polar Coordinates

---

## Areas of Polar Curves

Consider the region bounded by a curve defined by the function $r(\theta)$. Then, the area of this region from $\theta=a$ to $\theta=b$ is given by

$$A=\int_a^b\frac{1}{2}r(\theta)^2\,d\theta$$

## Lengths of Polar Curves

Consider the polar curve defined by the function $r(\theta)$. The arc length of the curve from $\theta=a$ to $\theta=b$ is given by

$$L=\int_a^b\sqrt{r(\theta)^2+r'(\theta)^2}\,d\theta$$

## Tangents of Polar Curves

Consider the polar curve defined by the function $r(\theta)$. This curve may be written in parametric form as

$$\begin{cases}x=r(\theta)\cos\theta\\y=r(\theta)\sin\theta\end{cases}$$

Hence, a function for the slope of the tangent line of this curve is given by

$$\frac{dy}{dx}=\frac{\frac{dy}{d\theta}}{\frac{dx}{d\theta}}=\frac{\frac{d}{d\theta}(r(\theta)\sin\theta)}{\frac{d}{d\theta}(r(\theta)\cos\theta)}=\frac{r'(\theta)\sin\theta+r(\theta)\cos\theta}{r'(\theta)\cos\theta-r(\theta)\sin\theta}$$

# Conic Sections

---

## Parabolas

The standard form of a parabola is

$$y=ax^2+bx+c$$

A parabola may also be written in vertex form:

$$y-k=a(x-h)^2~~~\text{or}~~~y=a(x-h)^2+k$$

where $(h,k)$ defines the position of the vertex of the parabola.

## Ellipses

An ellipse is defined by the equation

$$\frac{x^2}{a^2}+\frac{y^2}{b^2}=1$$

where $a$ is the “radius” of the ellipse on the $x$ axis, and $b$ is the “radius” of the ellipse on the $y$ axis.

## Hyperbolas

$$\frac{x^2}{a^2}-\frac{y^2}{b^2}=1$$

# 3D Space

---

## Planes

$$ax+by+cz+d=0$$

## Paraboloids

$$\frac{z}{c}=\frac{x^2}{a^2}+\frac{y^2}{b^2}$$

## Ellipsoids

$$1=\left(\frac{x}{a}\right)^2+\left(\frac{y}{b}\right)^2+\left(\frac{z}{c}\right)^2$$

# Linear Algebra

---

## Dot Product

Let $\bold a=\lang a_1,a_2,a_3,\dots,a_n\rang$ and $\bold b=\lang b_1,b_2,b_3,\dots,b_n\rang$ be vectors.

$$\bold a\cdot \bold b=a_1b_1+a_2b_2+\dots+a_nb_n$$

Additionally,

$$\bold a\cdot \bold b=|\bold a|\,|\bold b|\cos\theta$$

where $\theta$ is the smallest angle between $\bold a$ and $\bold b$.

## Component (Scalar Projections)

Let $\bold a$ and $\bold b$ be vectors.

The **component of $\bold b$ along $\bold a$**, or the **scalar projection of $\bold b$ onto $\bold a$,** written $\text{comp}_{\bold{a}}\bold{b}$ is given by

$$\text{comp}_{\bold{a}}\bold{b}=\frac{\bold a\cdot \bold b}{|\bold a|}$$

## Projection

Let $\bold a$ and $\bold b$ be vectors.

The **projection of $\bold b$ onto $\bold a$,** written $\text{proj}_{\bold{a}}\bold b$ is given by

$$\text{proj}_{\bold{a}}\bold b=\frac{\bold a\cdot \bold b}{|\bold a|^2}\cdot \bold a$$

## Cross Product

Let $\bold a=\lang a_1,a_2,a_3\rang$ and $\bold b=\lang b_1,b_2,b_3\rang$ be vectors in $\R^3$. The cross product of $\bold a$ and $\bold b$, written $\bold a \times \bold b$ is given by

$$\bold a\times \bold b = \begin{vmatrix}a_2&a_3\\b_2&b_3\end{vmatrix}\bold i-\begin{vmatrix}a_1&a_3\\b_1&b_3\end{vmatrix}\bold j+\begin{vmatrix}a_1&a_2\\b_1&b_2\end{vmatrix}\bold k =\lang a_2b_3-a_3b_2,~a_3b_1-a_1b_3,~a_1b_2-a_2b_1\rang$$

where $\bold i$, $\bold j$, and $\bold k$ are the standard basis vectors

$$\bold i=\lang 1,0,0\rang\quad\bold j=\lang 0,1,0\rang\quad\bold k=\lang 0,0,1\rang$$

The resulting vector is a vector that is orthogonal to both $\bold a$ and $\bold b$.

## Lines

The vector form for a line in $\R^3$ is given by

$$\bold x=\bold{v}t+\bold v_0$$

This may be expanded into parametric form as such

$$x=at+x_0\quad y=bt+y_0\quad z=ct+z_0$$

where $\bold{v}=\lang a, b, c\rang$ is a direction vector and $\bold v_0=\lang x_0,y_0,z_0\rang$ is a position vector.

## Planes

Let $\bold n$ be a normal vector for a plane, and let $\bold v_0$ be a point on the plane. Then, the plane is the set of all vectors $\bold v$ satisfying

$$\bold n\cdot (\bold v-\bold v_0)=0$$

A plane may also be represented as the set of all points $\lang x,y,z\rang$ satisfying

$$ax+by+cz+d=0$$

In this case,

$$\bold n=\lang a, b, c\rang$$

is a normal vector for the plane.

## Distances from Points to Planes

Let $\bold n$ be a normal vector and $\bold p_0$ be a point on the plane. Let $\bold p_1$ be some point. Let $\bold b=\bold p_1-\bold p_0$. The distance from $\bold p_1$ to the plane is given by

$$D=|\text{comp}_{\bold n}\bold b|=\frac{|\bold n\cdot \bold b|}{|\bold n|}$$

# Vector Functions and Space Curves

---

## Vector Functions

Let $\bold r:\R\to\R^3$ be a function that takes a parameter and outputs a vector. $\bold r$ is called a **vector function.**

We may write $\bold r$ as follows

$$\bold r(t)=\lang f(t),g(t),h(t)\rang$$

where $f$, $g$, and $h$ are called the **component functions** of $\mathbf r$.

## Space Curves

A space curve is a shape defined by the parameterization of a vector function $\bold r(t)=\lang f(t),g(t),h(t)\rang$ where $f$, $g$, and $h$ are continuous, real-valued functions:

$$x=f(t)\quad y=g(t)\quad z=h(t)$$

## Derivatives of Vector Functions

Let $\bold r(t)=\lang f(t),g(t),h(t)\rang$ be a vector function.

$$\frac{d\bold r}{dt}=\bold r'(t)=\lim_{h\to 0}\frac{\bold r(t+h)-\bold r(t)}{h}$$

Furthermore, if $f$, $g$, and $h$ are differentiable, then

$$\bold r'(t)=\lang f'(t),g'(t),h'(t)\rang$$

## Integrals of Vector Functions

Let $\bold r(t)=\lang f(t),g(t),h(t)\rang$ be a vector function. Then,

$$\int \bold r(t)\,dt=\left(\int f(t)\,dt\right)\bold i+\left(\int g(t)\,dt\right)\bold j+\left(\int h(t)\,dt\right)\bold k$$

# Multivariable Functions

---

## Multivariable Functions

A **real-valued function $f$ of $n$ variables** that assigns each $n$-tuple inputs $(x_1,x_2,\dots,x_n)\in D$ to a real number denoted $f(x_1,x_2,\dots,x_n)$, where $D\subseteq \R^n$ is the set of all inputs for which $f$ is defined.

$D$ is called the **domain** of $f$, and $\{f(x_1,\dots,x_n):(x_1,\dots,x_n)\in D\}$, the set of all possible outputs of $f$, is called the **range** of $f$.

### Graphs of Two-Variable Functions

Let $f:D\to\R$ be a function of two variables with domain $D\subseteq \R^2$. The **graph** of $f$ is the set of all points $(x,y,z)\in\R^3$ such that $z=f(x,y)$ and $(x,y)\in D$. Specifically, the graph of $f$ is given by

$$\{(x,y,z)\in\R^3:(x,y)\in D~\text{and}~z=f(x,y)\}$$

### Level Curves

Let $f:D\to \R$ be a function of two variables. The **level curve $f(x,y)=k$** denotes the set of all points $(x,y)\in D$ for which $f(x,y)=k$.

## Limit Definition

Let $f:D\to\R$ be a function of $n$ variables with domain $D\subseteq\R^n$. Let $L$ be a real number. Let $\mathbf x=(x_1,x_2,\dots,x_n)$ and $\mathbf a=(a_1,a_2,\dots,a_n)$ be elements of $\R^n$. The **limit of $f(\mathbf x)$ as $\mathbf x$ approaches $\mathbf a$ is $L$**, written $\displaystyle\lim_{\mathbf x\to\mathbf a}f(\mathbf x)=L$, when

$$\forall \varepsilon>0,~\exists \delta>0~~\text{such that}~~0<|\mathbf x-\mathbf a|<\delta \implies |f(\mathbf x)-L|<\varepsilon$$

where $|\mathbf x-\mathbf a|$ refers to the distance between $\mathbf x$ and $\mathbf a$, given as

$$|\mathbf x-\mathbf a|=\sqrt{(x_1-a_1)^2+(x_2-a_2)^2+\dots+(x_n-a_n)^2}$$

If $\displaystyle \forall L\in\R,~\neg \left(\lim_{\mathbf x\to\mathbf a}f(\mathbf x)= L\right)$, then the limit is said to not exist.

## Limit Properties

Let $f$ and $g$ be functions of two variables. Let $\mathbf x,\mathbf a\in\R^2$. Let $k$ be some constant. Assume

$$\lim_{\mathbf x\to \mathbf a} f(\mathbf x)~~\text{and}~~\lim_{\mathbf x\to \mathbf a}g(\mathbf x)$$

exist.

Then,

1. 

$$\lim_{\mathbf x\to \mathbf a} f(\mathbf x)+g(\mathbf x)=\left(\lim_{\mathbf x\to \mathbf a} f(\mathbf x)\right) +  \left(\lim_{\mathbf x\to \mathbf a} g(\mathbf x)\right)$$

2. 

$$\lim_{\mathbf x\to \mathbf a} kf(\mathbf x)=k\left(\lim_{\mathbf x\to \mathbf a} f(\mathbf x)\right)$$

3. 

$$\lim_{\mathbf x\to \mathbf a} f(\mathbf x)\cdot g(\mathbf x)=\left(\lim_{\mathbf x\to \mathbf a} f(\mathbf x)\right)  \left(\lim_{\mathbf x\to \mathbf a} g(\mathbf x)\right)$$

4. 

$$\lim_{\mathbf x\to \mathbf a} \frac{f(\mathbf x)}{g(\mathbf x)}=\frac{\lim_{\mathbf x\to \mathbf a} f(\mathbf x)}{\lim_{\mathbf x\to \mathbf a} g(\mathbf x)}$$

## Showing that a Limit Does Not Exist

Let $f$ be a function of two variables. To show that the limit

$$\lim_{(x,y)\to(a,b)}f(x,y)$$

does not exist, we may compute limits $L_1$ and $L_2$ defined by

$$L_1=\lim_{x\to a}f(x,b)\quad\text{and}\quad L_2=\lim_{y\to b}f(a,y)$$

which can be thought of as “the limits of $f$ along the $x$ and $y$ axes respectively”.

If $L_1\neq L_2$ or if either limits do not exist, then the limit $\displaystyle \lim_{(x,y)\to(a,b)}f(x,y)$ similarly does not exist.

### General Form

More generally general, if two linear “paths” approaching $\mathbf a=(a,b)$ have different limits, then the overall limit does not exist. More specifically, let $\mathbf {p_1}(t)=\mathbf {d_1}t+\mathbf a$ and $\mathbf p_2(t)=\mathbf {d_2}t+\mathbf a$ be vector functions representing two “paths” with direction vectors $\mathbf{d_1},\mathbf{d_2}\in\R^2$. Then, the limit

$$\lim_{\mathbf x\to\mathbf a}f(\mathbf x)$$

does not exist if

$$\lim_{t\to 0}f(\mathbf {p_1}(t))\neq \lim_{t\to 0}f(\mathbf {p_2}(t))$$

or if either limit does not exist.

## Continuity

Let $f$ be a real-valued function of $n$ variables with domain $D\subseteq\R^n$. Then, $f$ is called **continuous at $\mathbf a\in D$** when

$$\lim_{\mathbf x\to\mathbf a}f(\mathbf x)=f(\mathbf a)$$

$f$ is called **continuous** when $f$ is continuous at all points in $D$.

### Rational Function

Let $f:D\to \R$ be a real-valued function of $n$ variables $x_1,x_2,\dots,x_n$ with domain $D\subseteq\R^n$.

Then, $f$ is called a **rational function** if $f$ can be equivalently written in the form

$$f(x_1,x_2,\dots,x_n)=\frac{P(x_1,x_2\dots,x_n)}{Q(x_1,x_2\dots,x_n)}$$

where $P$ and $Q$ denote polynomial functions of the form

$$P(x_1,x_2,\dots,x_n)=\left(a_1\prod_{j=1}^n x_j^{d_{(1,j)}}\right)+\left(a_2\prod_{j=1}^n x_j^{d_{(2,j)}}\right)+\dots+\left(a_k\prod_{j=1}^n x_j^{d_{(k,j)}}\right)$$

where $a_1,a_2,\dots a_k$ are constants and $d_{(i,j)}\in\N$ denotes a power for the $j$th factor of the $i$th term.

### Continuity of Rational Functions

All rational functions are continuous on their domain.

Let $f$ be a rational function of $n$ variables $x_1,x_2,\dots,x_n$ of the form

$$\frac{P(x_1,x_2,\dots,x_n)}{Q(x_1,x_2,\dots,x_n)}$$

where $P$ and $Q$ are polynomial functions.

Then, $f$ has domain $D$ where $D$ is given as

$$D=\{\mathbf x\in\R^n:Q(\mathbf x)\neq 0\}$$

Because rational functions are continuous on their domain,

$$\mathbf a\in D\implies \lim_{\mathbf x\to\mathbf a}f(\mathbf x)=f(\mathbf a)$$

# Partial Derivatives

---

## Definition

Let $f$ be a function of $n$ variables $x_1,x_2,\dots,x_n$. Let $x_i$ be a variable of $f$. Let $a_1,a_2,\dots,a_n\in\R$.

Then, **the partial derivative of $f$ with respect to $x_i$ at $(a_1,a_2,\dots,a_n)$**, written $f_{x_i}(a_1,a_2,\dots,a_n)$ is given by

$$f_{x_i}(a_1,a_2,\dots,a_n)=\lim_{h\to0}\frac{f(a_1,\dots,a_{i-1},a_i+h,a_{i+1},\dots,a_n)-f(a_1,a_2,\dots,a_n)}{h}=\frac{d}{dx_i}g(x)$$

Let

$$g(x)=f(a_1,a_2,\dots,a_{i-1},x,a_{i+1},\dots a_n)$$

## Notation

Let $z=f(x_1,x_2,\dots,x_n)$. Then,

$$f_{x_i}(x_1,x_2,\dots,x_n)\equiv f_{x_i}\equiv\frac{\partial f}{\partial x_i}\equiv\frac{\partial}{\partial x_i}f(x_1,x_2,\dots,x_n)\equiv\frac{\partial z}{\partial x}$$

## Interpretations

Let $f(x,y)$ be a function of two variables, and let $z=f(x,y)$ be the graph of $f$. Let $S$ be the surface defined by the graph of $f$.

Then, $f_x(a,b)$ is the slope of $S$ along the surface trace $x=a$ at $(a,b)$, and $f_y(a,b)$ is the slope of $S$ along the surface trace $y=b$.

## Second Partial Derivatives

Let $f$ be a function of two variables. Then

$$(f_x)_x=f_{xx}=\frac{\partial }{\partial x}\left(\frac{\partial f}{\partial x}\right)=\frac{\partial^2f}{\partial x^2}=\frac{\partial^2z}{\partial x^2} \\$$

$$(f_x)_y=f_{xy}=\frac{\partial }{\partial y}\left(\frac{\partial f}{\partial x}\right)=\frac{\partial^2f}{\partial y\partial x}=\frac{\partial^2z}{\partial y\partial x}$$

$$(f_y)_x=f_{yx}=\frac{\partial }{\partial x}\left(\frac{\partial f}{\partial y}\right)=\frac{\partial^2f}{\partial x\partial y}=\frac{\partial^2z}{\partial x\partial y}$$

$$(f_y)_y=f_{yy}=\frac{\partial }{\partial y}\left(\frac{\partial f}{\partial y}\right)=\frac{\partial^2f}{\partial y^2}=\frac{\partial^2z}{\partial y^2}$$

## Clairaut’s Theorem

Let $f$ be a function of two variables whose second partial derivatives $f_{xy}$ and $f_{yx}$ are continuous near $(a,b)$. Then,

$$f_{xy}(a,b)=f_{yx}(a,b)$$

## Partial Differential Equations

Consider the following equation

$$\frac{\partial^2u}{\partial x^2}+\frac{\partial^2 u}{\partial y^2}=0$$

To show that a function $u(x,y)=e^x\sin y$ is a solution to the above equation, we need to compute the second order partial derivatives $u_{xx}$ and $u_{yy}$

$$\begin{aligned}u_{xx}&=(u_x)_x\\&=\frac{\partial}{\partial x}\left(\frac{\partial }{\partial x} e^x\sin y\right)\\&=\frac{\partial}{\partial x}(e^x\sin y)\\&=e^x\sin y\end{aligned}$$

and

$$\begin{aligned}u_{yy}&=(u_y)_y\\&=\frac{\partial}{\partial y}\left(\frac{\partial }{\partial y} e^x\sin y\right)\\&=\frac{\partial}{\partial y}(e^x\cos y)\\&=-e^x\sin y\end{aligned}$$

Then $u_{xx}+u_{yy}=e^x\sin y-e^x\sin y=0~~\checkmark$.

## Tangent Planes

Let $f$ be a function of two variables with graph $z=f(x,y)$ and corresponding surface $S$. Assume $f$ has continuous first partial derivatives. Let $\mathbf p=(x_0,y_0,z_0)$ be a point on $S$. Then, the **tangent plane to the surface $S$ at point** $\mathbf p$ is defined as the plane containing lines $T_1$ and $T_2$ where $T_1$ and $T_2$ are lines tangent to $S$ at $\mathbf p$ and intersect exactly once at $\mathbf p$.

The equation of such a plane can be quickly derived from finding the lines tangent along the $x$ and $y$ axes at $\mathbf p$. The function $f_x=\partial z/\partial x$ gives the “slope” of the surface along the $x$ axis, and $f_y=\partial z/\partial y$ gives the “slope” along the $y$ axis. Hence we have direction vectors

$$\mathbf{d_1}=\mathbf{e_1}+f_x(\mathbf p)\mathbf{e_3}\quad \mathbf{d_2}=\mathbf{e_2}+f_y(\mathbf p)\mathbf{e_3}$$

and resulting vector form equation with parameters $t$ and $s$

$$\mathbf x=(\mathbf{e_1}+f_x(\mathbf p)\mathbf e_3)t+(\mathbf{e_2}+f_y(\mathbf p)\mathbf e_3)s+\mathbf p$$

where $\mathbf {e_1},\mathbf {e_2},\mathbf {e_3}$ are the standard basis vectors of $\R^3$.

Alternatively, the equation of the plane may be given in standard form as

$$z-z_0=f_x(x_0,y_0)(x-x_0)+f_y(x_0,y_0)(y-y_0)$$

## Determining Differentiability

Let $f$ be a function of two variables. If partial derivatives $f_x$ and $f_y$ exist near $(a,b)$ and are continuous at $(a,b)$, then $f$ is differentiable at $(a,b)$.

## Chain Rule

Let $f$ be a differentiable function of two variables $x$ and $y$ where $z=f(x,y)$ and

$$x=g(t)\quad\text{and}\quad y=h(t)$$

are differentiable functions of $t$. In other words, $f$ may be written in terms of $t$:

$$z=f(g(t),h(t))$$

Then, $z$ is differentiable with respect to $t$ and

$$\frac{dz}{dt}=\frac{\partial f}{\partial x}\frac{dx}{dt}+\frac{\partial f}{\partial y}\frac{dy}{dt}$$

### More General Form

Let $f$ be a differentiable function of two variables $x$ and $y$ where $z=f(x,y)$ and

$$x=g(s,t)\quad\text{and}\quad y=h(s,t)$$

are differentiable functions of $s$ and $t$. Then $z$ is differentiable with respect to both $s$ and $t$

$$\frac{\partial z}{\partial s}=\frac{\partial z}{\partial x}\frac{\partial x}{\partial s}+\frac{\partial z}{\partial y}\frac{\partial y}{\partial s}\quad\text{and}\quad \frac{\partial z}{\partial t}=\frac{\partial z}{\partial x}\frac{\partial x}{\partial t}+\frac{\partial z}{\partial y}\frac{\partial y}{\partial t}$$

### Even More General Form

Let $f$ be a differentiable function of $n$ variables $x_1,x_2,\dots,x_n$ and each variable $x_i$ may be written as a function of $m$ variables $t_1,t_2,\dots,t_m$. Then $f$ is differentiable with respect to $t_1,t_2,\dots,t_m$ and for all $i\in\{1,2,\dots,m\}$

$$\frac{\partial f}{\partial t_i}=\sum_{j=1}^n\frac{\partial f}{\partial x_j}\frac{\partial x_j}{\partial t_i}$$

## Implicit Function Theorem

Let $F$ be a differentiable function in the context of an equation of the form

$$F(x,y)=0$$

that is $y=f(x)$ where $F(x,f(x))=0$, then

$$\frac{dy}{dx}=-\frac{\partial F/\partial x}{\partial F/\partial y}=-\frac{F_x}{F_y}$$

# Gradients

---

## Directional Derivative

Let $f(\bold x)$ be a function of $n$ variables $x_1,x_2,\dots,x_n$. Let $\bold{v}=(v_1,v_2,\dots,v_n)$ be a unit vector.

The **directional derivative of $f$ along $\bold v$**, written $\nabla_{\bold v}f(\bold x)$ or $D_{\bold v}f(\bold x)$ is given as

$$D_{\bold v}f(\bold x)=\lim_{h\to 0}\frac{f(\bold x+ h\bold v) - f(\bold x)}{h}.$$

### Directional Derivatives of Differentiable Functions

> **Theorem 1.**
> 
> 
> Let $f(\bold x)$ be a *differentiable* function of $n$ variables $x_1,x_2,\dots,x_n$. Let $\bold{v}=(v_1,v_2,\dots,v_n)$ be a unit vector. Then,
> 
> $$
> D_{\bold v}f(\bold x)=\frac{\partial f}{\partial x_1}(\bold x)\cdot v_1+\frac{\partial f}{\partial x_2}(\bold x)\cdot v_2+\dots+\frac{\partial f}{\partial x_n}(\bold x)\cdot v_n.
> $$
> 

## Gradient

Let $f(\bold x)$ be a function of $n$ variables $x_1,x_2,\dots,x_n$. The **gradient of** $f$, denoted $\nabla f$ is a vector-valued function given as

$$\nabla f(\bold x)=\left\lang\frac{\partial f}{\partial x_1}(\bold x),\frac{\partial f}{\partial x_2}(\bold x),\dots,\frac{\partial f}{\partial x_n}(\bold x)\right\rang$$

The value of $\nabla f(\bold x)$ is called the **gradient vector of $f$ at $\bold x$**.

### Gradient of Differentiable Functions

> **Theorem 2.**
> 
> 
> Let $f(\bold x)$ be a *differentiable* function of $n$ variables $x_1,x_2,\dots,x_n$.  Let $\bold{v}=(v_1,v_2,\dots,v_n)$ be a unit vector. Then,
> 
> $$
> D_{\bold v}f(\bold x)=\nabla f(\bold x)\cdot \bold v.
> $$
> 

The above theorem states that, for any differentiable function $f$, its directional derivative at $\bold x$ along $\bold v$ is the scalar projection (dot product) of its gradient vector at $\bold x$ onto $\bold v$.

Note that **Theorem 1.** and **Theorem 2.** are directly equivalent.

## Maximum Directional Derivative

Let $f$ be a differentiable function of two or more variables. Let $\bold x$ be a point.

The maximum value of $D_{\bold v}f(\bold x)$ over all unit vectors $\bold v$ is $|\nabla f(\bold x)|$, and the vector $\bold v$ which attains this value is the unit vector which has the same direction as $\nabla f(\bold x)$.

## Tangent Planes

Let $f$ be a differentiable function of two variables, and consider the surface $S$ defined by $z=f(x,y)$. Then, the equation of the plane tangent to $S$ at $(x_0,y_0)$ is given by

$$z=f(x_0,y_0)+f_x(x_0,y_0)(x-x_0)+f_y(x_0,y_0)(y-y_0).$$

Alternatively, given a point $\bold {x_0}$ on $S$, the function of the plane tangent to $S$ at $\bold{x_0}$ can be written as

$$z(\bold x)=f(\bold{x_0})+\nabla f(\bold{x_0})\cdot (\bold x-\bold{x_0}).$$

## Summary: The Difference Between Directional Derivative and Gradient

In short, for any function $f$ of $n$  variables:

- The directional derivative of $f$ in a direction $\bold v$ is a **function** of its position $\bold x$.
- The value of a directional derivative is a **number** which represents a “slope” or “rate-of-change”.

$$D_{\bold v}f(\bold x)\in \R$$

- The gradient of $f$, written $\nabla f$, is a **vector-valued function** and more specifically a **vector field**.
- The value of a gradient at a point $\bold x$, i.e. a **gradient vector**, is a **vector**.

$$\nabla f(\bold x)\in\R^n$$

# Extrema of Functions

---

This section contains definitions mainly in terms of maxima; definitions related to minima follow similarly and may not included be here.

## Critical Point

Let $f:\R^n\to \R$ be a function of $n$ variables. Let $\bold a\in\R^n$ be a point on the domain of $f$. $f$ is said to have a **critical point at $\bold a$** if $\nabla f(\bold a)=\bold 0$ or $\nabla f(\bold a)$ is undefined.

## Local Maximum

Let $f:\R^n\to \R$ be a function of $n$ variables. Let $\bold a\in\R^n$ be a point on the domain of $f$. $f$ is said to have a **local maximum at $\bold a$** if for all points $\bold x$ “near” $\bold a$ have $f(\bold x)\leq f(\bold a)$, that is,

$$\exists\varepsilon~~\text{s.t.}~~\forall \bold x\in\R^n,~|\bold x-\bold a|<\varepsilon\implies f(\bold x)\leq f(\bold a).$$

This definition may be extended to define a **local maximum at $\bold a$ on a set $D$** where $D$ is a subset of the domain of $f$.

## Global Maximum

Let $f:\R^n\to \R$ be a function of $n$ variables. Let $\bold a\in\R^n$ be a point on the domain of $f$. $f$ is said to have a **global maximum at $\bold a$** or an **absolute maximum at $\bold a$** if

$$\forall \bold x\in\R^n,~f(\bold x)\leq f(\bold a).$$

This definition may be extended to define a **global maximum at $\bold a$ on a set $D$** where $D$ is a subset of the domain of $f$.

Global maxima are also, by definition, local maxima.

## Second Derivative Test

Let $f$ be a function whose second partial derivatives are continuous near a *critical point* $\bold a$.

Let

$$D=f_{xx}(\bold a)\cdot f_{yy}(\bold a)-(f_{xy}(\bold a))^2.$$

1. If $D>0$ and $f_{xx}(\bold a)>0$, then $f$ has a local minimum at $\bold a$.
2. If $D>0$ and $f_{xx}(\bold a)<0$, then $f$ has a local maximum at $\bold a$.
3. If $D<0$, then $\bold a$ is said to be a **saddle point of $f$**.

## Extreme Value Theorem

Let $f:\R^n\to \R$ be a function of $n$ variables that is continuous on a *closed*, *bounded* (see Appendix) subset $D\subseteq \R^n$. Then, $f$ has a global maximum at some point $\bold a\in D$, and $f$ has a global minimum at some point $\bold b\in D$.

## Finding Maxima of Functions

Let $f:\R^n\to \R$ be a function of $n$ variables that is continuous on a *closed*, *bounded* subset $D\subseteq \R^n$. The following process may be applied to determine all maxima of $f$ on $D$ as well as classify them as local or global:

1. Find all critical points of $f$ on $D$. We will call this set of critical points $C$.
2. Find the extreme values of $f$ on the boundary points of $D$. We will call this set of boundary points $B$.
3. Find the point $\bold x\in B\cup C$ which attains the largest value of $f(\bold x)$. $f$ has a global maximum at $\bold x$.
4. Find the point $\bold x\in B\cup C$ which attains the smallest value of $f(\bold x)$. $f$ has a global minimum at $\bold x$.
5. All other points in $C$ are local extrema and can be further classified as minima or maxima using the second derivative test (see above).

## Method of Lagrange Multipliers

The method of Lagrange multipliers is a process for finding maximum and minimum values of a multivariable function where such values are subject to some *constraint*.

Let $f:\R^n\to \R$ be a function of $n$ variables. Assume we want to find the maximum value of $f(\bold x)$ over all points $\bold x$ which satisfy the condition that

$$g(\bold x)=k.$$

In this case, $g:\R^n\to \R$ is a fixed constraining function whose gradient is non-zero everywhere on the surface of $g$, and $k$ is a fixed constant. This process assumes that such a maximum point exists.

1. Find all points $\bold x$ satisfying

    $$\nabla f(\bold x)=\lambda \nabla g(\bold x)$$

    and

    $$g(\bold x)=k$$

    for some coefficient $\lambda$ (fixed individually for each choice of $\bold x$). In this context, $\lambda$ is called a **Lagrange multiplier**.

2. Evaluate $f$ at all points $\bold x$ from step (1). The point $\bold x$ corresponding to the largest value of $f(\bold x)$ represents the maximum value.

### Method of Lagrange Multipliers with Two Constraints

Let $g$ and $h$ be constraining functions, where similar to before, we are looking for all points $\bold x$ satisfying both

$$g(\bold x)=k\quad\text{and}\quad h(\bold x)=c.$$

We do this by finding all points satisfying the above as well as the equation

$$\nabla f(\bold x)=\lambda \nabla g(\bold x)+\mu \nabla h(\bold x)$$

where $\lambda$ and $\mu$ are Lagrange multipliers.

# Double Integrals

---

## Double Integrals over Rectangles

Let $R$ be a rectangle, defined as

$$R:=[a,b]\times [c,d]=\{(x,y)\in\R^2:a\leq x\leq b~~\text{and}~~c\leq y\leq d\}$$

for some fixed bounds $a,b,c,d$ where $a<b$ and $c<d$.

Let $f$ be a function of two variables that is defined on $R$.

### Riemann Definition

The following expression expresses the *double integral of $f$ over the rectangle $R$* by extending the Riemann integral definition to functions of two variables:

$$\iint_Rf(x,y)\,dA=\lim_{m,n\to\infty}\sum_{i=1}^m\sum_{j=1}^nf(x_{ij}^*,y_{ij}^*)\cdot \Delta A$$

assuming the limit exists.

The integration variable $d A$ (or $\Delta A$ when expressed in terms of the limit $\displaystyle \lim_{m,n\to\infty}$) represents the area of a given rectangular subsection of $R$. 

### Geometric Interpretation

For some curve defined by the expression $y=f(x)$ for some function $f$, the value of

$$\int_a^b f(x)\,dx$$

expresses the *signed area of the space bounded by the curve $y=f(x)$ and the $x$-axis from $x=a$ to $x=b$*.

Similarly, for some surface defined by the expression $z=f(x,y)$ for some function $f$, the value of

$$\iint_R f(x,y)\,dA$$

expresses the *signed volume of the space bounded by the surface $z=f(x,y)$ and the plane $z=0$ over the rectangle $R$*.

### The Midpoint Rule

The **midpoint rule** is an approximation for the value of $\iint_R f(x,y)\,dA$. For some fixed constants $m,n\in\N$ where the rectangle $R$ is subdivided into $m\cdot n$ rectangles, we have

$$\iint_R f(x,y)\,dA\approx \sum_{i=1}^m\sum_{j=1}^nf(\overline{x}_i,\overline{y}_j)\cdot \Delta A$$

where for each $i$ and $j$, $\overline x_i$ is the midpoint of the interval $[x_{i-1},x_i]$, and $\overline y_j$ is the midpoint of the interval $[y_{j-1},y_j]$.

### Fubini’s Theorem

> **Theorem.**
> 
> 
> Let $R$ be a rectangle, defined as
> 
> $$
> R:=[a,b]\times [c,d]=\{(x,y)\in\R^2:a\leq x\leq b~~\text{and}~~c\leq y\leq d\}
> $$
> 
> for some fixed bounds $a,b,c,d$ where $a<b$ and $c<d$.
> 
> Assume that $f$ is continuous on $R$. Then,
> 
> $$
> \iint_R f(x,y)\,dA=\int_a^b\int_c^d f(x,y)\,dy\,dx=\int_c^d\int_a^b f(x,y)\,dx\,dy.
> $$
> 

### Iterated Integrals

The notation

$$\int\int f(x,y)\,dx\,dy$$

is to be evaluated as

$$\int\left(\int f(x,y)\,dx\right)dy.$$

In general, iterated integrals are expressions of the form

$$\int\dots\int f(x_1,x_2,\dots x_n)\,dx_1\,dx_2\dots dx_n$$

which are to be evaluated starting with the innermost integral.

### Average Value

The average value of $f(x,y)$ over the points in rectangle $R$ is given as

$$\frac{1}{(b-a)\cdot(d-c)}\iint_R f(x,y)\,dA$$

where $a,b,c,d$ are the bounds of $R$, and $(b-a)\cdot(d-c)$ is the area of $R$.

## Double Integrals over General Regions

### Evaluation using Bounding Rectangles

Let $f$ be a function of two variables, and let $D\subseteq\R^2$ be a region. Let $R$ be a rectangular region such that $R$ encloses $D$, that is,

$$\forall (x,y)\in D,~(x,y)\in R.$$

We define the function $F$ as

$$F(x,y)=\begin{cases}f(x,y)&\text{if $(x,y)\in D$}\\0&\text{if $(x,y)\notin D$}\end{cases}$$

Then, assuming that $F$ is integrable over $R$,

$$\iint_D f(x,y)\,dA=\iint_R F(x,y)\,dA$$

### Evaluation using Type I and Type II Regions

A region $D\subseteq \R^2$ is said to be of **type I** if $D$ can be expressed as the area bounded by two continuous functions, that is,

$$D=\{(x,y):a\leq x\leq b~~\text{and}~~g_1(x)\leq y\leq g_2(x)\}$$

for two functions $g_1(x)$ and $g_2(x)$ which are continuous on an interval $[a,b]$.

> **Theorem.**
> 
> 
> Let $f$ be continuous on a type I region $D$ expressed as
> 
> $$
> D=\{(x,y):a\leq x\leq b~~\text{and}~~g_1(x)\leq y\leq g_2(x)\}.
> $$
> 
> Then,
> 
> $$
> \iint_D f(x,y)\,dA=\int_a^b \int_{g_1(x)}^{g_2(x)}f(x,y)\,dy\,dx
> $$
> 

Similarly, a region $D\subseteq \R^2$ is said to be of **type II** if $D$ can be expressed as the area bounded by two continuous functions, that is,

$$D=\{(x,y):a\leq y\leq b~~\text{and}~~g_1(y)\leq x\leq g_2(y)\}$$

for two functions $g_1(y)$ and $g_2(y)$ which are continuous on an interval $[a,b]$.

> **Theorem.**
> 
> 
> Let $f$ be continuous on a type II region $D$ expressed as
> 
> $$
> D=\{(x,y):a\leq y\leq b~~\text{and}~~g_1(y)\leq x\leq g_2(y)\}
> $$
> 
> Then,
> 
> $$
> \iint_D f(x,y)\,dA=\int_a^b \int_{g_1(y)}^{g_2(y)}f(x,y)\,dx\,dy
> $$
> 

### Evaluation using the Sum Property of Double Integrals

Let $D\subseteq\R^2$ be a region. Let $D_1,D_2\subseteq D$ be sub-regions of $D$ such that $D_1\cup D_2=D$ and $D_1$ and $D_2$ are disjoint, except possibly on their boundaries. Then,

$$\iint_D f(x,y)\,d A=\iint_{D_1} f(x,y)\,dA +\iint_{D_2}f(x,y)\,dA.$$

## Double Integrals in Polar Coordinates

### Polar Rectangle

A region $R\subseteq\R^2$ is called a **polar rectangle** if it can be expressed as

$$R=\{(r,\theta):a\leq r\leq b~~\text{and}~~ \alpha \leq \theta\leq \beta\}$$

for some fixed bounds $a,b,\alpha,\beta$ where $a<b$ and $\alpha<\beta$.

### Integrals over Polar Rectangles

Let $f$ be a continuous function over a polar rectangle $R$ with bounds $a,b,\alpha,\beta$. Then,

$$\iint_R f(x,y)\,d A= \int_\alpha^\beta \int_a^b f(r\cos \theta,r\sin \theta)\cdot r\,dr\,d\theta.$$

### Integrals over Polar Regions

Let $D\subseteq\R^2$ be a region expressed by

$$D=\{(r,\theta):\alpha\leq \theta\leq\beta~~\text{and}~~g_1(\theta)\leq r\leq g_2(\theta)\}$$

where $g_1(\theta)$ and $g_2(\theta)$ are continuous on the interval $[\alpha,\beta]$. Then,

$$\iint_D f(x,y)\,d A= \int_\alpha^\beta \int_{g_1(\theta)}^{g_2(\theta)} f(r\cos \theta,r\sin \theta)\cdot r\,dr\,d\theta.$$

## Physical Applications of Double Integrals

### Lamina

A **lamina** is a thin plate representable as a planar region $D\subseteq\R^2$. A lamina is an analogue of a physical object with properties such as *mass* and *density*.

### Lamina Density in Terms of Mass

The **density function of a lamina $D$** is a function $\rho(x,y)$ loosely defined as

$$\rho(x,y)=\lim_{A(R)\to 0}\frac{m(R)}{A(R)}$$

where $R\subseteq D$ is a rectangle enclosing $(x,y)$, $A(R)$ denotes the area of $R$, and $m(R)$ denotes the mass of the portion of the lamina enclosed by $R$.

### Total Lamina Mass in Terms of Density

Let $D$ be a lamina with density function $\rho(x,y)$. Then, the total mass $m$ of $D$ is given as

$$\iint_D \rho(x,y)\,dA.$$

### Center of Mass

Let $D$ be a lamina with density function $\rho(x,y)$ and mass $m$. The center of mass is given by the point $(\overline x,\overline y)$ where

$$\overline x=\frac{1}{m}\iint_D x\cdot\rho(x,y)\,d A\quad \quad\overline y=\frac{1}{m}\iint_D y\cdot\rho(x,y)\,d A.$$

## Double Integrals and Surface Area

Let $S$ be a surface defined by the equation $z=f(x,y)$ for a function $f:\R^2\to\R$ that has continuous partial derivatives.

The surface area of $S$ on the domain $(x,y)\in D$ is given by

$$A=\iint_D\sqrt{1+\left(\frac{\partial z}{\partial x}\right)^2+\left(\frac{\partial z}{\partial y}\right)^2}\,dA.$$

# Triple Integrals

---

- Set up and compute triple integrals using the definition and Fubini's Theorem.
- Understand how the triple integral relates to computing volumes of solids.
- Use triple integrals to solve problems from physics, including finding the centre of mass of a solid.

## Triple Integrals over Boxes

A **box** is three-dimensional analog of a rectangle. A **box $B$ with width $w$, height $h$, and length $l$** centered at $(x_0,y_0,z_0)$ is given as

$$B=\{(x,y,z):|x-x_0|\leq w,~|y-y_0|\leq l,~|z-z_0|\leq h\}$$

Then, consider a box $B$ with dimensions $w\times l\times h$. Let $f:\R^3\to \R$ be a function of three variables $x$, $y$, and $z$.

If $f$ is continuous on $B$, then we may evaluate its triple integral over $B$ as

$$\iiint_Bf(x,y,z)\,dV=\int_{x_0-w}^{x_0+w}\int_{y_0-l}^{y_0+l}\int_{z_0-h}^{z_0+h}f(x,y,z)\,dx\,dy\,dz$$

using Fubini’s theorem extended to three dimensions.

## Cylindrical Coordinates

The **cylindrical coordinate system** consists of points $(r,\theta,z)$ where the corresponding point in Cartesian coordinates $(x,y,z)$ is given as

$$x=r\cos \theta\quad y=r\sin \theta\quad z=z.$$

Then, let $S$ be a solid described by fixed bounds $\alpha$ and $\beta$ on $\theta$, height bounded by functions $h_1(\theta)$ and $h_2(\theta)$, and radius bounded by functions $r_1(x,y)$ and $r_2(x,y)$ in the cylindrical coordinate system, given by

$$S=\{(r,\theta,z):\alpha\leq\theta\leq\beta,~h_1(\theta)\leq z\leq h_2(\theta),~r_1(r\cos\theta,r\sin\theta)\leq r\leq r_2(r\cos\theta,r\sin\theta)\}.$$

Let $f(x,y,z)$ be a function. The triple integral of $f$ over $S$ is given by

$$\iiint_S f(x,y,z)\,dV=\int_{\alpha}^{\beta}\int_{h_1(\theta)}^{h_2(\theta)}\int_{r_1(x,y)}^{r_2(x,y)}f(r\cos \theta,r\sin \theta,z)\cdot r\,dz\,dr\,d\theta$$

## Spherical Coordinates

The **spherical coordinate system** consists of points $(\rho,\theta,\phi)$ where the corresponding point in Cartesian coordinates $(x,y,z)$ is given as

$$x=\rho(\sin\phi)(\cos\theta)\quad y=\rho(\sin\phi)(\sin\theta)\quad z=\rho\cos\phi$$

Then, let $S$ be a solid (a “spherical wedge”) described by fixed bounds on $\rho$, $\theta$, and $\phi$ in the spherical coordinate system, given by

$$S=\{(\rho,\theta,\phi):\rho_1\leq \rho\leq \rho_2,~\alpha\leq\theta\leq\beta,~\phi_1\leq\phi\leq\phi_2\}$$

Let $f(x,y,z)$ be a function. The triple integral of $f$ over $S$ is given by

$$\iiint_S f(x,y,z)\,dV=\int_{\phi_1}^{\phi_2}\int_{\alpha}^{\beta}\int_{\rho_1}^{\rho_2}f(\rho\sin\phi\cos\theta,\rho\sin\phi\sin\theta,\rho\cos\phi)\cdot\rho^2\sin\phi\,d\rho\,d\theta\,d\phi.$$

## Applications

### Volume

Let $S\subseteq \R^3$ be a three-dimensional solid. Then, the volume of $S$ is given as

$$\iiint_S 1\,dV$$

### Center of Mass

Let $S\subseteq\R^3$ be a lamina with density function $\rho(x,y,z)$ and mass $m$. The center of mass is given by the point $(\overline x,\overline y,\overline z)$ where

$$\overline x=\frac{1}{m}\iiint_S x\cdot\rho(x,y,z)\,dV\\\quad\overline y=\frac{1}{m}\iiint_S y\cdot\rho(x,y,z)\,dV\\\overline z=\frac{1}{m}\iiint_S z\cdot\rho(x,y,z)\,dV.$$

# Change of Variables and Transformations

---

## Jacobian Determinant

Let $T$ be a transformation described by a vector-valued function $\bold f:\R^n\to\R^n$ where

$$\bold f(\bold x)=\begin{bmatrix}f_1(\bold x)\\f_2(\bold x)\\\vdots\\f_n(\bold x)\end{bmatrix}$$

Then, the **Jacobian determinant**, or simply the **Jacobian**, of the transformation $T$ is given by

$$\det D\bold f(\bold x)=\det\begin{bmatrix}\nabla f_1\\\nabla f_2\\\vdots\\\nabla f_n\end{bmatrix}= \begin{vmatrix}\dfrac{\partial f_1}{\partial x_1}& \dots&\dfrac{\partial f_1}{\partial x_n}\\\vdots &\ddots&\vdots\\\dfrac{\partial f_n}{\partial x_1}&\dots&\dfrac{\partial f_n}{\partial x_n}\end{vmatrix}$$

where $\bold x=\lang x_1,x_2,\dots x_n\rang$.

### For Two Variables

Let $T$ be a transformation given by $x=g(u,v)$ and $y=h(u,v)$. In other words, $T$ defines a transformation from points $(u,v)$ to points $(x,y)$.

Then, the **Jacobian determinant**, or simply the **Jacobian**, of the transformation $T$ is given by

$$\frac{\partial(x,y)}{\partial(u,v)}=\begin{vmatrix}\dfrac{\partial x}{\partial u}&\dfrac{\partial x}{\partial v}\\\\\dfrac{\partial y}{\partial u}&\dfrac{\partial y}{\partial v}\end{vmatrix}=\frac{\partial x}{\partial u}\frac{\partial y}{\partial v}-\frac{\partial x}{\partial v}\frac{\partial y}{\partial u}$$

## Change of Variables

Let $T$ be a transformation described by a vector-valued function $\bold F:\R^n\to\R^n$ where

$$\bold F(\bold x)=\begin{bmatrix}F_1(\bold x)\\F_2(\bold x)\\\vdots\\F_n(\bold x)\end{bmatrix}$$

Assume that each component function $F_i$ is continuous. Assume that $\bold F$ is injective.

Then, let $R\subseteq \R^n$ be a region, and let $\bold F(R)$ denote the region $R$ transformed by $T$. 

Let $f:\R^n\to\R$ be a function, specifically of the points in $F(R)$.

Then,

$$\int_{\bold F(R)}f(\bold x)\,d\bold x=\int_R f(\bold F(\bold u))\cdot|\det D \bold F(\bold u)|\,d\bold u$$

where $|\det D\bold F(\bold u)|$ denotes the absolute value of the Jacobian of $T$. This rule applies to multiple integration as well.

# Vector Fields

---

## Vector Fields

Let $S\subseteq\R^n$ be a subset of $n$-dimensional Cartesian space. Then, a **vector field on $\R^n$** is a vector-valued function $\bold F:S\to \R^n$.

### Continuity

A vector field $\bold F$ is called **continuous** if each of its component functions is continuous.

## Gradient Vector Field

Let $f:\R^n\to\R$ be a function of $n$ variables. Then, $\nabla f$ is a vector field on $\R^n$ and is called a **gradient vector field**. 

## Conservative Vector Fields

A vector field on $\R^n$ that can be described as the gradient of a scalar function $f:\R^n\to\R$ is called a **conservative vector field**.

The definitions of *gradient vector field* and *conservative vector field* are functionally equivalent [9].

## Line Integrals of Scalar Functions

### Arc Length

Let $f:\R^n\to\R$ be a function of $n$ variables. Let $C\subseteq\R^n$ be a curve that can be parameterized using the vector-valued function $\bold r(t)$ such that

$$C=\{\bold r(t):t\in[a,b]\}$$

for some fixed bounds $a$ and $b$.

Then, the **line integral of $f$ along $C$** is given as

$$\int_{C}f(\bold r)\,d s=\int_a^b f(\bold r(t))\cdot\sqrt{\left(\frac{\partial r_1}{\partial t}\right)^2+\dots+\left(\frac{\partial r_n}{\partial t}\right)^2}\,dt=\int_a^bf(\bold r(t))\,|\bold r'(t)|\,dt$$

where $r_i:\R^n\to\R$ is the function describing the $i$th component of $\bold r$, and $\bold r'(t)$ denotes the vector-valued derivative of $\bold r$ with respect to its parameter.

### With Respect to Coordinates

Let $f(x,y)$ be a function of two variables. Let $C\subseteq\R^2$ be a curve parameterized by the functions $x(t)$ and $y(t)$

Then,

$$\int_Cf(x,y)\,dx=\int_a^bf(x(t),y(t))\,x'(t)\,dt$$

and

$$\int_Cf(x,y)\,dy=\int_a^bf(x(t),y(t))\,y'(t)\,dt$$

## Line Integrals of Vector Fields

Let $\bold F$ be a continuous vector field defined on a smooth curve $C$ paramaterized by the vector-valued function $\bold r(t)$ with bounds $a\leq t\leq b$. Then, the **line integral of $\bold F$ along $C$** is given by

$$\int_C\bold F(\bold r)\cdot d\bold r=\int_a^b\bold F(\bold r(t))\cdot \bold r'(t)\,dt$$

## Fundamental Theorem for Line Integrals

Let $C$ be a smooth curve parameterized by $\bold r$. Let $f:\R^n\to \R$ be a function of two or three variables. Assume $\nabla f$ is continuous on $C$.

Then,

$$\int_C \nabla f(\bold r)\cdot d\mathbf r=f(\bold r(b))-f(\bold r(a))$$

## Independence of Path

A *piecewise-smooth curve* (i.e. a parameterized curve which is differentiable everywhere, except at a finite number of values of its parameter) is also called a **path**.

Let $\mathbf F$ be a continuous vector field with domain $D$. The line integral

$$\int_C \bold F(\bold r)\cdot d\bold r$$

is called **independent of path** or (**path-independent**) if only if

$$\int_{C_1} \bold F(\bold r)\cdot d\bold r=\int_{C_2} \bold F(\bold r)\cdot d\bold r$$

for any two paths $C_1$ and $C_2$ in $D$ which have the same start and end-points.

Furthermore, we have the following theorems:

1. The line integral $\int_C \bold F(\bold r)\cdot d\bold r$ is independent of path if and only if

    $$\oint_C \bold F(\bold r)\cdot d\bold r=0$$

    for all closed paths $C$ over the domain of $\bold F$.

2. The continuous vector field $\bold F$ is conservative if and only if $\bold F$ is path-independent.
3. Let $\bold F(\bold x)=P(\bold x)\bold i+Q(\bold x)\bold j$ for multi-variable functions $P,Q:\R^n\to \R$ over an open, simply-connected region $D$. If $P$ and $Q$ have continuous first-order partial derivatives on $D$, then,

    $$\frac{\partial P}{\partial y}=\frac{\partial Q}{\partial x}~~\text{for all $(x,y)\in D$}$$

    and $\bold F$ is conservative.

## Green’s Theorem

### Curve Orientation

A curve is said to be **closed** when its start and end points are the same.

Let $C$ be a *simple* ($C$ does not intersect itself) closed curve enclosing a region $D$. Then, the **positive orientation** of $C$ is that such that $C$ is given by a parametization $\bold r(t)$ for $a\leq t\leq b$ such that $D$ always exists to the left of the curve when traced from $a$ to $b$.

### Green’s Theorem

Let $C$ be a positively oriented, piecewise-smooth, simple, closed curve in $\R^2$. Let $D$ be the region enclosed by $C$. Then, let $P,Q:\R^2\to\R$ be functions with continuous first-order partial derivatives on $D$, then

$$\int_C P\,dx+Q\,dy=\iint_D \left(\frac{\partial Q}{\partial x}-\frac{\partial P}{\partial y}\right)dA$$

The above line integral may be denoted

$$\oint_C P\,dx+Q\,dy$$

### Finding the Area of a Region

Let $D$ be a region of $\R^2$. Since the area of $D$ is given as $\iint_D 1\,dA$, by Green’s theorem, we may equivalently choose functions $P$ and $Q$ and a curve $C$ enclosing $D$ such that

$$\frac{\partial Q}{\partial x}-\frac{\partial P}{\partial y}=1$$

Then, the area of $D$ is given as

$$\oint_C P\,dx+Q\,dy$$

For instance, we may choose $P(x,y)=0$ and $Q(x,y)=x$, etc.

$$A=\oint_C x\,dy=-\oint_C y\,dx=\frac{1}{2}\oint_C x\,dy-y\,dx$$

## Curl

Let $\bold F=P\bold i+Q\bold j+R\bold k$ be a vector field on $\R^3$, then the **curl** **of** $\bold F$ is given by

$$\text{curl}\,\bold F=\nabla \times \bold F = \begin{vmatrix}\bold i&\bold j&\bold k\\\dfrac{\partial}{\partial x}&\dfrac{\partial}{\partial y}&\dfrac{\partial}{\partial z}\\P&Q&R\end{vmatrix}=\left(\frac{\partial R}{\partial y}-\frac{\partial Q}{\partial z}\right)\bold i+\left(\frac{\partial P}{\partial z}-\frac{\partial R}{\partial x}\right)\bold j+\left(\frac{\partial Q}{\partial x}-\frac{\partial P}{\partial y}\right)\bold k$$

### Curl of a Conservative Vector Field

If $\bold F$ is a conservative vector field, i.e. $\bold F=\nabla f$ for some function $f$, then

$$\text{curl}\,\bold F=\bold 0$$

## Divergence

Let $\bold F=P\bold i+Q\bold j+R\bold k$ be a vector field on $\R^3$, then the **divergence of $\bold F$** is given by

$$\text{div}\,\bold F=\nabla \cdot \bold F=\frac{\partial P}{\partial x}+\frac{\partial Q}{\partial y}+\frac{\partial R}{\partial z}$$

### Divergence of Curl

Let $\bold F=P\bold i+Q\bold j+R\bold k$. If $P$, $Q$, and $R$ have continuous second-order partial derivatives, then

$$\text{div}\,\text{curl}\,\bold F=0$$

## Vector Forms of Green’s Theorem

### First Form

$$\oint_C\bold F\cdot d\bold r=\oint_C \bold F\cdot \bold T\,ds=\iint_D(\text{curl}\,\bold F)\cdot \bold k\,dA$$

where $\bold T(t)=\dfrac{x'(t)}{|\bold r'(t)|}\bold i+\dfrac{y'(t)}{|\bold r'(t)|}\bold j$ and denotes the unit tangent vector of $\bold r$.

### Second Form

$$\oint_C \bold F\cdot \bold n\,ds=\iint_D\text{div}\,\bold F(x,y)\,dA$$

where $\bold n(t)=\dfrac{y'(t)}{|\bold r'(t)|}\bold i-\dfrac{x'(t)}{|\bold r'(t)|}\bold j$ and denotes the unit normal vector of $\bold r$.

# Parametric Surfaces

---

A **parametric surface** is a vector-valued function $\bold r:\R^2\to\R^n$ for which the values of $\bold r(u,v)$ for some points $(u,v)$ on some fixed domain define a surface.

## Tangent Planes

Let $S$ be a parametric surface parameterized by $\bold r(u,v)=x(u,v)\bold i+y(u,v)\bold j+z(u,v)\bold k$.

Then, the vector at $P_0=\bold r(u_0,v_0)$ tangent to the grid curve $C_1=\bold r(u_0,v)$ for a fixed $u_0$ is given as

$$\bold r_v=\frac{\partial x}{\partial v}(u_0,v_0)\bold i + \frac{\partial y}{\partial v}(u_0,v_0)\bold j + \frac{\partial z}{\partial v}(u_0,v_0)\bold k$$

Then, the vector at $P_0$ tangent to the grid curve $C_2=\bold r(u,v_0)$ for a fixed $v_0$ is given as

$$\bold r_u=\frac{\partial x}{\partial u}(u_0,v_0)\bold i + \frac{\partial y}{\partial u}(u_0,v_0)\bold j + \frac{\partial z}{\partial u}(u_0,v_0)\bold k$$

Then, the vector $\bold n = \bold r_u\times\bold r_v$ provides a vector normal to $S$. We therefore have an equation for a tangent plane given as

$$(\bold x - \bold x_0)\cdot \bold n=0$$

## Surface Area

The surface area of a surface $S$ parameterized by $\bold r(u,v)$ over $(u,v)\in D$ is given by

$$A(S)=\iint_D |\bold r_u\times \bold r_v|\,dA$$

## Surface Integrals

Let $S\subseteq\R^3$ be a surface parameterized by $\bold r(u,v)$ over $(u,v)\in D$. Let $f(x,y,z)$ be a scalar function.

Then,

$$\iint_S f(x,y,z)\,dS=\iint_D f(\bold r(u,v)) |\bold r_u\times \bold r_v|\,dA$$

## Surface Orientation

### Definition

Let $S\in\R^3$ be an *orientable* surface. We define a function $\bold n(\bold x)$ which gives the normal vector for a point $\bold x\in S$, and $\bold n$ is continuous over $S$. Then, $S$ is called **oriented.**

All orientable surfaces have two choice of orientations.

### Surfaces Given as a Height Function

For a surface $S$ given as $z=f(x,y)$, the natural orientation of $S$ is given by

$$\bold n=\frac{-\frac{\partial f}{\partial x}\bold i-\frac{\partial f}{\partial y}\bold j+\bold k}{\sqrt{1+\left(\frac{\partial f}{\partial x}\right)^2+\left(\frac{\partial f}{\partial y}\right)^2}}$$

### Parametric Surfaces

If $S$ is parameterized by $\bold r(u,v)$, then,

$$\bold n=\pm\frac{\bold r_u\times \bold r_v}{|\bold r_u\times \bold r_v|}$$

## Surface Integrals of Vector Fields

Let $\bold F$ be a continuous vector field defined on an oriented surface $S$ with normal function $\bold n$. Then,

$$\iint_S\bold F\cdot d\bold S=\iint_D\bold F\cdot (\bold r_u\times \bold r_v)\,dA$$

## Stokes’ Theorem

Let $S$ be an oriented, piecewise-smooth surface bounded by a simple, closed, piecewise-smooth boundary curve $C$ with positive orientation.

Let $\bold F$ be a vector field whose components have continuous partial derivatives on $S$. Then,

$$\oint_C \bold F\cdot d\bold r= \iint_S \text{curl}\,\bold F\cdot dS$$

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/d959e660-2dc6-48a2-9218-b7aeeb31f086/Untitled.png)

# Appendix

---

## Determinants

The **determinant** of a square matrix $M$ is sometimes denoted $\det M$ or $|M|$ and represents a scalar value that relates to certain properties of $M$. For instance, if $M$ is a 2x2 matrix describing a linear transformations, then $\det M$ is the area of the unit square transformed by $M$.

### 2x2 Matrices

The determinant of a 2x2 matrix can be written simply as the difference between the products of its diagonals:

$$\begin{vmatrix}a&b\\c&d\end{vmatrix}=ad-bc$$

## Closed and Bounded Sets

**Notes:**

- Understanding these definitions is not required for MAT235; they are included for completeness.
- More general (e.g. topological) versions of these definitions exist, but they are less relevant in the context of this course and are much harder to understand.
- By these definitions, a set may be simultaneously *open* and *closed* or neither *open* nor *closed*.

### Open

Let $D\subseteq \R^n$ be a subset of Euclidean space. $D$ is called **open** if for all $\bold x\in D$,

$$\exists \varepsilon>0~~\text{s.t.}~~\forall \bold y\in\R^n,~|\bold x-\bold y|<\varepsilon\implies \bold y\in D.$$

### Complement

Let $D\subseteq \R^n$ be a subset of Euclidean space. The **complement of $D$** is the set of all points in $\R^n$ that do not belong to $D$.

### Closed

Let $D\subseteq \R^n$ be a subset of Euclidean space. $D$ is called **closed** if its complement is open.

### Boundedness

Let $D\subseteq \R^n$ be a subset of Euclidean space. $D$ is called **bounded** if there exists a radius $r>0$ such that

$$\forall \bold x,\bold y\in D,~|\bold x-\bold y|< r.$$

## Common Integrals

(The constant term $C$ has been omitted in the equations below)

$$\begin{aligned}    & \int \frac{1}{x}\,dx=\ln x  \\    & \int\frac{1}{x^2}\,dx=-\frac{1}{x} \\    & \int \sqrt{a-x}\,dx = -\frac{2}{3}(a-x)^{3/2} \\    & \int \cos^2(x)\,dx = \frac{1}{2}\left(x+\frac{1}{2}\sin(2x)\right) = \frac{1}{2}\left(x+\sin(x)\cos(x)\right) \\    & \int \sin^2(x)\,dx = \frac{1}{2}\left(x-\frac{1}{2}\sin(2x)\right) = \frac{1}{2}\left(x-\sin(x)\cos(x)\right)\end{aligned}$$
