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
