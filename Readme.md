# Procesador de Pagos — Demo del Patron Strategy

Proyecto en Python que demuestra el patron de diseno **Strategy** aplicado a un sistema de procesamiento de pagos.

## Descripcion General

El proyecto modela un procesador de pagos que soporta multiples metodos de pago. La estrategia activa puede inyectarse al momento de la construccion o cambiarse en tiempo de ejecucion, sin modificar la logica del procesador.

## Estructura del Proyecto

```
ml_app/
├── main.py                          # Punto de entrada
└── strategies/
    ├── estrategia_pago.py           # Clase base abstracta (interfaz)
    ├── procesador_pagos.py          # Clase contexto (procesador de pagos)
    ├── pago_crypto.py               # Clase Estrategia concreta: (Lightning Network)
    └── pago_transferencia.py       # Clase Estrategia concreta: transferencia bancaria
```

## Patron de Diseno

| Componente | Clase | Rol |
|---|---|---|
| Interfaz Strategy | `EstrategiaPago` | Define el contrato `procesar(cantidad)` |
| Contexto | `ProcesadorPagos` | Mantiene y delega a una estrategia |
| Estrategia Concreta | `PagoConCripto` | Procesa pagos en BTC via Lightning Network |
| Estrategia Concreta | `PagoConTransferencia` | Procesa transferencias bancarias en fiat |

## Como Funciona

1. `ProcesadorPagos` se inicializa con cualquier implementacion de `EstrategiaPago`.
2. Llamar a `ejecutar_transaccion(monto)` delega al metodo `procesar()` de la estrategia activa.
3. La estrategia puede cambiarse en cualquier momento mediante el setter `estrategia`.

## Uso

```bash
python main.py
```

**Salida esperada:**

```
--- Sistema de Pagos ---
1. Pago con Criptomonedas (BTC)
2. Transferencia Bancaria

Seleccione el método de pago (1 o 2): 1
Ingrese el monto a procesar: 0.0045

[LOG] Procesando 0.0045 BTC mediante Lightning Network.
```

## Requisitos

- Python 3.x

No requiere dependencias externas.

## Agregar una Nueva Estrategia de Pago

1. Crear un nuevo archivo en `strategies/`.
2. Heredar de `EstrategiaPago` e implementar `procesar(self, cantidad: float) -> str`.
3. Pasar una instancia a `ProcesadorPagos` o asignarla a `procesador.estrategia`.

```python
from strategies.estrategia_pago import EstrategiaPago

class PagoConTarjeta(EstrategiaPago):
    def procesar(self, cantidad: float) -> str:
        return f"Cargo de ${cantidad} procesado con tarjeta de credito."
```
## Autores:
1. Maria Norma Gil Garcia
2. Ligia Gabriela Barrera Copa
3. Victor Hugo Gutierrez Coimbra
4. Limber Maldonado Casillo
5. Luis Augusto Ortega Zeballos