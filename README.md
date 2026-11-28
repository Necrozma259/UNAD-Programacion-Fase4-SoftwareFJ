# Sistema Integral de Gestión de Clientes, Servicios y Reservas — Software FJ

**Curso:** Programación (213023) — Fase 4  
**Universidad:** Universidad Nacional Abierta y a Distancia (UNAD)  
**Estudiante:** Nelson Daniel Restrepo Rosero  

---

## 1. Descripción del Proyecto

**Software FJ** es una aplicación desarrollada en Python bajo el paradigma de Programación Orientada a Objetos (POO) que gestiona en memoria el registro de clientes, el catálogo de servicios especializados y el ciclo de vida completo de reservas, incorporando manejo estructurado de excepciones personalizadas y trazabilidad persistente mediante archivos de registro (*logs*).

---

## 2. Arquitectura y Estructura del Repositorio

```text
UNAD-Programacion-Fase4-SoftwareFJ/
├── exceptions/
│   ├── __init__.py
│   └── errores.py          # Jerarquía de excepciones personalizadas de negocio
├── logs/
│   └── sistema_fj.log      # Registro persistente de eventos INFO y ERROR
├── models/
│   ├── __init__.py
│   ├── base.py             # Clase abstracta EntidadSistema (ABC)
│   ├── cliente.py          # Clase Cliente con encapsulación y validaciones
│   ├── servicios.py        # Clase abstracta Servicio y 3 especializaciones polimórficas
│   └── reserva.py          # Clase Reserva con composición y máquina de estados
├── utils/
│   ├── __init__.py
│   └── logger.py           # Configuración centralizada de logging (archivo y consola)
├── main.py                 # Controlador GestorSoftwareFJ y 12 escenarios de simulación
└── README.md               # Documentación técnica del proyecto