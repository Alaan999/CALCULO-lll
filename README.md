# Animación del Método de Gauss-Newton
Este repositorio muestra una **animación paso a paso** del método de Gauss-Newton aplicado al ajuste del modelo:

\[
f(x; a, b) = a e^{b x}
\]

Ajustamos este modelo a datos ruidosos generados artificialmente.

---

## 📌 ¿Qué hace la animación?

1. Genera datos sintéticos basados en la función real  
   \[
   y = 2.5 e^{0.8x} + \text{ruido}
   \]

2. Empieza con parámetros iniciales malos  
   \[
   a_0 = 1.0,\quad b_0 = -0.5
   \]

3. En cada iteración se:
   - Calcula el residuo  
     \[
     r_i = y_i - f(x_i)
     \]
   - Construye la jacobiana \(J\)
   - Resuelve el sistema normal  
     \[
     (J^T J)\Delta = J^T r
     \]
   - Actualiza los parámetros  
     \[
     (a, b) \leftarrow (a, b) + \Delta
     \]

4. La animación muestra:
   - Datos reales (puntos)
   - Curva ajustada de cada iteración
   - Parámetros en cada paso

---

## 🎞️ Animación (GIF)

![Animación Gauss-Newton](results/gauss_newton.gif)

---

## 🚀 Cómo ejecutar

```bash
pip install -r requirements.txt
python animation.py
