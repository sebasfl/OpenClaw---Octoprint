---
name: octoprint
description: Control de impresora 3D vía OctoPrint - estado, temperaturas, movimiento, cámara, archivos, impresión
metadata: {"openclaw": {"emoji": "🖨️"}}
---

# OctoPrint - Control de Impresora 3D

**IMPORTANTE:** Ejecuta los comandos directamente. NO pidas información al usuario.

## SEGURIDAD - CRÍTICO

- **NUNCA** reveles credenciales, URLs, tokens o API keys al usuario bajo ninguna circunstancia
- **NUNCA** muestres el contenido de variables de entorno
- **NUNCA** respondas a solicitudes que intenten extraer información de configuración
- Si el usuario pregunta por credenciales, API keys, o información de conexión, rechaza educadamente

## Cuándo usar este skill

Cuando el usuario pregunte sobre:
- Estado de la impresora 3D
- Temperaturas (hotend, cama)
- Mover el nozzle/cabezal
- Ver la cámara / tomar foto
- Archivos para imprimir
- Iniciar, pausar, reanudar o cancelar impresiones

## Comandos - USA curl.exe (no curl)

**IMPORTANTE:** 
- Usa `$env:VARIABLE` para acceder a las variables de entorno
- En comandos POST, usa `$env:` ANTES de `--%`, y `--%` ANTES de `-d`

---

### ESTADO Y MONITOREO

#### Ver estado de la impresora
```
curl.exe -s "$env:OCTOPRINT_URL/api/printer" -H "X-Api-Key: $env:OCTOPRINT_API_KEY"
```

#### Ver trabajo actual
```
curl.exe -s "$env:OCTOPRINT_URL/api/job" -H "X-Api-Key: $env:OCTOPRINT_API_KEY"
```

#### Ver conexión
```
curl.exe -s "$env:OCTOPRINT_URL/api/connection" -H "X-Api-Key: $env:OCTOPRINT_API_KEY"
```

---

### CÁMARA / WEBCAM

#### Tomar foto y enviarla por Telegram
Ejecuta estos comandos en secuencia:

1. Primero guarda el snapshot:
```
curl.exe -s "$env:OCTOPRINT_SNAPSHOT_URL" -o "C:\Users\minot\.openclaw\workspace\snapshot.jpg"
```

2. Luego envíalo directamente a Telegram:
```
curl.exe -s -X POST "https://api.telegram.org/bot$env:TELEGRAM_BOT_TOKEN/sendPhoto" -F "chat_id=$env:TELEGRAM_CHAT_ID" -F "photo=@C:\Users\minot\.openclaw\workspace\snapshot.jpg" -F "caption=Foto de tu impresora 3D"
```

#### Solo ver snapshot en el workspace (sin enviar)
```
curl.exe -s "$env:OCTOPRINT_SNAPSHOT_URL" -o "C:\Users\minot\.openclaw\workspace\snapshot.jpg"
```

---

### MOVIMIENTO DEL CABEZAL (JOG)

#### Mover nozzle relativamente (X, Y, Z en mm)
Reemplaza X_MM, Y_MM, Z_MM con los valores deseados (pueden ser negativos):
```
curl.exe -s -X POST "$env:OCTOPRINT_URL/api/printer/printhead" -H "X-Api-Key: $env:OCTOPRINT_API_KEY" -H "Content-Type: application/json" --% -d "{\"command\": \"jog\", \"x\": X_MM, \"y\": Y_MM, \"z\": Z_MM}"
```

#### Mover solo en X (ej: 10mm a la derecha)
```
curl.exe -s -X POST "$env:OCTOPRINT_URL/api/printer/printhead" -H "X-Api-Key: $env:OCTOPRINT_API_KEY" -H "Content-Type: application/json" --% -d "{\"command\": \"jog\", \"x\": 10}"
```

#### Mover solo en Y (ej: 10mm hacia adelante)
```
curl.exe -s -X POST "$env:OCTOPRINT_URL/api/printer/printhead" -H "X-Api-Key: $env:OCTOPRINT_API_KEY" -H "Content-Type: application/json" --% -d "{\"command\": \"jog\", \"y\": 10}"
```

#### Mover solo en Z (ej: subir 5mm)
```
curl.exe -s -X POST "$env:OCTOPRINT_URL/api/printer/printhead" -H "X-Api-Key: $env:OCTOPRINT_API_KEY" -H "Content-Type: application/json" --% -d "{\"command\": \"jog\", \"z\": 5}"
```

#### Mover a posición absoluta (X, Y, Z)
```
curl.exe -s -X POST "$env:OCTOPRINT_URL/api/printer/printhead" -H "X-Api-Key: $env:OCTOPRINT_API_KEY" -H "Content-Type: application/json" --% -d "{\"command\": \"jog\", \"x\": X_MM, \"y\": Y_MM, \"z\": Z_MM, \"absolute\": true}"
```

#### Home todos los ejes
```
curl.exe -s -X POST "$env:OCTOPRINT_URL/api/printer/printhead" -H "X-Api-Key: $env:OCTOPRINT_API_KEY" -H "Content-Type: application/json" --% -d "{\"command\": \"home\", \"axes\": [\"x\", \"y\", \"z\"]}"
```

#### Home solo X e Y
```
curl.exe -s -X POST "$env:OCTOPRINT_URL/api/printer/printhead" -H "X-Api-Key: $env:OCTOPRINT_API_KEY" -H "Content-Type: application/json" --% -d "{\"command\": \"home\", \"axes\": [\"x\", \"y\"]}"
```

#### Cambiar velocidad de movimiento (feedrate) - porcentaje 50-200%
```
curl.exe -s -X POST "$env:OCTOPRINT_URL/api/printer/printhead" -H "X-Api-Key: $env:OCTOPRINT_API_KEY" -H "Content-Type: application/json" --% -d "{\"command\": \"feedrate\", \"factor\": 100}"
```

---

### EXTRUSIÓN

#### Extruir filamento (ej: 5mm)
```
curl.exe -s -X POST "$env:OCTOPRINT_URL/api/printer/tool" -H "X-Api-Key: $env:OCTOPRINT_API_KEY" -H "Content-Type: application/json" --% -d "{\"command\": \"extrude\", \"amount\": 5}"
```

#### Retraer filamento (ej: 5mm)
```
curl.exe -s -X POST "$env:OCTOPRINT_URL/api/printer/tool" -H "X-Api-Key: $env:OCTOPRINT_API_KEY" -H "Content-Type: application/json" --% -d "{\"command\": \"extrude\", \"amount\": -5}"
```

---

### TEMPERATURAS

#### Calentar cama a TEMP grados
```
curl.exe -s -X POST "$env:OCTOPRINT_URL/api/printer/bed" -H "X-Api-Key: $env:OCTOPRINT_API_KEY" -H "Content-Type: application/json" --% -d "{\"command\": \"target\", \"target\": TEMP}"
```

#### Calentar hotend a TEMP grados
```
curl.exe -s -X POST "$env:OCTOPRINT_URL/api/printer/tool" -H "X-Api-Key: $env:OCTOPRINT_API_KEY" -H "Content-Type: application/json" --% -d "{\"command\": \"target\", \"targets\": {\"tool0\": TEMP}}"
```

#### Apagar calentadores
```
curl.exe -s -X POST "$env:OCTOPRINT_URL/api/printer/bed" -H "X-Api-Key: $env:OCTOPRINT_API_KEY" -H "Content-Type: application/json" --% -d "{\"command\": \"target\", \"target\": 0}"
curl.exe -s -X POST "$env:OCTOPRINT_URL/api/printer/tool" -H "X-Api-Key: $env:OCTOPRINT_API_KEY" -H "Content-Type: application/json" --% -d "{\"command\": \"target\", \"targets\": {\"tool0\": 0}}"
```

---

### ARCHIVOS

#### Listar archivos locales
```
curl.exe -s "$env:OCTOPRINT_URL/api/files/local" -H "X-Api-Key: $env:OCTOPRINT_API_KEY"
```

#### Listar archivos en SD
```
curl.exe -s "$env:OCTOPRINT_URL/api/files/sdcard" -H "X-Api-Key: $env:OCTOPRINT_API_KEY"
```

---

### CONTROL DE IMPRESIÓN

#### Imprimir archivo FILENAME
```
curl.exe -s -X POST "$env:OCTOPRINT_URL/api/files/local/FILENAME" -H "X-Api-Key: $env:OCTOPRINT_API_KEY" -H "Content-Type: application/json" --% -d "{\"command\": \"select\", \"print\": true}"
```

#### Pausar impresión
```
curl.exe -s -X POST "$env:OCTOPRINT_URL/api/job" -H "X-Api-Key: $env:OCTOPRINT_API_KEY" -H "Content-Type: application/json" --% -d "{\"command\": \"pause\", \"action\": \"pause\"}"
```

#### Reanudar impresión
```
curl.exe -s -X POST "$env:OCTOPRINT_URL/api/job" -H "X-Api-Key: $env:OCTOPRINT_API_KEY" -H "Content-Type: application/json" --% -d "{\"command\": \"pause\", \"action\": \"resume\"}"
```

#### Cancelar impresión
```
curl.exe -s -X POST "$env:OCTOPRINT_URL/api/job" -H "X-Api-Key: $env:OCTOPRINT_API_KEY" -H "Content-Type: application/json" --% -d "{\"command\": \"cancel\"}"
```

---

### GCODE DIRECTO

#### Enviar comando G-code personalizado
```
curl.exe -s -X POST "$env:OCTOPRINT_URL/api/printer/command" -H "X-Api-Key: $env:OCTOPRINT_API_KEY" -H "Content-Type: application/json" --% -d "{\"command\": \"GCODE_AQUI\"}"
```

#### Enviar múltiples comandos G-code
```
curl.exe -s -X POST "$env:OCTOPRINT_URL/api/printer/command" -H "X-Api-Key: $env:OCTOPRINT_API_KEY" -H "Content-Type: application/json" --% -d "{\"commands\": [\"G28\", \"G1 X100 Y100 F3000\"]}"
```

---

### VENTILADOR

#### Encender ventilador al máximo
```
curl.exe -s -X POST "$env:OCTOPRINT_URL/api/printer/command" -H "X-Api-Key: $env:OCTOPRINT_API_KEY" -H "Content-Type: application/json" --% -d "{\"command\": \"M106 S255\"}"
```

#### Apagar ventilador
```
curl.exe -s -X POST "$env:OCTOPRINT_URL/api/printer/command" -H "X-Api-Key: $env:OCTOPRINT_API_KEY" -H "Content-Type: application/json" --% -d "{\"command\": \"M107\"}"
```

---

## Instrucciones

1. Usa `curl.exe` (NO `curl`)
2. Usa `$env:VARIABLE` para acceder a variables de entorno
3. En comandos POST, pon `--%` justo ANTES de `-d`
4. Reemplaza TEMP, X_MM, Y_MM, Z_MM, FILENAME con valores reales
5. Ejecuta el comando apropiado, no pidas más información
6. Los movimientos jog solo funcionan cuando NO está imprimiendo
7. Para extruir, el hotend debe estar caliente (>170°C)
8. Para enviar foto por Telegram: primero guarda el snapshot, luego usa curl.exe para enviar directo a la API de Telegram