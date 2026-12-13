# Pre-entrega 1 — Cliente LLM multi-proveedor

Programa en Python que le hace una pregunta a un modelo de lenguaje y muestra la respuesta de dos formas: completa y en streaming. Permite cambiar entre **OpenAI**, **Anthropic** y un cliente **mock** (sin internet ni costo) editando solo el archivo `.env`.

## Estructura

| Archivo | Para qué sirve |
|---|---|
| `schemas.py` | Modelos Pydantic: mensaje, parámetros y respuesta |
| `config.py` | Lee la configuración del `.env` |
| `base.py` | Contrato que cumplen todos los clientes (`BaseLLMClient`) |
| `cliente_mock.py` | Cliente falso para probar sin API key |
| `cliente_openai.py` | Cliente de OpenAI |
| `cliente_anthropic.py` | Cliente de Anthropic (Claude) |
| `fabrica.py` | Elige el cliente y reintenta ante errores temporales |
| `main.py` | Punto de entrada |

## Requisitos

- Python 3.11 o superior
- Una API key de OpenAI o Anthropic (no hace falta para el mock)

## Instalación (Windows, PowerShell)

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
copy .env.example .env
```

Si PowerShell no permite activar el entorno, ejecutá esto antes (vale solo para esa terminal):

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy RemoteSigned
```

## Configuración

Editá el archivo `.env`:

| Variable | Valor |
|---|---|
| `LLM_PROVIDER` | `mock`, `openai` o `anthropic` |
| `OPENAI_API_KEY` | Tu key de OpenAI |
| `OPENAI_MODEL` | Modelo de OpenAI a usar |
| `ANTHROPIC_API_KEY` | Tu key de Anthropic |
| `ANTHROPIC_MODEL` | Modelo de Anthropic a usar |

El `.env` está en `.gitignore`. No pongas claves reales en `.env.example`, porque ese archivo se sube al repositorio.

## Uso

```powershell
python main.py
```

El programa pregunta "¿Qué es la entropía?" y muestra:

1. **Modo normal:** espera la respuesta completa.
2. **Modo streaming:** imprime la respuesta a medida que llega.

## Manejo de errores

- Si falta la API key o el proveedor no existe, muestra un mensaje y termina.
- En modo normal, cada intento tiene un límite de 30 segundos. Ante límite de pedidos, problemas de red o timeout hace hasta 3 intentos, con esperas de 2 y 4 segundos.
- En modo streaming no hay reintentos: si se corta, avisa con un mensaje.
