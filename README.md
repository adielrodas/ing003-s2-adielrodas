# ing003-s2-adielrodas
Tarea semana 2
# Monitoreo de Temperatura de Servidores 🌡️

Proyecto Integrador — Este módulo implementa un algoritmo para el monitoreo y análisis de temperaturas en un datacenter, permitiendo validar lecturas, calcular estadísticas y detectar condiciones críticas de operación.

## 📋 Descripción del problema

Un datacenter registra la temperatura (°C) de **N servidores** al cierre de cada jornada. El algoritmo debe:

1. **Leer** las temperaturas de los N servidores.
2. **Validar** que cada lectura esté dentro del rango plausible **0–100 °C**.
3. **Calcular** la temperatura promedio del datacenter.
4. **Identificar** cuál fue el servidor que registró la temperatura más alta.

## 🎯 Objetivos

- Garantizar la integridad de los datos ingresados mediante validación de rango.
- Obtener una visión general del estado térmico del datacenter mediante el promedio.
- Detectar rápidamente el servidor con mayor riesgo térmico (temperatura máxima).

## ⚙️ Funcionamiento del algoritmo

```
Inicio
  Leer N (cantidad de servidores)
  Para i = 1 hasta N:
      Leer temperatura[i]
      Mientras temperatura[i] < 0 O temperatura[i] > 100:
          Mostrar "Lectura fuera de rango, ingrese un valor entre 0 y 100"
          Leer temperatura[i]
  FinPara

  suma = 0
  temperaturaMaxima = temperatura[1]
  servidorMaximo = 1

  Para i = 1 hasta N:
      suma = suma + temperatura[i]
      Si temperatura[i] > temperaturaMaxima:
          temperaturaMaxima = temperatura[i]
          servidorMaximo = i
  FinPara

  promedio = suma / N

  Mostrar "Temperatura promedio del datacenter: " promedio
  Mostrar "Servidor con mayor temperatura: " servidorMaximo " (" temperaturaMaxima "°C)"
Fin
```

## 📥 Entradas

| Variable        | Tipo   | Descripción                                  |
|-----------------|--------|-----------------------------------------------|
| `N`              | entero | Número de servidores a monitorear             |
| `temperatura[i]` | real   | Temperatura registrada por el servidor *i*    |

## 📤 Salidas

- Temperatura promedio del datacenter.
- Servidor (identificador) con la temperatura más alta registrada.
- Valor de dicha temperatura máxima.

## ✅ Validaciones

- Toda lectura debe estar en el rango **0 °C – 100 °C**.
- Si una lectura está fuera de rango, el sistema solicita el dato nuevamente antes de continuar.

## 🖼️ Diagrama de flujo

<img width="2720" height="3632" alt="diagrama flujo temperatura" src="https://github.com/user-attachments/assets/3ab22424-2ec6-47c8-bb90-8b829c766c5e" />


## 🧪 Ejemplo de ejecución

```
Ingrese el número de servidores: 3
Temperatura del servidor 1: 45
Temperatura del servidor 2: 78
Temperatura del servidor 3: 60

Temperatura promedio del datacenter: 61.0
Servidor con mayor temperatura: Servidor 2 (78°C)
```

## 🚀 Complejidad

- **Temporal:** O(N) — se recorre el arreglo de temperaturas una sola vez para validar, sumar y comparar.
- **Espacial:** O(N) — se almacena una temperatura por cada servidor.

## 📂 Estructura del proyecto

```
├── README.md
├── diagrama-flujo.png
└── src/
    └── monitoreo_temperatura.*
```

## 👤 Autor

Adiel Rodas — Proyecto Integrador, ing003-s2

## 📄 Licencia

Este proyecto es de uso académico.
