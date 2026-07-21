# 💰 Optimizador de Sueldos

Aplicación web que calcula la **distribución óptima de un sueldo** entre gastos fijos, gastos variables, inversiones y ahorro, usando dos modelos de optimización matemática.

> Proyecto de la materia **Optimización** — Universidad Católica Boliviana "San Pablo" · I/2026

---

## 📋 ¿Qué hace?

Dado un sueldo y las categorías de gasto del usuario, el optimizador reparte el dinero de la mejor forma posible respetando restricciones (montos mínimos y máximos, ahorro mínimo, inversiones activables). Ofrece **dos enfoques matemáticos** que se pueden comparar:

- **Modelo LP (Programación Lineal):** maximiza la cobertura de cada categoría ponderada por su importancia, respetando restricciones duras. Se resuelve con GLPK o HiGHS a través de Pyomo.
- **Modelo NLP (Programación No Lineal):** maximiza una función de **utilidad marginal decreciente** `ln(x+1)`, que refleja que los primeros bolivianos asignados a una categoría valen más que los últimos. Se resuelve con SciPy (SLSQP).

Ambos modelos garantizan un ahorro mínimo (configurable como % del sueldo) y permiten activar o desactivar inversiones.

---

## 🛠️ Tecnologías

- **Python 3.13**
- **FastAPI** + **Uvicorn** — API REST y servidor web
- **Pyomo** — modelado del problema LP
- **GLPK / HiGHS (highspy)** — solvers de programación lineal
- **SciPy** — optimización no lineal (SLSQP)
- **NumPy** — cálculo numérico
- Frontend en **HTML** + JavaScript (interfaz web integrada)

---

## 🚀 Instalación y uso

**1. Clona el repositorio**
```bash
git clone https://github.com/Luugallego17/optimizador_sueldos.git
cd optimizador_sueldos/salary_optimizer
```

**2. Instala las dependencias**
```bash
pip install -r requirements.txt
```
La documentación interactiva de la API está disponible en `http://localhost:8000/docs`.

---

## 📡 Endpoints de la API

| Método | Ruta | Descripción |
|--------|------|-------------|
| `GET`  | `/` | Interfaz web del optimizador |
| `GET`  | `/health` | Estado del servicio y solvers disponibles |
| `POST` | `/optimizar` | Resuelve con un modelo (LP o NLP) |
| `POST` | `/optimizar/ambos` | Resuelve LP y NLP para comparar resultados |

**Ejemplo de entrada (`POST /optimizar`):**
```json
{
  "sueldo": 5000,
  "gastos_fijos": [
    { "nombre": "Alquiler", "monto": 1500 }
  ],
  "gastos_variables": [
    { "nombre": "Alimentación", "minimo": 800, "maximo": 1500, "peso": 2.0 },
    { "nombre": "Entretenimiento", "minimo": 100, "maximo": 500, "peso": 1.0 }
  ],
  "inversiones": [
    { "nombre": "Fondo de emergencia", "monto_sugerido": 500, "activada": true }
  ],
  "ahorro_minimo_pct": 10.0,
  "solver": "GLPK",
  "modelo": "LP"
}
```

El resultado incluye la distribución óptima por categoría, el porcentaje de ahorro alcanzado, el tiempo de resolución y una interpretación del modelo usado.

---

## 📐 Modelos matemáticos

**LP** maximiza la suma ponderada de asignaciones más el valor del ahorro, sujeto a la restricción presupuestaria y a las cotas de cada categoría. El ahorro se acota al 40% del sueldo para evitar soluciones degeneradas.

**NLP** maximiza la utilidad total con función logarítmica, capturando la utilidad marginal decreciente de cada categoría, sujeto a que la suma de asignaciones iguale el presupuesto disponible.

---

## 👩‍💻 Autora

**Luna Saleth Gallego Martínez**
Estudiante de Ingeniería en Inteligencia Artificial · UCB Santa Cruz

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/luna-saleth-gallego-mart%C3%ADnez-a951a9344/)


**3. Ejecuta la aplicación**
```bash
python run.py
```

**4. Abre en tu navegador**
