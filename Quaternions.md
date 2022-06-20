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

<!-- $$
\overrightarrow{v_1}  \overrightarrow{v_2} = |\overrightarrow{v_1}||\overrightarrow{v_2}| cos(a)
$$ -->
<div align="center"><img src="https://latex.codecogs.com/svg.image?\color{White}%5Coverrightarrow%7Bv_1%7D%20%20%5Coverrightarrow%7Bv_2%7D%20%3D%20%7C%5Coverrightarrow%7Bv_1%7D%7C%7C%5Coverrightarrow%7Bv_2%7D%7C%20cos(a)%0D#gh-dark-mode-only" /></div>
<div align="center"><img src="https://latex.codecogs.com/svg.image?\color{Black}%5Coverrightarrow%7Bv_1%7D%20%20%5Coverrightarrow%7Bv_2%7D%20%3D%20%7C%5Coverrightarrow%7Bv_1%7D%7C%7C%5Coverrightarrow%7Bv_2%7D%7C%20cos(a)%0D#gh-light-mode-only" /></div>

Deze formule kan voluit worden geschreven als:

<!-- $$
angle = acos(\frac{v_1x * v_2x + v_1y * v_2y + v_1z * v_2z + v_1w * v_2w}{\sqrt{v_1x^2+v_1y^2+v_1z^2+v_1w^2} * \sqrt{v_2x^2+v_2y^2+v_2z^2+v_2w^2}})
$$ -->
<div align="center"><img src="https://latex.codecogs.com/svg.image?\color{White}angle%20%3D%20acos(%5Cfrac%7Bv_1x%20*%20v_2x%20%2B%20v_1y%20*%20v_2y%20%2B%20v_1z%20*%20v_2z%20%2B%20v_1w%20*%20v_2w%7D%7B%5Csqrt%7Bv_1x%5E2%2Bv_1y%5E2%2Bv_1z%5E2%2Bv_1w%5E2%7D%20*%20%5Csqrt%7Bv_2x%5E2%2Bv_2y%5E2%2Bv_2z%5E2%2Bv_2w%5E2%7D%7D)%0D#gh-dark-mode-only" /></div>
<div align="center"><img src="https://latex.codecogs.com/svg.image?\color{Black}angle%20%3D%20acos(%5Cfrac%7Bv_1x%20*%20v_2x%20%2B%20v_1y%20*%20v_2y%20%2B%20v_1z%20*%20v_2z%20%2B%20v_1w%20*%20v_2w%7D%7B%5Csqrt%7Bv_1x%5E2%2Bv_1y%5E2%2Bv_1z%5E2%2Bv_1w%5E2%7D%20*%20%5Csqrt%7Bv_2x%5E2%2Bv_2y%5E2%2Bv_2z%5E2%2Bv_2w%5E2%7D%7D)%0D#gh-light-mode-only" /></div>


De ingewikkeldere manier is een angleQuaternion die de translatie tussen twee andere quaternions representeerd, dus met welke quaternion x kom je van quaternion a naar b. De formule hiervoor is hieronder opgesteld:
<picture>
  <source srcset="https://latex.codecogs.com/svg.image?\color{White}angleQuaternion%20%3D%20Q1%20%5Cotimes%20%5Cbar%7BQ2%7D%0D" media="(prefers-color-scheme: dark)">
</picture>
<picture>
  <source srcset="https://latex.codecogs.com/svg.image?\color{Black}angleQuaternion%20%3D%20Q1%20%5Cotimes%20%5Cbar%7BQ2%7D%0D" media="(prefers-color-scheme: light)">
</picture>

<!-- $$
angleQuaternion = Q1 \otimes \bar{Q2}
$$ -->