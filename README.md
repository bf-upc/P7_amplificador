# P7 — Amplificador de Audio con ESP32-S3

> Pràctica 7 · Sistemes Encastats · Universitat Politècnica de Catalunya (UPC)

## Descripció

Aquesta pràctica implementa la **reproducció d'àudio en format AAC des de memòria de programa (PROGMEM)** sobre la placa **ESP32-S3-DevKitC-1**. El firmware carrega un fitxer AAC incrustat al binari i el reprodueix en temps real a través d'una sortida I2S cap a un amplificador extern, fent servir la biblioteca [ESP8266Audio](https://github.com/earlephilhower/ESP8266Audio).

## Objectius

- Emmagatzemar i reproduir àudio AAC directament des de la memòria flash del microcontrolador (sense SD ni xarxa).
- Configurar el perifèric I2S de l'ESP32-S3 per enviar àudio digital a un amplificador extern.
- Entendre el cicle de vida d'un generador d'àudio: inicialització, bucle de decodificació i aturada.
- Practicar amb PlatformIO i el framework Arduino sobre hardware ESP32-S3.

## Maquinari necessari

| Component | Descripció |
|---|---|
| ESP32-S3-DevKitC-1 | Microcontrolador principal |
| Amplificador I2S (p. ex. MAX98357A) | Amplificació del senyal de so |
| Altaveu (4–8 Ω) | Transductor de sortida |
| Cables Dupont | Connexions |

## Connexions de hardware

| ESP32-S3 GPIO | Amplificador I2S | Descripció |
|---|---|---|
| **GPIO 1** | BCLK | Rellotge de bits I2S |
| **GPIO 2** | LRC / LRCLK | Rellotge de canal (word select) |
| **GPIO 4** | DIN | Dades d'àudio I2S |
| 3.3 V | VDD | Alimentació |
| GND | GND | Massa |

## Estructura del projecte

```
P7_amplificador/
├── include/
│   └── sampleaac.h       # Fitxer AAC incrustat com a array PROGMEM
├── lib/                  # Biblioteques locals del projecte
├── src/
│   └── main.cpp          # Codi font principal
├── test/                 # Tests unitaris
└── platformio.ini        # Configuració de PlatformIO
```

## Configuració — `platformio.ini`

```ini
[env:esp32-s3-devkitc-1]
platform      = espressif32
board         = esp32-s3-devkitc-1
framework     = arduino
monitor_speed = 115200

lib_deps =
    earlephilhower/ESP8266Audio @ ^1.9.7
```

## Dependències

- **PlatformIO** (extensió per VS Code o CLI)
- **ESP8266Audio ≥ 1.9.7** — instal·lada automàticament per PlatformIO

## Instal·lació i compilació

```bash
# 1. Clona el repositori
git clone https://github.com/bf-upc/P7_amplificador.git
cd P7_amplificador

# 2. Compila i carrega el firmware (amb la placa connectada per USB)
pio run --target upload

# 3. Obre el monitor sèrie
pio device monitor --baud 115200
```

## Com funciona

### 1. Inicialització (`setup`)
- Es crea un `AudioFileSourcePROGMEM` apuntant a l'array `sampleaac` definit a `include/sampleaac.h`. L'àudio viu enterament a la memòria flash, sense necessitat de targeta SD ni connexió de xarxa.
- Es configura la sortida I2S amb els pins **BCLK → GPIO 1**, **LRC → GPIO 2**, **DOUT → GPIO 4**.
- El guany de sortida s'estableix a `0.125` per evitar saturació.
- S'inicia el descodificador AAC (`AudioGeneratorAAC`).

### 2. Bucle de reproducció (`loop`)
- Mentre `aac->isRunning()` retorni `true`, es crida `aac->loop()` a cada iteració, que descodifica un fragment AAC i l'envia per I2S.
- Quan el flux s'esgota, `aac->loop()` retorna `false`, s'atura el generador i es mostra el missatge `"Reproducción finalizada."` pel port sèrie.

```
Flash (sampleaac.h)
      │
      ▼
AudioFileSourcePROGMEM
      │
      ▼
AudioGeneratorAAC  ──►  AudioOutputI2S  ──►  Amplificador  ──►  Altaveu
```

## Paràmetres configurables

| Constant | Valor per defecte | Descripció |
|---|---|---|
| `I2S_BCLK` | `1` | GPIO del rellotge de bits |
| `I2S_LRC` | `2` | GPIO del rellotge de canal |
| `I2S_DOUT` | `4` | GPIO de dades |
| `SetGain` | `0.125` | Guany de sortida (0.0 – 4.0) |

## Autors

Desenvolupat per l'equip **bf-upc** com a part de les pràctiques de l'assignatura de Sistemes Encastats a la UPC.

## Llicència

Aquest projecte té finalitat acadèmica. Per a qualsevol altre ús, consulta amb els autors.