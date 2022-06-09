# Quaternions

In dit project maken we veel gebruik van quaternions. Quaternionen zijn 4 delige vectoren die de orientatie van de sensor representeren. Een vector is simpelweg een lijst aan getallen, een quaternion bevat 4 getallen [w, x, y, z].

Steekwoorden:
- Dot product
- Quaternion multiplication / conjugation
- Quaternions als 4x4 matrices
- Gimbal lock


## Hoek tussen 2 Quaternions

Je hebt twee manieren om de hoek tussen 2 quaternions uit te rekenen, de simpelste manier is een enkele hoek ten opzichte van de longitudinal-as van het menselijk lichaam.

[[https://upload.wikimedia.org/wikipedia/commons/6/64/Anatomical_axes.jpg|alt=humanbodyaxes]]

Dit is te doen met de onderste formule:


<img src="https://render.githubusercontent.com/render/math?math={\color{white}\L = -\sum_{j}[T_{j}ln(O_{j})] + \frac{\lambda W_{ij}^{2}}{2} \rightarrow \text{one-hot} \rightarrow -ln(O_{c}) + \frac{\lambda W_{ij}^{2}}{2}}">

<img src="https://render.githubusercontent.com/render/math?math={\color{white}\overrightarrow{v_1} \overrightarrow{v_2} = |\overrightarrow{v_1}||\overrightarrow{v_2} cos(a)}">

$$
\overrightarrow{v_1}  \overrightarrow{v_2} = |\overrightarrow{v_1}||\overrightarrow{v_2}| cos(a)
$$

Deze formule kan voluit worden geschreven als:

$$
angle = acos(\frac{v_1x * v_2x + v_1y * v_2y + v_1z * v_2z + v_1w * v_2w}{\sqrt{v_1x^2+v_1y^2+v_1z^2+v_1w^2} * \sqrt{v_2x^2+v_2y^2+v_2z^2+v_2w^2}})
$$

TODO: multiply by conjugate (division)

$$
\begin {pmatrix} 1 \\ 2 \\ 3\end{pmatrix}
$$

$$
(w, x, y, z) * (w, -x, -y, -z)
$$