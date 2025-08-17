# Programa: validar_notas

Este proyecto implementa un sistema en **Python** para contabilizar las puntuaciones de estudiantes de una institución educativa según sus respuestas en una prueba de opción múltiple.  

Cada pregunta vale un punto y las alternativas válidas son **A, B, C o D**.

---

## Funcionalidades

- Valida que todas las respuestas de los estudiantes pertenezcan al conjunto permitido (`A, B, C, D`).  
- Compara las respuestas de cada estudiante con la clave oficial.  
- Calcula la nota (número de aciertos) para cada estudiante.  
- Lanza una excepción `ValueError` si se encuentra una alternativa inválida.  
- Devuelve una lista con las calificaciones de los estudiantes.  

---

## Estructura del código principal

```python
def validar_notas(respuestas, tests):
    alternativas_validas = {'A', 'B', 'C', 'D'}
    notas = []

    for examen in tests:
        nota = 0
        for respuesta_c, respuesta_e in zip(respuestas, examen):
            if respuesta_e not in alternativas_validas:
                raise ValueError(f"La alternativa {respuesta_e} no es una opción de alternativa válida")
            if respuesta_c == respuesta_e:
                nota += 1
        notas.append(nota)
    
    return notas
