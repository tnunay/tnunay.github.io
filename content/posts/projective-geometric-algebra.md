---
title: "Let's know a bit about projective geometry algebra"
date: 2026-12-13
author: "Hilton Tnunay"
description: "A casual introduction to projective geometric algebra for electrical-engineering students."
summary: "Planes, lines, points, and rigid motions in one algebraic language—and a short look at why it is useful in computer vision."
tags: ["projective geometric algebra", "geometry", "linear algebra", "computer vision"]
draft: true
math: true
showToc: true
disableAnchoredHeadings: false
cover:
    image: "/images/posts/projective-geometric-algebra/geometric-primitives.svg"
    alt: "A point, line, plane, and volume shown as geometric primitives"
    hiddenInSingle: true
---

The topic in I want to share in this article is **projective geometric algebra**, or **PGA** for short. The main idea is quite simple: we want an easier way to describe points, lines, planes, and motion without changing tools every few steps.

This article is not a full (read: formal) course. Think of it as a first look at PGA. If you already know vectors, matrices, complex numbers, and basic linear algebra, you have enough background to follow along. We will focus on what PGA is trying to do and why it can be useful in robotics and computer vision.

## 1. Let's start with why

Imagine that we are making a program that needs to:

1. represent two planes;
2. find their intersection line;
3. intersect that line with a third plane;
4. rotate and translate the result; and
5. test whether a measured point lies on the original plane.

Well, standard linear algebra can do all of this. The annoying part is that we may need a different tool for each step: a linear system here, a cross product there, then a $4\times4$ transformation matrix, followed by another formula to check whether a point lies on a plane, etc. It is great if it succeeds. If it is not, ciao! :D

PGA asks a different question:

> Can we simply manipulate (in a good term ofc) points, lines, planes, intersections, and motion into one algebra, using operations that still look like the geometry we have in mind?

The answer is yes. It may not look simpler on the first page because we need to learn a few new symbols. The fun part comes later: many separate formulas turn into a small set of reusable operations.

See the pictures below
![Point, line, plane, and oriented volume](/images/posts/projective-geometric-algebra/geometric-primitives.svg)

*These objects differ in how many directions they cover: none for a point, one for a line, two for a plane, and three for a volume.*

## 2. What do we know so far about geometric objects?

Let's begin with the geometry we already know. In Cartesian geometry, we usually describe an object using coordinates.

A line through a point $\mathbf p$ with direction $\mathbf v$ is

$$
\mathbf x(t)=\mathbf p+t\mathbf v.
$$

![A line described by a point and a direction vector](/images/posts/projective-geometric-algebra/line-parametric.svg)

*Starting at $\mathbf p$, changing $t$ moves the point $\mathbf x(t)$ forward or backward along $\mathbf v$.*

A plane with normal $\mathbf n=(a,b,c)^\mathsf T$ is

$$
\mathbf n^\mathsf T\mathbf x+d=0,
$$

or, equivalently,

$$
ax+by+cz+d=0.
$$

![A plane described by its normal vector and offset](/images/posts/projective-geometric-algebra/plane-normal.svg)

*The normal vector $\mathbf n$ is perpendicular to the plane. The value $d$ sets the plane's offset from the origin.*

A volume is a region enclosed by surfaces. If three vectors $\mathbf a,\mathbf b,\mathbf c$ form a box-like shape, its signed volume is given by the scalar triple product

$$
V=\mathbf a\cdot(\mathbf b\times\mathbf c)=\det[\mathbf a\;\mathbf b\;\mathbf c].
$$

![A volume formed by three vectors](/images/posts/projective-geometric-algebra/signed-volume.svg)

*The three vectors form a box-like shape. Swapping two vectors changes the sign of $V$, while keeping its size.*

These formulas work very well. But, look at how many tools we have already used: a **line equation**, a **dot product**, a **cross product**, and a **determinant**. They describe related geometric ideas, but the connection is not always clear from the notation.

Projective geometry adds one useful trick: **homogeneous coordinates**. Instead of writing a point only as $(x,y,z)$, we write

$$
(x,y,z,1)\sim(\lambda x,\lambda y,\lambda z,\lambda),\qquad \lambda\ne0.
$$

See this: multiplying all four numbers by the same nonzero value does not change the point. If the last number $\lambda$ is zero, the coordinates represent a direction, sometimes called a point at infinity. This lets us handle parallel lines without making them a special case. We'll see this later.

## 3. Complex numbers were already doing geometry

If you study electrical engineering, you have probably used this everywhere

$$
z=a+bi,\qquad i^2=-1.
$$

We can treat $z$ as two real numbers, but we can also draw it as an arrow in a plane. Two principles: adding complex numbers adds arrows; multiplying them combines a change in size with a rotation:

$$
z=r(\cos\theta+i\sin\theta)=re^{i\theta}.
$$

Multiplying by $e^{i\phi}$ rotates the arrow by $\phi$. Here we see that one algebraic operation has a direct geometric meaning.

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

So a unit vector gives us a direction without adding any extra scale.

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

For $\mathbf e_1$ and $\mathbf e_2$, the calculation is simply

$$
(1+0i)(0+1i)=i.
$$

The more interesting case is multiplying the imaginary direction by itself:

$$
(0+1i)(0+1i)=i^2=-1.
$$

So the complex-number form $z=a+bi$ already tells us what the multiplication means.

In vector form, we can do unit multiplication with extra caution:

$$
\begin{bmatrix} a \cr b \end{bmatrix} \circledast \begin{bmatrix} c \cr d \end{bmatrix} := \begin{bmatrix} a & -b \cr b & a \end{bmatrix} \begin{bmatrix} c \cr d \end{bmatrix}.
$$

The symbol $\circledast$ is a reminder that this is **complex multiplication in vector form**, not the usual multiplication of two column vectors. We first turn the left vector into the complex-multiplication matrix.

For $\mathbf e_1=(1,0)$ and $\mathbf e_2=(0,1)$,

$$
\begin{aligned} \mathbf e_1\circledast\mathbf e_2 &= \begin{bmatrix} 1 & 0 \cr 0 & 1 \end{bmatrix} \begin{bmatrix} 0 \cr 1 \end{bmatrix} \cr &= \begin{bmatrix} 0 \cr 1 \end{bmatrix} = \mathbf e_2. \end{aligned}
$$

For the imaginary unit multiplied by itself,

$$
\begin{aligned} \mathbf e_2\circledast\mathbf e_2 &= \begin{bmatrix} 0 & -1 \cr 1 & 0 \end{bmatrix} \begin{bmatrix} 0 \cr 1 \end{bmatrix} \cr &= \begin{bmatrix} -1 \cr 0 \end{bmatrix} = -\mathbf e_1. \end{aligned}
$$

The second matrix is also the familiar $90^\circ$ rotation matrix. Applying it twice gives a $180^\circ$ rotation, which is another way to see why $i^2=-1$.

## 4. The holy grail

We now have enough background to build the main idea. We will do it in five small parts.

### Part I: grades

Start with three independent basis vectors $\mathbf e_1,\mathbf e_2,\mathbf e_3$. The wedge product combines them into objects of different grades:

$$
\begin{aligned}
\text{grade 0:}&\quad \alpha &&\text{scalar},\cr
\text{grade 1:}&\quad \mathbf a &&\text{vector},\cr
\text{grade 2:}&\quad \mathbf a\wedge\mathbf b &&\text{bivector},\cr
\text{grade 3:}&\quad \mathbf a\wedge\mathbf b\wedge\mathbf c &&\text{trivector}.
\end{aligned}
$$

Changing the order changes the sign:

$$
\mathbf a\wedge\mathbf b=-\mathbf b\wedge\mathbf a,
\qquad
\mathbf a\wedge\mathbf a=0.
$$

So $\mathbf a\wedge\mathbf b$ represents an area with an orientation. It becomes zero when the vectors are parallel. A trivector represents a signed volume, and it becomes zero when its three vectors lie in the same plane.

![Scalar, vector, bivector, and trivector](/images/posts/projective-geometric-algebra/grades.svg)

*Grades tell us how many directions are combined. A bivector directly represents a plane element with an orientation.*

A general element can contain several grades at once:

$$
M=\alpha+\mathbf a+B+\beta I,
$$

where $\alpha$ is the scalar part, $\mathbf a$ the vector part, $B$ the bivector part, and $\beta I$ the trivector part.

This mix is called a **multivector**. It is similar to $a+bi$: a complex number combines two parts, while a multivector can combine several grades.

There is one thing to watch out for. A grade can mean different geometric objects in different models. In ordinary 3D algebra, we think of a trivector as a volume. In the **dual 3D PGA model** below, planes are vectors, lines are bivectors, and points are trivectors. The grade does not change; only the way we use it changes.

### Part II: operations

PGA becomes useful when we start doing things with these objects.

#### The outer product

In the dual model, the outer product $A\wedge B$ finds an intersection. Two planes give a line. A line and a plane give a point.

$$
\text{plane}\wedge\text{plane}=\text{line},
\qquad
\text{line}\wedge\text{plane}=\text{point}.
$$

#### The join

The join, written $A\vee B$, goes the other way. It finds the smallest object that contains both inputs:

$$
\text{point}\vee\text{point}=\text{line},
\qquad
\text{line}\vee\text{point}=\text{plane}.
$$

Some books call this the regressive product.

#### The geometric product

For vectors $\mathbf a$ and $\mathbf b$, the geometric product is

$$
\mathbf a\mathbf b
=\mathbf a\cdot\mathbf b+\mathbf a\wedge\mathbf b.
$$

The dot-product part tells us about lengths and angles. The wedge-product part tells us about the plane formed by the two vectors:

$$
\mathbf a\cdot\mathbf b
=\frac{1}{2}(\mathbf a\mathbf b+\mathbf b\mathbf a),
\qquad
\mathbf a\wedge\mathbf b
=\frac{1}{2}(\mathbf a\mathbf b-\mathbf b\mathbf a).
$$

Unlike the cross product, the wedge product also works outside 3D.

#### Moving objects

We can apply reflections, rotations, translations, and screw motions using the same pattern:

$$
X'=MX\widetilde M.
$$

$M$ is called a **motor**. It is closely related to a unit dual quaternion. To combine several motions, we multiply their motors. This is handy in robotics because the same form works for points, lines, and planes.

![Meet, join, and rigid transformation operations](/images/posts/projective-geometric-algebra/operations.svg)

*The meet takes us from planes to lines to points. The join goes the other way. A motor can move any of these objects using the same formula.*

### Part III: the formal definition

Now we can write down the algebra for 3D Euclidean geometry. We use four basis vectors:

$$
\{\mathbf e_0,\mathbf e_1,\mathbf e_2,\mathbf e_3\}
$$

with

$$
\mathbf e_1^2=\mathbf e_2^2=\mathbf e_3^2=1,
\qquad
\mathbf e_0^2=0,
$$

For two different perpendicular basis vectors, changing their order changes the sign:

$$
\mathbf e_i\mathbf e_j=-\mathbf e_j\mathbf e_i,
\qquad i\ne j.
$$

This is a Clifford algebra with signature $(3,0,1)$. For the dual projective model, it is often written $\mathbf P(\mathbb R^*_{3,0,1})$. The special basis vector $\mathbf e_0$, whose square is zero, lets us include translations and parallel lines in the same algebra.

There are $2^4=16$ basis blades:

| Grade | Basis blades | PGA interpretation |
|:---:|---|---|
| 0 | $1$ | scalar |
| 1 | $\mathbf e_0,\mathbf e_1,\mathbf e_2,\mathbf e_3$ | planes |
| 2 | $\mathbf e_{01},\mathbf e_{02},\mathbf e_{03},\mathbf e_{12},\mathbf e_{31},\mathbf e_{23}$ | lines |
| 3 | $\mathbf e_{123},\mathbf e_{032},\mathbf e_{013},\mathbf e_{021}$ | points |
| 4 | $\mathbf e_{0123}$ | pseudoscalar |

Any PGA value can be a sum of these blades. In short, PGA is a graded linear space with a geometric product that also knows how to measure lengths and angles.

### Part IV: planes, lines, points, and volumes

#### A plane

The Cartesian plane

$$
ax+by+cz+d=0
$$

becomes the PGA vector

$$
\pi=d\mathbf e_0+a\mathbf e_1+b\mathbf e_2+c\mathbf e_3.
$$

The first three numbers give the usual normal vector $(a,b,c)^\mathsf T$, and $d$ tells us how far the plane is shifted.

#### A line

To get a line, we can intersect two planes:

$$
L=\pi_1\wedge\pi_2.
$$

In coordinates, a general line is a bivector

$$
L=v_x\mathbf e_{23}+v_y\mathbf e_{31}+v_z\mathbf e_{12}
+m_x\mathbf e_{01}+m_y\mathbf e_{02}+m_z\mathbf e_{03}.
$$

$\mathbf v=(v_x,v_y,v_z)$ gives the line direction, and $\mathbf m$ tells us where the line sits relative to the origin. Together they are called Plücker coordinates. For a valid line, $\mathbf v\cdot\mathbf m=0$.

#### A point

The point $(x,y,z)$ becomes the trivector

$$
P=\mathbf e_{123}
+x\mathbf e_{032}
+y\mathbf e_{013}
+z\mathbf e_{021}.
$$

The outer product between a plane and a point gives

$$
\pi\wedge P=(ax+by+cz+d)\,\mathbf e_{0123}.
$$

So $P$ lies on $\pi$ exactly when

$$
\pi\wedge P=0.
$$

In other words, we can check whether a point lies on a plane without taking the objects apart first.

#### What about volume?

In ordinary 3D algebra, $\mathbf a\wedge\mathbf b\wedge\mathbf c$ represents a signed volume. In 3D PGA, however, we use a four-dimensional homogeneous algebra. Its highest-grade element is

$$
I=\mathbf e_{0123}.
$$

We can still calculate volumes using determinants and joins. Just remember that a grade-3 element in this PGA model represents a **point**, not a solid object. Grade and physical dimension are not always the same thing.

### Part V: a small example

Let's start with two coordinate planes:

$$
\pi_x=\mathbf e_1 \quad (x=0),
\qquad
\pi_y=\mathbf e_2 \quad (y=0).
$$

Their intersection is the $z$-axis:

$$
L_z=\pi_x\wedge\pi_y=\mathbf e_{12}.
$$

Now add a horizontal plane:

$$
\pi_h=-h\mathbf e_0+\mathbf e_3 \quad (z=h).
$$

The intersection point is

$$
\begin{aligned}
P_h
&=L_z\wedge\pi_h\cr
&=\mathbf e_{12}\wedge(-h\mathbf e_0+\mathbf e_3)\cr
&=\mathbf e_{123}+h\mathbf e_{021},
\end{aligned}
$$

This is the PGA form of the point $(0,0,h)$.

We can also build objects in the other direction. Given two points $P$ and $Q$, their join

$$
L=P\vee Q
$$

is the line through them. Add a third point $R$ that is not on the same line, and

$$
\pi=P\vee Q\vee R
$$

gives us their plane.

The equations stay short because the algebra keeps track of the object type and its orientation. A computer still stores numbers and does arithmetic, of course, but the code can follow the geometry more closely.

## 5. A quick look at PGA in computer vision

A pinhole camera is a natural fit for projective geometry. A 3D point, the camera centre, and the point we see in the image all lie on the same ray. Let

- $C$ be the camera centre;
- $X$ be a world point; and
- $\pi_{\mathrm{img}}$ be the image plane.

First, join $C$ and $X$ to make the viewing ray:

$$
L=C\vee X.
$$

Then intersect that ray with the image plane:

$$
x=L\wedge\pi_{\mathrm{img}}.
$$

![Pinhole projection expressed as a join and a meet](/images/posts/projective-geometric-algebra/camera-projection.svg)

*Camera projection becomes two steps: join the camera centre to the 3D point, then intersect the ray with the image plane.*

In a standard computer-vision course, we usually write the same idea with a camera matrix:

$$
\lambda\mathbf x=K[R\mid\mathbf t]\mathbf X.
$$

The matrix form is still very useful, especially when we estimate values from data. PGA does not remove calibration errors, sensor noise, or optimization. What it gives us is one way to describe the geometry around those calculations: rays, image planes, 3D lines, camera motion, and intersections.

For example, if we write a camera motion as a motor $M$, the same operation

$$
X'=MX\widetilde M
$$

can move a landmark point, a detected 3D line, or a reference plane. This can make life easier when a robot works with several types of geometric features at once.

## 6. What have we learned?

Let's recap:

1. Homogeneous coordinates help us handle parallel geometry without extra special cases.
2. Scalars, vectors, bivectors, trivectors, and the pseudoscalar are grades of one algebra.
3. The wedge product and join let us intersect and connect geometric objects.
4. The geometric product combines measurement with direction and orientation.
5. In dual 3D PGA, planes, lines, and points are represented by grades 1, 2, and 3.
6. Motors move different geometric objects using the same sandwich operation.
7. Camera projection can be read as a join followed by a meet.

PGA does not replace linear algebra; it is built from it. The new notation takes some time to get used to. Once it starts to make sense, though, many geometry formulas read more like the geometry we are actually trying to describe.

## References and further reading

1. Leo Dorst, Daniel Fontijne, and Stephen Mann, *[Geometric Algebra for Computer Science: An Object-Oriented Approach to Geometry](https://shop.elsevier.com/books/geometric-algebra-for-computer-science/dorst/978-0-12-369465-2)*, Morgan Kaufmann, revised edition, 2009. A broad and computational introduction to geometric algebra.
2. Eric Lengyel, *[Projective Geometric Algebra Illuminated](https://projectivegeometricalgebra.org/)*, Terathon Software, 2024. A detailed treatment of practical PGA that assumes basic linear algebra.
3. David Hestenes, *[New Foundations for Classical Mechanics](https://link.springer.com/book/10.1007/0-306-47122-1)*, 2nd edition, Springer, 1999. A classic account of geometric algebra as a language for mechanics.
4. Pertti Lounesto, *Clifford Algebras and Spinors*, 2nd edition, Cambridge University Press, 2001. A mathematical treatment with historical context.
5. Richard Hartley and Andrew Zisserman, *[Multiple View Geometry in Computer Vision](https://www.cambridge.org/highereducation/books/multiple-view-geometry-in-computer-vision/0B6F289C78B2B23F596CAA76D3D43F7A)*, 2nd edition, Cambridge University Press, 2004. The standard reference for projective geometry in computer vision.
6. Kenichi Kanatani, *[Understanding Geometric Algebra: Hamilton, Grassmann, and Clifford for Computer Vision and Graphics](https://www.routledge.com/Understanding-Geometric-Algebra-Hamilton-Grassmann-and-Clifford-for-Computer/Kanatani/p/book/9780367575823)*, CRC Press, 2015. Connects the historical development to computer-vision and graphics problems.

