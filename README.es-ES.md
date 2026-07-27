# gofft
[![Release](https://img.shields.io/badge/version-v0.5.0-blue)](https://github.com/10d9e/gofft/releases)
[![Go CI](https://github.com/10d9e/gofft/actions/workflows/ci.yml/badge.svg)](https://github.com/10d9e/gofft/actions/workflows/ci.yml)
[![Go Version](https://img.shields.io/badge/Go-1.22+-00ADD8?style=flat&logo=go)](https://go.dev/)
[![License](https://img.shields.io/badge/License-MIT%20OR%20Apache--2.0-blue.svg)](LICENSE)
[![Go Report Card](https://goreportcard.com/badge/github.com/10d9e/gofft)](https://goreportcard.com/report/github.com/10d9e/gofft)
[![Tests](https://img.shields.io/badge/tests-256%20passing-success)](https://github.com/10d9e/gofft)

<img width="300" height="300" alt="image" src="https://github.com/user-attachments/assets/a45b2e1a-ee46-4c50-9dea-1b06d56ffc35" />

Una biblioteca de FFT de alto rendimiento para Go, portada de [RustFFT](https://github.com/ejmahler/RustFFT).

**Estado**: **v0.5.0 - ¡Paridad del algoritmo al 100% alcanzada!**

## Características

- **Paridad del algoritmo escalar al 100%** con RustFFT (¡NUEVO en v0.5.0!)
- **Algoritmo RadixN** para compuestos multifactoriales (¡NUEVO en v0.5.0!)
- **Algoritmo de Rader** para primos optimizados
- **CUALQUIER tamaño es O(n log n)** mediante Bluestein
- **28 algoritmos en total** (20 butterflies + Radix-4 + RadixN + Rader + más)
- **Cero asignaciones** mediante la reutilización del búfer de trabajo (scratch buffer)
- **Seguro para hilos (Thread-safe)** - soporte para uso concurrente
- **Soporte SIMD** (mejora futura para una aceleración de 2-8x)

## Inicio Rápido

```go
package main

import (
    "github.com/10d9e/gofft"
)

func main() {
    // Crear un planificador
    planner := gofft.NewPlanner()
    
    // Planear una FFT directa de tamaño 1024
    fft := planner.PlanForward(1024)
    
    // Crear y procesar datos
    buffer := make([]complex128, 1024)
    // ... llenar el búfer con datos ...
    fft.Process(buffer)
}
```

## Aspectos Destacados

**v0.5.0: ¡PARIDAD ALGORÍTMICA AL 100%!**
- **RadixN**: Optimiza compuestos multifactoriales (60, 120, 84, ...)
- **Conjunto completo de algoritmos escalares** de RustFFT
- **28 algoritmos**, **más de 320 pruebas**, ¡todas superadas!

**v0.4.0**: Algoritmo de Rader para primos  
**v0.3.2**: Algoritmo de Bluestein para CUALQUIER tamaño

## Rendimiento

Pure Go (sin SIMD) en Apple M3 Pro:
- **Tamaño 1024**: 12 μs (0 allocs)
- **Tamaño 4096**: 59 μs (0 allocs)
- **Primo 1009**: O(n log n) mediante Bluestein ✨
- **Tamaño 1000**: O(n log n) mediante Bluestein ✨

## Cobertura de Algoritmos

### Potencia de Dos (Radix-4)
2, 4, 8, 16, 32, 64, 128, 256, 512, 1024, 2048, 4096, ...

### Tamaños Pequeños (Butterflies)
2, 3, 4, 5, 6, 7, 8, 9, 11, 12, 13, 16, 17, 19, 23, 24, 27, 29, 31, 32

### Compuestos Multifactoriales (RadixN - ¡NUEVO!)
6, 10, 12, 14, 15, 18, 20, 21, 24, 28, 30, 36, 40, 42, 48, 54, 56, 60, 72, 80, 84, 90, 96, 100, 120, ...

### Primos 3-97 (Rader)
Todos los primos del 3 al 97 utilizan el algoritmo de Rader

### Todo lo demás (Bluestein)
Primos grandes, tamaños con factores primos >7 - ¡TODOS son O(n log n)!

## Compilación y Pruebas

```bash
# Compilar
go build ./...

# Ejecutar pruebas (¡todas superadas!)
go test -v

# Ejecutar benchmarks
go test -bench=. -benchmem

# Probar los ejemplos
go run cmd/example/main.go
```

## Novedades en v0.5.0

- **PARIDAD ALGORÍTMICA AL 100%** - ¡Port scalar completo de RustFFT!
- **Algoritmo RadixN**: Descomposición multifactorial para compuestos
- **Más de 320 pruebas superadas** (antes 256)
- **28 algoritmos** implementados
- **Optimizado para TODAS las categorías de tamaño**

## Documentación

- [V0.5.0_100PERCENT_COMPLETE.md](V0.5.0_100PERCENT_COMPLETE.md) - **¡Hito de paridad al 100%!** 🏆
- [V0.4.0_RELEASE_NOTES.md](V0.4.0_RELEASE_NOTES.md) - Notas de la versión v0.4.0
- [API_REFERENCE.md](API_REFERENCE.md) - Documentación detallada de la API

## Estado

**PARIDAD ALGORÍTMICA ESCALAR AL 100%** con RustFFT!  
**O(n log n)** para TODOS los tamaños  
**Más de 320 pruebas superadas** (tasa de éxito del 100%)  
**28 algoritmos** - conjunto completo de algoritmos escalares
