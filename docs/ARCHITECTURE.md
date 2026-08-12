# Arquitectura y Diseño del Sistema

## 📐 Flujo Operativo del Sistema

```mermaid
flowchart TD
    A[Terapista Ocupacional] -->|Configura Parámetros| B[Módulo de Configuración]
    B -->|Define Velocidad, Pausas, Repeticiones| C[Motor de Ejercicios]
    D[Paciente] -->|Selecciona Modo| E{Modo de Juego}
    E -->|Modo Libre| C
    E -->|Modo Niveles| F[Módulo de Progresión]
    F --> C
    C -->|Controla Animación| G[Avatar Virtual Neutro]
    G -->|Guía Visual| D
    C -->|Almacena Avance| H[Persistencia de Estado]
```

---


## 💻 Componentes Principales

1. **Módulo de Configuración Terapéutica:** Interfaz orientada al profesional para ajustar velocidad, número de repeticiones, duraciones y pausas de cada ejercicio.
2. **Avatar Interactivo:** Componente gráfico sin distinción de género que ejecuta las pautas de movimiento de miembros superiores y permite personalización de estilos estéticos.
3. **Motor de Sesión (Libre / Niveles):** Administra la secuencia de ejecución de los ejercicios y la progresión gradual por niveles.
4. **Módulo de Persistencia:** Almacena los progresos alcanzados para permitir retomar actividades.

## 📊 Diagrama de Casos de Uso

![Diagrama de Casos de Uso](img/casos-de-uso.png)