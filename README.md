# Simulación tipo Spotify usando Cola FIFO en Java

## Descripción del proyecto

En este proyecto se desarrolló una simulación de reproducción de música similar a Spotify utilizando una estructura de datos **Cola (FIFO)** implementada desde cero en Java.

El trabajo se organizó con arquitectura modular usando Maven, separando:

- Una **librería** donde se implementa la cola manual  
- Un **proyecto consumidor** que usa la librería para simular la reproducción

La simulación muestra el avance de cada canción segundo a segundo, maneja prioridades y agrega funcionalidades extra como historial, skip y validación de duplicados.

---

## Estructura del repositorio

/umg.edu.gt.data-structure.queue  
/queueHandler  
/README.md  
/evidencias  

---

## Parte A — Librería de Cola Propia

Se implementó una cola genérica (`Queue<T>`) utilizando nodos enlazados.

### Elementos internos
- Clase `Node<T>`
- Referencias privadas `head` y `tail`
- Variable `size`

### Métodos implementados
- enqueue(T item)
- dequeue()
- peek()
- isEmpty()
- size()

### Consideraciones técnicas
- enqueue() O(1)
- dequeue() O(1)
- Excepción controlada en cola vacía
- Encapsulamiento correcto

---

## 🛠️ Instalación de la librería

cd umg.edu.gt.data-structure.queue  
mvn clean install

---

## Parte B — Simulación

Clase Song:
- título
- artista
- duración (5–30s)
- prioridad

Reproducción con Thread.sleep(1000) mostrando progreso por segundo.

---

## Prioridad

Dos colas internas:
- alta
- normal

FIFO dentro de cada una.

---

## Extensiones

- skip
- addNext
- historial
- contador
- tiempo total
- duplicados
- barra visual

---

## Compilación

cd queueHandler  
mvn clean package

---

## Ejecución

java -jar target\queueHandler-1.0.0.jar

s + Enter → skip

---

## Evidencias

Carpeta evidencias/:
- E1
- E2
- E3
- E4

---

## Conclusión

Proyecto funcional con cola manual, prioridad y simulación realista.
