---
title: "Let's know a bit about projective geometry algebra"
date: 2026-12-13
author: "Hilton Tnunay"
description: "A casual introduction to projective geometric algebra for electrical-engineering students."
summary: "Planes, lines, points, and rigid motions in one algebraic language—with a concrete robotics example."
tags: ["projective geometric algebra", "geometry", "linear algebra", "robotics"]
draft: false
math: true
showToc: true
disableAnchoredHeadings: false
cover:
    image: "/images/posts/projective-geometric-algebra/geometric-primitives.svg"
    alt: "A point, line, plane, and volume shown as geometric primitives"
    hiddenInSingle: true
---

It is been a while since I wrote an non-scientific article. I want to share a topic that I have been learning quite intense recently, which I thought will help people (at least me) formulate problems in computer vision and robotics in a more intuitive way (or more complicated maybe :D).

The topic I want to share in this post is **projective geometric algebra**, or **PGA** for short. The main idea is quite simple: we want an easier way to describe points, lines, planes, and motion without changing tools every few steps.

This post is not a full (read: formal) course. Think of it as a first look at PGA. If you already know vectors, matrices, complex numbers, and basic linear algebra, you have enough background to follow along. We will focus on what PGA is trying to do and why it can be useful in robotics and computer vision.

## 1. Let's start with the why

Imagine that we are making a program that needs to:

1. represent two planes;
2. find their intersection line;
3. intersect that line with a third plane;
4. rotate and translate the result; and
5. test whether a measured point lies on the original plane.

Well, standard linear algebra can do all of this. But, the annoying part is that we may need a different tool for each step: *a linear system* here, *a cross product* there, then a *$4\times4$ transformation matrix*, followed by another formula to check whether a point lies on a plane, etc. It is great if it we do it carefully and succeed. Otherwise, ciao!

In PGA, we ask a different question:

> Can we simply manipulate (in a good term ofc) points, lines, planes, intersections, and motion into one algebra, using operations that still look like the geometry we have in mind?

The answer is yes. It may not look simpler on the first page because we need to learn a few new symbols. The fun part comes later: many separate formulas turn into a small set of reusable operations.

See the pictures below
![Point, line, plane, and oriented volume](/images/posts/projective-geometric-algebra/geometric-primitives.svg)

*These objects differ in how many directions they cover: none for a point, one for a line, two for a plane, and three for a volume.*

Personally, one thing that motivates me to learn PGA is that we can add or multiply two (or more) geometric objects and still get another meaningful geometric object. Let me take a small step back to elementary or high school. We were taught that we cannot add two apples and three lions because they are different objects (or do not have the same unit). But, what if we can combine them while keeping track of each object's type? This is basically what PGA does. It allows us to combine geometric objects while the algebra keeps track of what each object is.

## 2. What do we know so far about geometric objects?

Let's begin with the geometry we already know. In Cartesian geometry, we usually describe an object using coordinates.

A line through a point $\mathbf p$ with direction $\mathbf v$ is

$$
\mathbf x(t)=\mathbf p+t\mathbf v.
$$

![A line described by a point and a direction vector](/images/posts/projective-geometric-algebra/line-parametric.svg)

*The line starts at $\mathbf p$, and changing $t$ moves the point $\mathbf x(t)$ forward or backward along $\mathbf v$.*

Ok, after looking at lines, let's look at planes. A plane is a flat surface that extends infinitely in two directions. Classically, we can describe it using a normal vector and an offset from the origin. A plane with normal $\mathbf n=(a,b,c)^\mathsf T$ is

$$
\mathbf n^\mathsf T\mathbf x+d=0,
$$

or, equivalently,

$$
ax+by+cz+d=0.
$$

![A plane described by its normal vector and offset](/images/posts/projective-geometric-algebra/plane-normal.svg)

*The normal vector $\mathbf n$ is perpendicular to the plane. The value $d$ sets the plane's offset from the origin.*

Now, let's look at volumes. A volume is a region enclosed by surfaces. If three vectors $\mathbf a,\mathbf b,\mathbf c$ form a box-like shape, its signed volume is given by the scalar triple product

$$
V=\mathbf a\cdot(\mathbf b\times\mathbf c)=\det[\mathbf a\;\mathbf b\;\mathbf c].
$$

![A volume formed by three vectors](/images/posts/projective-geometric-algebra/signed-volume.svg)

*The three vectors form a box-like shape. Swapping two vectors changes the sign of $V$, while keeping its size.*

These formulas work very well. But, look at how many tools we have already used: a **line equation**, a **dot product**, a **cross product**, and a **determinant**. They describe related geometric ideas, but the connection is not always clear from the notation.

Projective geometry adds one useful trick: **homogeneous coordinates**, introduced by August Ferdinand Möbius in 1827 via his work *Der barycentrische Calcul* or *The barycentric calculus*. Instead of writing a point only as $(x,y,z)$, we may write

$$
(x,y,z,1)\sim(\lambda x,\lambda y,\lambda z,\lambda),\qquad \lambda\ne0.
$$
Here, $\sim$ means "represents the same point as" by the way. The last number $\lambda$ is called the **homogeneous coordinate**. It is a scale factor that does not change the represented point.multiplying all four numbers by the same nonzero value does not change the point. If the last number $\lambda$ is zero, the coordinates represent a direction, sometimes called a point at infinity. This lets us handle parallel lines without making them a special case. We'll see this later.

## 3. Complex numbers were already doing geometry

If you study electrical engineering (or engineering in general?), you have probably used this notation before:

$$
z=a+bi,\qquad i^2=-1.
$$

We can treat $z$ as two real numbers, but we can also draw it as an arrow in a plane. Two principles: adding complex numbers adds arrows (or we can also say translating something); multiplying them combines a change in size with a rotation. In polar form, we can write

$$
z=r(\cos\theta+i\sin\theta)=re^{i\theta},
$$
where $a=r\cos\theta$ and $b=r\sin\theta$. The number $r$ is the arrow's length, and $\theta$ is its angle from the positive real axis.

Multiplying a complex number by $e^{i\phi}$ rotates the arrow by $\phi$. Here we see that one algebraic operation has a direct geometric meaning.

![Complex multiplication as a planar rotation](/images/posts/projective-geometric-algebra/complex-plane.svg)

*Multiplying by a unit complex number rotates a point. This is why complex numbers are so useful for 2D rotations.*

FYI, this way of seeing complex numbers took time to develop. Caspar Wessel presented a plane-based view in 1797, and Jean-Robert Argand published a similar idea in 1806. Later, Hermann Grassmann worked on an algebra for lines, areas, and higher-dimensional objects. William Kingdon Clifford then joined Grassmann's ideas with a way to measure lengths and angles. That work led to what we now call geometric algebra.

Here is the key connection. In a flat 2D plane, let $\mathbf e_1$ and $\mathbf e_2$ be perpendicular unit vectors.

**Wait, what is a unit vector?** It is simply a vector whose length is $1$. For example,

$$
\mathbf u=\begin{bmatrix}3/5 & 4/5\end{bmatrix}^{\mathsf T},
\qquad
\lVert\mathbf u\rVert=\sqrt{(3/5)^2+(4/5)^2}=1.
$$

So, a unit vector gives us a direction without adding any extra scale.

The usual 2D basis vectors $\mathbf e_1=(1,0)$ and $\mathbf e_2=(0,1)$ are both unit vectors, and they are perpendicular to each other. On the complex plane, $\mathbf e_1$ points along the real axis and represents $1+0i=1$. Meanwhile, $\mathbf e_2$ points along the imaginary axis and represents $0+1i=i$.

When we multiply them, we do not multiply the coordinate vectors. We multiply the complex numbers they represent. For two complex numbers,

$$
\begin{aligned}
z_1z_2
&=(a+bi)(c+di)\cr
&=ac+adi+bci+bdi^2\cr
&=(ac-bd)+(ad+bc)i,
\end{aligned}
$$

where we used $i^2=-1$ in the last step.

For unit vectors $\mathbf e_1$ and $\mathbf e_2$, the calculation is simply

$$
(1+0i)(0+1i)=i.
$$

The more interesting case is multiplying the imaginary direction by itself:

$$
(0+1i)(0+1i)=i^2=-1.
$$

So the complex-number form $z=a+bi$ already tells us what the multiplication means.

In vector form, we can do complex number multiplication with extra caution:

$$
\begin{bmatrix} a \cr b \end{bmatrix} \circledast \begin{bmatrix} c \cr d \end{bmatrix} := \begin{bmatrix} a & -b \cr b & a \end{bmatrix} \begin{bmatrix} c \cr d \end{bmatrix}.
$$

The symbol $\circledast$ is a notation for **complex multiplication in vector form**, not the usual multiplication of two column vectors. We first turn the left vector into the complex-multiplication matrix.

For $\mathbf e_1=(1,0)$ and $\mathbf e_2=(0,1)$,

$$
\begin{aligned} \mathbf e_1\circledast\mathbf e_2 &= \begin{bmatrix} 1 & 0 \cr 0 & 1 \end{bmatrix} \begin{bmatrix} 0 \cr 1 \end{bmatrix} \cr &= \begin{bmatrix} 0 \cr 1 \end{bmatrix} = \mathbf e_2. \end{aligned}
$$

For the imaginary unit multiplied by itself,

$$
\begin{aligned} \mathbf e_2\circledast\mathbf e_2 &= \begin{bmatrix} 0 & -1 \cr 1 & 0 \end{bmatrix} \begin{bmatrix} 0 \cr 1 \end{bmatrix} \cr &= \begin{bmatrix} -1 \cr 0 \end{bmatrix} = -\mathbf e_1. \end{aligned}
$$

If you are familiar with linear algebra, you might recognize that matrix $\begin{bmatrix} 0 & -1 \cr 1 & 0 \end{bmatrix}$ is the standard matrix for a $90^\circ$ rotation. Applying it twice gives a $180^\circ$ rotation, which is another way to see why $i^2=-1$.

More generally, we can write the multiplication of a unit complex number $z_1=\cos\theta+\sin\theta i$ with a vector $z_2=a_2+b_2i$ as

$$
z_3 = z_1\circledast z_2 = (\cos\theta+i\sin\theta)(a_2+b_2i) = ( a_2\cos\theta-b_2\sin\theta)+( a_2\sin\theta+b_2\cos\theta)i,
$$

or in matrix form,

$$
z_3 = z_1\circledast z_2 = \begin{bmatrix} \cos\theta & -\sin\theta \cr \sin\theta & \cos\theta \end{bmatrix} \begin{bmatrix} a_2 \cr b_2 \end{bmatrix}=\begin{bmatrix} a_2 \cos\theta-b_2\sin\theta \cr b_2\cos\theta+a_2\sin\theta \end{bmatrix}.
$$

We can draw the result as a rotated vector. The same multiplication works for any vector, not just the basis vectors. This is why complex numbers are so useful for 2D rotations.

![Complex multiplication rotates $z_2$ into $z_3$](/images/posts/projective-geometric-algebra/complex-product.svg)

*Multiplying $z_2$ by the unit complex number $z_1$ rotates it through the angle $\theta$, giving $z_3=z_1z_2$.*



## 4. The holy grail(s)

Okay, we have talked about ordinary geometry and complex numbers. Now we are ready for the main part: how can we put scalars, directions, planes, volumes, and their operations into one algebra?

Let's do it in five small parts. The notation may look new, but the ideas behind it are still the geometry that we already know (I promise).

### Part I: grades

First, we need the idea of a **grade**. Do not let the name scare you. A grade simply tells us how many independent directions are combined in an object.

Start with three basis vectors $\mathbf e_1,\mathbf e_2,\mathbf e_3$. We can combine them using the wedge symbol $\wedge$:

$$
\begin{aligned}
\text{grade 0:}&\quad \alpha &&\text{scalar},\cr
\text{grade 1:}&\quad \mathbf a &&\text{vector},\cr
\text{grade 2:}&\quad \mathbf a\wedge\mathbf b &&\text{bivector},\cr
\text{grade 3:}&\quad \mathbf a\wedge\mathbf b\wedge\mathbf c &&\text{trivector}.
\end{aligned}
$$

So, grade 0 is an ordinary number. Grade 1 is a vector. Grade 2 combines two directions into an oriented area, and grade 3 combines three directions into an oriented volume.

Wait, why do we keep saying *oriented*? Because the order matters:

$$
\mathbf a\wedge\mathbf b=-\mathbf b\wedge\mathbf a,
\qquad
\mathbf a\wedge\mathbf a=0.
$$

Swapping $\mathbf a$ and $\mathbf b$ flips the sign. If both vectors point in the same direction, there is no area between them, so $\mathbf a\wedge\mathbf a=0$. The same idea applies to a trivector: if its three vectors lie in one plane, they cannot enclose a volume, so the trivector becomes zero.

![Scalar, vector, bivector, and trivector](/images/posts/projective-geometric-algebra/grades.svg)

*A grade tells us how many directions are combined: zero for a scalar, one for a vector, two for a bivector, and three for a trivector.*

We do not always need to keep these grades separate. As in complex number, where we combine a real part and an imaginary part into one object, *why not putting several objects into one object*? In PGA, we can write

$$
M=\alpha+\mathbf a+B+\beta I.
$$

Here, $\alpha$ is the scalar part, $\mathbf a$ is the vector part, $B$ is the bivector part, and $\beta I$ is the trivector part.

We call this mix a **multivector**. The idea is not too far from $a+bi$. A complex number stores a real part and an imaginary part together. A multivector does something similar, but it can store several grades.

There is one small warning here. The grade stays the same, but its geometric meaning depends on the model that we use. In ordinary 3D algebra, a trivector represents a volume. In the **dual 3D PGA model** that we will use below, planes are vectors, lines are bivectors, and points are trivectors. *What? How the hell it can be like that?* It sounds strange at first, but we will write each of them explicitly later.

### Part II: operations

Having geometric objects is not enough, of course. We also want to intersect them, connect them, and move them. PGA gives us a few operations for doing exactly that.

#### The outer product

In the dual model, we can read the outer product $A\wedge B$ as an **intersection**. Intersect two planes and we get a line. Intersect that line with another plane and we get a point:

$$
\text{plane}\wedge\text{plane}=\text{line},
\qquad
\text{line}\wedge\text{plane}=\text{point}.
$$

For example, consider a Cartesian plane

$$
ax+by+cz+d=0
$$

is represented in PGA by

$$
\pi=d\mathbf e_0+a\mathbf e_1+b\mathbf e_2+c\mathbf e_3.
$$

For the three coordinate planes $x=0$, $y=0$, and $z=h$, this gives

$$
\pi_x=\mathbf e_1,\qquad
\pi_y=\mathbf e_2,\qquad
\pi_h=-h\mathbf e_0+\mathbf e_3.
$$

The first two planes meet along the $z$-axis. Their product is a grade-2 element, so it is a line:

$$
L_z=\pi_x\wedge\pi_y
=\mathbf e_1\wedge\mathbf e_2
=\mathbf e_{12}.
$$

Now intersect that line with the horizontal plane $z=h$:

$$
P_h=L_z\wedge\pi_h
=\mathbf e_{12}\wedge(-h\mathbf e_0+\mathbf e_3)
=\mathbf e_{123}+h\mathbf e_{021}.
$$

This grade-3 element represents the point $(0,0,h)$. So the short rule above is not just a slogan: two PGA plane vectors produce a line bivector, and that line bivector combined with a third plane vector produces a point trivector.

#### The join

The join, written $A\vee B$, asks the opposite question: *what is the smallest geometric object that contains both inputs?*

$$
\text{point}\vee\text{point}=\text{line},
\qquad
\text{line}\vee\text{point}=\text{plane}.
$$

For example, two points define a line. A line and a point outside that line define a plane. Some books call the join the **regressive product**, so do not be surprised if you see that name elsewhere.

#### The geometric product

Now, we meet the operation that gives **geometric algebra** its name. For two multivectors $\mathbf a$ and $\mathbf b$, the geometric product is

$$
\mathbf a\mathbf b
=\mathbf a\cdot\mathbf b+\mathbf a\wedge\mathbf b.
$$

See what happened? **One multiplication gives us two familiar pieces**. The **dot-product** part contains length and angle information, while the **wedge-product** part contains the oriented area between the multivectors. In 3D, we can write the dot and wedge products in terms of the geometric product:

$$
\mathbf a\cdot\mathbf b
=\frac{1}{2}(\mathbf a\mathbf b+\mathbf b\mathbf a),
\qquad
\mathbf a\wedge\mathbf b
=\frac{1}{2}(\mathbf a\mathbf b-\mathbf b\mathbf a).
$$

The wedge product is also not limited to 3D. This is useful because the cross product that we usually learn only has its familiar vector form in three dimensions.

*Can this geometric product be used to multiply bivectors, trivectors, or multivectors?* Yes. *Can I multiply vectors with trivectors?* Yes. *Can I multiply bivectors with trivectors?* Yes. So basically, the geometric product can be used to multiply any two multivectors. The geometric product is defined for any multivectors. The result may contain several grades, but the same geometric meaning still applies: the dot-product part measures size and angle, while the wedge-product part measures the oriented area or volume between them.

#### Example: Moving objects

What if we want to move an object? We can write reflections, rotations, translations, and screw motions using the same pattern:

$$
X'=MX\widetilde M.
$$

We call $M$ a **motor**. Motors are multivectors that represent rigid motions. The tilde $\widetilde M$ is the **reverse** of $M$, which is like a conjugate. The sandwich form $MX\widetilde M$ moves the object $X$ using the motion $M$. The same form works for points, lines, and planes.

For example, motor
$$M=\cos\frac{\theta}{2}+\sin\frac{\theta}{2}\mathbf e_{12},$$
or in matrix form
$$M=\begin{bmatrix}\cos\frac{\theta}{2} & -\sin\frac{\theta}{2} \cr \sin\frac{\theta}{2} & \cos\frac{\theta}{2}\end{bmatrix},$$
rotates a point, line, or plane by $\theta$ around the $z$-axis. The same motor can also rotate a line or a plane around the $z$-axis. The same form works for all of them.

If you have seen unit dual quaternions, a motor is closely related to them. To combine two motions, we multiply their motors. The nice part is that the same form can move a point, a line, or a plane. We do not need one transformation rule for each type of object.

![Four examples of meet and join in dual 3D PGA, with blue inputs and orange results](/images/posts/projective-geometric-algebra/operations.svg)

*Blue represents the inputs; orange represents the result. The meet finds their intersection. The join finds the line or plane containing both inputs. Each panel shows a separate example.*

### Part III: the formal definition

Okay, now for the formal bit (a small one, I promise again :D). We have seen the objects and the operations. Let's now write down the rules that define the algebra.

For 3D Euclidean geometry, PGA uses four basis vectors:

$$
\{\mathbf e_0,\mathbf e_1,\mathbf e_2,\mathbf e_3\}
$$

The rules are

$$
\mathbf e_1^2=\mathbf e_2^2=\mathbf e_3^2=1,
\qquad
\mathbf e_0^2=0,
$$

The first three behave like the perpendicular unit directions that we already know. The unusual one is $\mathbf e_0$, whose square is zero. We use $\mathbf e_0$ to keep track of position and translation.

For two different perpendicular basis vectors, changing their order changes the sign:

$$
\mathbf e_i\mathbf e_j=-\mathbf e_j\mathbf e_i,
\qquad i\ne j.
$$

That set of rules defines a Clifford algebra with signature $(3,0,1)$. Wait, what is a Clifford algebra again? It is a mathematical structure that generalizes things such as complex numbers and quaternions. For the dual projective model, you may see it written as $\mathbf P(\mathbb R^*_{3,0,1})$. The notation looks serious, but the main point for us is simpler: because $\mathbf e_0^2=0$, the algebra can handle translations and parallel geometry without adding another separate system. This is the useful part.

Because we have four basis vectors, there are $2^4=16$ possible basis blades. Let us list them:

| Grade | Basis blades | PGA interpretation |
|:---:|---|---|
| 0 | $1$ | scalar |
| 1 | $\mathbf e_0,\mathbf e_1,\mathbf e_2,\mathbf e_3$ | planes |
| 2 | $\mathbf e_{01},\mathbf e_{02},\mathbf e_{03},\mathbf e_{12},\mathbf e_{31},\mathbf e_{23}$ | lines |
| 3 | $\mathbf e_{123},\mathbf e_{032},\mathbf e_{013},\mathbf e_{021}$ | points |
| 4 | $\mathbf e_{0123}$ | pseudoscalar |

Any PGA object can be written as a sum of these blades. Look at the last column. In this dual model, grade 1 represents planes, grade 2 represents lines, and grade 3 represents points. This is the part that felt strange a few paragraphs ago. Now we can see where it comes from.

### Part IV: planes, lines, points, and volumes

Now let's connect the table to equations that we already know. The goal is not to invent new geometry. It is to write familiar geometry in the PGA language. We have talked a little bit earlier about planes, lines, and points. Let's write them in PGA form.

#### A plane

We usually write a Cartesian plane as

$$
ax+by+cz+d=0.
$$

In PGA, we can write the same four coefficients into one vector:

$$
\pi=d\mathbf e_0+a\mathbf e_1+b\mathbf e_2+c\mathbf e_3.
$$

Nothing is lost here. The numbers $(a,b,c)^\mathsf T$ are still the plane's normal vector, and $d$ still sets its offset from the origin. We have only packed the familiar plane equation into the PGA basis.

#### A line

How do we get a line? Easy: intersect two planes.

$$
L=\pi_1\wedge\pi_2.
$$

Since a line comes from two plane vectors, it becomes a grade-2 object, or a bivector. In coordinates, we can write it as

$$
L=v_x\mathbf e_{23}+v_y\mathbf e_{31}+v_z\mathbf e_{12}
+m_x\mathbf e_{01}+m_y\mathbf e_{02}+m_z\mathbf e_{03}.
$$

The first three numbers, $\mathbf v=(v_x,v_y,v_z)$, tell us the line direction. The other three numbers, collected in $\mathbf m$, tell us where the line sits relative to the origin. Together, $(\mathbf v,\mathbf m)$ are called **Plücker coordinates**. For the line to be valid, they must satisfy $\mathbf v\cdot\mathbf m=0$. 

FYI, Plücker coordinates are a classical way to describe lines in 3D. In PGA, they appear naturally as the coefficients of a bivector. I have been very interested in Plücker coordinates since I first learned about them in a robotics course. They are very useful for describing lines, but they can be a bit tricky to work with. PGA makes them more intuitive by connecting them to planes and points.

#### A point

What about a point? In this dual PGA model, a point $(x,y,z)$ becomes a grade-3 object:

$$
P=\mathbf e_{123}
+x\mathbf e_{032}
+y\mathbf e_{013}
+z\mathbf e_{021}.
$$

Now let's test whether this point lies on a plane. Their outer product gives

$$
\begin{aligned}
\pi\wedge P
&=(d\mathbf e_0+a\mathbf e_1+b\mathbf e_2+c\mathbf e_3)\wedge(\mathbf e_{123}+x\mathbf e_{032}+y\mathbf e_{013}+z\mathbf e_{021})\cr
&=d\mathbf e_{0123}+ax\mathbf e_{0123}+by\mathbf e_{0123}+cz\mathbf e_{0123}\cr
&=(ax+by+cz+d)\mathbf e_{0123}.
\end{aligned}
$$

Look at the part inside the brackets. It is our old plane equation again. Therefore, $P$ lies on $\pi$ exactly when

$$
\pi\wedge P=0.
$$

Nice, right? We can check the point-plane relation directly, without first extracting the coordinates and sending them to a different formula. I hope you get what I meant earlier :D

#### What about volume?

Wait, if a grade-3 object is a point here, where did the volume go?

In ordinary 3D algebra, $\mathbf a\wedge\mathbf b\wedge\mathbf c$ represents a signed volume. In PGA, we use a four-dimensional homogeneous algebra, so its highest-grade element is instead

$$
I=\mathbf e_{0123}.
$$

We can still calculate volumes using determinants and joins. We only need to remember which model we are using: a grade-3 element in this dual PGA model represents a **point**, not a solid object. So, grade and physical dimension do not always mean the same thing.

### Part V: quick example

Let's see how this works in practice.

Start with the two coordinate planes $x=0$ and $y=0$:

$$
\pi_x=\mathbf e_1 \quad (x=0),
\qquad
\pi_y=\mathbf e_2 \quad (y=0).
$$

Their intersection is, of course, the $z$-axis:

$$
L_z=\pi_x\wedge\pi_y=\mathbf e_{12}.
$$

Now add the horizontal plane $z=h$:

$$
\pi_h=-h\mathbf e_0+\mathbf e_3 \quad (z=h).
$$

Intersecting the $z$-axis with that plane gives

$$
\begin{aligned}
P_h
&=L_z\wedge\pi_h\cr
&=\mathbf e_{12}\wedge(-h\mathbf e_0+\mathbf e_3)\cr
&=\mathbf e_{123}+h\mathbf e_{021},
\end{aligned}
$$

The result is exactly the PGA form of the point $(0,0,h)$. We started with three familiar plane equations and reached their common point using the same outer-product operation twice. This is the kind of calculation that PGA is trying to make easier to read.

We can also go in the other direction. Given two points $P$ and $Q$, their join

$$
L=P\vee Q
$$

is the line through them. Add a third point $R$ that is not already on that line, and

$$
\pi=P\vee Q\vee R
$$

then we get the plane through all three points.

Of course, a computer still stores numbers and does arithmetic. PGA does not change that. What changes is how we organise the calculation: the equations can follow the geometry more closely, instead of switching formulas every time the object changes.

## 5. Application in robotics

As I am a researcher in robotics, let me show you how PGA can be applied in robotics. 

Imagine that a robot needs to move a rigid object. The robot wants to rotate the object around the $z$-axis and translate it to a new position.

In the usual matrix notation, we might write

$$
\mathbf x'=R_z(\theta)\mathbf x+\mathbf t,
$$

where $R_z(\theta)$ is a rotation matrix and $\mathbf t=(t_x,t_y,t_z)^\mathsf T$ is a translation vector. This works well, but rotation and translation appear as two separate operations.

In PGA, we can combine them into one **motor**. Using the same rotation convention as before, the rotor for a rotation of $\theta$ around the $z$-axis is

$$
R=\cos\frac{\theta}{2}+\sin\frac{\theta}{2}\mathbf e_{12}.
$$
*Wait, what is $e_{12}$?* It is the bivector that represents the $z$-axis. The rotor $R$ rotates an object around that axis by $\theta$. The half-angle $\theta/2$ comes from the sandwich operation $RX\widetilde R$, which rotates the object $X$ by $\theta$. What if we want to rotate around a different axis? We can use a different bivector. For example, $\mathbf e_{23}$ represents the $x$-axis, and $\mathbf e_{31}$ represents the $y$-axis.

The translator for a translation $\mathbf t$ is

$$
T=1-\frac{1}{2}
\left(t_x\mathbf e_{01}+t_y\mathbf e_{02}+t_z\mathbf e_{03}\right).
$$

*What is $\mathbf e_{01}$?* It is the bivector that represents the $x$-axis. Why not use $\mathbf e_{23}$ as in rotation? Because in translation, we are dealing with the origin and the direction of the translation, not the orientation of the object being translated.

The translator $T$ translates an object by $\mathbf t$. The factor of $1/2$ comes from the sandwich operation $TX\widetilde T$, which translates the object $X$ by $\mathbf t$. If we want to translate along a different axis, we can use a different bivector. For example, $\mathbf e_{02}$ represents the $y$-axis, and $\mathbf e_{03}$ represents the $z$-axis.

The motor is the product

$$
M=TR.
$$

Why $TR$? The rightmost operation acts first. So $R$ rotates the object, and $T$ translates the rotated object. If we reverse the order, we generally get a different motion.

Now take any PGA object $X$: a point, a line, or a plane. We move it using the same sandwich operation:

$$
X'=MX\widetilde M.
$$

The tilde means that we take the reverse of the motor. The important idea is that we do not need a separate formula for each type of object. The same $M$ moves all of them.

Let's use numbers. Suppose the robot rotates an object by $90^\circ$ around the $z$-axis and then translates it by

$$
\mathbf t=(2,1,0).
$$

Then

$$
R=\frac{\sqrt2}{2}+\frac{\sqrt2}{2}\mathbf e_{12},
\qquad
T=1-\mathbf e_{01}-\frac12\mathbf e_{02},
$$

and the combined motion is $M=TR$. A point initially at $(1,0,0)$ first becomes $(0,1,0)$ after the rotation. The translation then gives

$$
(0,1,0)+(2,1,0)=(2,2,0).
$$

So, in ordinary coordinates, we would say that the point moved from $(1,0,0)$ to $(2,2,0)$. In PGA, we use one motor to describe the same motion. If the object is represented by many points, lines, or planes, the same motor moves all of them together, so their relative positions are preserved.

*How if we want to rotate and translate a plane?* The same motor $M$ works. For example, consider the plane $z=0$, which is represented in PGA by

$$
\pi_0=\mathbf e_3.
$$

Then, the rotated plane can be computed as

$$
\pi' = M\pi_0\widetilde M.
$$ 

As an example, if we rotate the plane $z=0$ by $90^\circ$ around the $z$-axis and then translate it by $\mathbf t=(2,1,0)$, we can compute the new plane $\pi'$ using the same motor $M$. The result will be a new plane that has been rotated and translated accordingly.

I know this is a lot of new notation and ideas. I will talk one by one about the details in the future posts. For now, I hope you can see the main idea: PGA gives us a unified way to describe geometry and motion. We can represent points, lines, and planes in one algebra, and we can manipulate them using motors that combine rotation and translation.

## 6. What have we learned?

Great, that was quite a lot of new notation. Let's summarise the main ideas:

1. Homogeneous coordinates help us handle parallel geometry without extra special cases.
2. Scalars, vectors, bivectors, trivectors, and the pseudoscalar are grades of one algebra.
3. The wedge product and join let us intersect and connect geometric objects.
4. The geometric product combines measurement with direction and orientation.
5. In dual 3D PGA, planes, lines, and points are represented by grades 1, 2, and 3.
6. Motors move different geometric objects using the same sandwich operation.
7. A motor can combine rotation and translation in one operation.

PGA does not replace linear algebra. PGA is built from linear algebra. We still store coefficients, multiply numbers, and solve equations.

The difference is in how we talk about the geometry. A plane can meet another plane to make a line. A line can meet a plane to make a point. A motor can move all of them using the same form.

Should you have questions, comments, or suggestions, please feel free to reach out to me. I would love to hear your thoughts and experiences with PGA.

## References and further reading

1. Leo Dorst, Daniel Fontijne, and Stephen Mann, *[Geometric Algebra for Computer Science: An Object-Oriented Approach to Geometry](https://shop.elsevier.com/books/geometric-algebra-for-computer-science/dorst/978-0-12-369465-2)*, Morgan Kaufmann, revised edition, 2009. A broad and computational introduction to geometric algebra.
2. Eric Lengyel, *[Projective Geometric Algebra Illuminated](https://projectivegeometricalgebra.org/)*, Terathon Software, 2024. A detailed treatment of practical PGA that assumes basic linear algebra.
3. David Hestenes, *[New Foundations for Classical Mechanics](https://link.springer.com/book/10.1007/0-306-47122-1)*, 2nd edition, Springer, 1999. A classic account of geometric algebra as a language for mechanics.
4. Pertti Lounesto, *Clifford Algebras and Spinors*, 2nd edition, Cambridge University Press, 2001. A mathematical treatment with historical context.
5. Richard Hartley and Andrew Zisserman, *[Multiple View Geometry in Computer Vision](https://www.cambridge.org/highereducation/books/multiple-view-geometry-in-computer-vision/0B6F289C78B2B23F596CAA76D3D43F7A)*, 2nd edition, Cambridge University Press, 2004. The standard reference for projective geometry in computer vision.
6. Kenichi Kanatani, *[Understanding Geometric Algebra: Hamilton, Grassmann, and Clifford for Computer Vision and Graphics](https://www.routledge.com/Understanding-Geometric-Algebra-Hamilton-Grassmann-and-Clifford-for-Computer/Kanatani/p/book/9780367575823)*, CRC Press, 2015. Connects the historical development to computer-vision and graphics problems.

