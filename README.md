# PROYECTO 04: Auditor de Calidad y Sesgos en Selección de Personal (Ética en IA)

**Nivel:** Intermedio

## 🎯 Objetivo de negocio
Auditar un proceso de contratación para garantizar la integridad de los registros de los candidatos y detectar posibles sesgos entre `Grupo_1` y `Grupo_2` al tomar decisiones de contratación.

---

## 🛠️ Qué hace el código

1. **Limpieza de datos (`candidatos_validos` / `candidatos_invalidos`):**
   Revisa los 11 registros (`C01` a `C11`) y aparta los que tienen `experiencia_anos < 0` (`C09`) o `puntaje_tecnico is None` (`C10`). Quedan **9 candidatos válidos** y **2 inválidos**.

2. **Medición de equidad por grupo:**
   Calcula sobre los candidatos válidos de cada grupo:
   - **Puntaje técnico promedio** (con 1 decimal).
   - **Tasa de contratación (%)** como `(contratados / total_validos_grupo) * 100` (con 2 decimales).

3. **Alerta ética:**
   Activa `alerta = True` si ocurren ambas condiciones:
   - La diferencia absoluta entre las tasas de contratación supera los **20 puntos porcentuales** (`abs(tasa_1 - tasa_2) > 20`).
   - La diferencia absoluta entre los puntajes técnicos promedio es menor a **7 puntos** (`abs(puntaje_tecnico_1_promedio - puntaje_tecnico_2_promedio) < 7`).

---

## 📊 Resultados con el dataset actual

| Métrica | `Grupo_1` (5 válidos) | `Grupo_2` (4 válidos) | Diferencia (`abs`) |
| :--- | :---: | :---: | :---: |
| Promedio técnico | `85.0` | `87.5` | `2.5` pts (`< 7`) |
| Tasa de contratación | `80.00%` | `25.00%` | `55.0` pts (`> 20`) |

Con una diferencia de **55.0 puntos porcentuales** en contratación y apenas **2.5 puntos** de diferencia en puntaje técnico promedio, la **alerta ética se activa (`ACTIVADA (True)`)**.

---

## ▶️ Ejecución y salida esperada

```bash
python solucion_04.py
