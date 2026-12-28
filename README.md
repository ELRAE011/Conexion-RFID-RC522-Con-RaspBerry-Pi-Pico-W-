# Lector RFID con Raspberry Pi Pico W y Java

Lee tarjetas RFID con una Raspberry Pi Pico W y envía su número por wifi a una aplicación en Java. Proyecto universitario de 2023.

```mermaid
flowchart LR
    A[Tarjeta RFID] -->|radio| B[Lector RC522]
    B -->|SPI| C[Raspberry Pi Pico W]
    C -->|wifi, puerto 8080| D[Aplicación Java]
```

La Pico funciona como servidor: espera a que Java se conecte y le manda el número (UID) de cada tarjeta que detecta.

## Material

- Raspberry Pi Pico W con MicroPython
- Lector RFID RC522 y una tarjeta o llavero compatible
- Computadora con Java 21 o posterior, en la misma red wifi

## Conexiones

| RC522 | Pico W |
|---|---|
| SDA (CS) | GP1 |
| SCK | GP2 |
| MOSI | GP3 |
| MISO | GP4 |
| RST | GP0 |
| 3.3V | 3V3 |
| GND | GND |

El lector trabaja con 3.3 V. No lo conectes a 5 V.

## Archivos

| Archivo | Para qué sirve |
|---|---|
| `mfrc522.py` | Biblioteca que controla el lector |
| `pruebaRFID.py` | Prueba el lector sin usar wifi |
| `conexionNet.py` | Conecta la Pico al wifi y envía las lecturas |
| `PruebaRFID_JAVA/` | Aplicación que recibe y muestra las lecturas (NetBeans) |

## Cómo usarlo

1. Copia `mfrc522.py` a la Pico y ejecuta `pruebaRFID.py`. Al acercar una tarjeta debe aparecer su UID.
2. En `conexionNet.py`, escribe el nombre y la contraseña de tu wifi en `ssid` y `password`.
3. Para conocer la IP de la Pico, agrega `print(sta_if.ifconfig()[0])` después de `print("Conexión WiFi establecida.")`.
4. Ejecuta `conexionNet.py` en la Pico.
5. En `PruebaRFID.java`, escribe esa IP en `serverIP` y ejecuta el programa.

Al acercar una tarjeta, Java muestra:

```
Tarjeta detectada! UID: 1234567890
```

## Límites

Es un prototipo para aprender. Los datos viajan sin cifrar y el UID de una tarjeta se puede copiar, así que no debe usarse solo como medida de seguridad. No subas tu contraseña de wifi al repositorio.
