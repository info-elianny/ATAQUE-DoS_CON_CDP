# 🛡️ Ataque DoS con el Protocolo CDP

📹 [Video demostración](https://youtu.be/ayDn1lWABpM) | 📂 [Repositorio](https://github.com/info-elianny/ATAQUE-DoS_CON_CDP)

---

## 📌 Objetivo del Laboratorio

Demostrar cómo el envío masivo de paquetes CDP falsos puede afectar el funcionamiento de un dispositivo Cisco, permitiendo observar el impacto que este tipo de ataque puede tener sobre los recursos y la disponibilidad de la red.

---

## 🎯 Objetivo del Script

Generar y enviar **tramas CDP falsas** con nombres de dispositivos aleatorios para forzar al switch a crear múltiples entradas en su tabla de vecinos CDP, con el fin de **consumir recursos de memoria y procesamiento** del dispositivo objetivo.

---

## ⚙️ Requisitos

### Hardware y Software

- Un equipo que actuará como **atacante** (Kali Linux)
- Un **switch o router Cisco** con CDP habilitado
- Todos los dispositivos en la **misma red local**
- **Python 3** instalado
- Biblioteca **Scapy** instalada
- Permisos de **administrador (root)** para ejecutar el script
- Una interfaz de red con acceso al dispositivo Cisco objetivo

### Instalación de dependencias

```bash
pip install scapy
```

---

## 🔧 Parámetros Utilizados

| Parámetro | Descripción |
|-----------|-------------|
| Interfaz de red | Adaptador desde el cual se realizará el ataque |
| Intervalo entre paquetes | Tiempo en segundos entre cada trama CDP enviada |
| Nombre de dispositivo aleatorio | Identificador generado automáticamente para simular múltiples dispositivos |
| MAC de origen aleatoria | Dirección MAC generada automáticamente para cada trama |
| Dirección multicast CDP | MAC destino de las tramas CDP (`01:00:0c:cc:cc:cc`) |
| Información CDP falsa | Datos incluidos en cada mensaje: nombre, puerto y capacidades |

---

## 🚀 Cómo Ejecutar el Script

```bash
sudo python3 dos_cdp.py
```

> ⚠️ **Debe ejecutarse con permisos root (sudo)**

---

## 📋 Funcionamiento del Script

**Paso 1:** El script comprueba que el usuario tenga permisos de administrador (root), ya que el envío de tramas de red requiere privilegios elevados.

**Paso 2:** Se solicita la **interfaz de red** y el **intervalo de tiempo** entre cada paquete CDP.

**Paso 3:** El script genera **mensajes CDP falsos** con nombres de dispositivos aleatorios para simular múltiples vecinos Cisco en la red.

**Paso 4:** Construye tramas Ethernet completas con **MACs de origen aleatorias** y la dirección multicast CDP como destino.

**Paso 5:** Envía continuamente las tramas CDP falsas a través de la interfaz seleccionada, forzando al switch a registrar nuevas entradas en su tabla de vecinos y aumentando el consumo de recursos.

**Paso 6:** Durante la ejecución, se muestra en pantalla la cantidad de tramas enviadas para monitorear el progreso del ataque.

---

## 📸 Capturas de Pantalla

### Topología de Red
![Topología de Red](images/image2.png)

### Configuración de la red
![Configuración de la red](images/image3.png)

### Tabla CDP con "show cdp neighbors" antes del ataque
![Tabla CDP antes del ataque](images/image4.png)

### Ataque corriendo - envío de CDP falsos
![Ataque corriendo](images/image5.png)

### Tabla CDP llenándose durante el ataque
![Tabla CDP durante el ataque](images/image6.png)

### Tabla CDP después del ataque
![Tabla CDP después del ataque](images/image7.png)

### Impacto en el dispositivo
![Impacto en el dispositivo](images/image8.png)

### Evidencia final
![Evidencia final](images/image10.png)

---

## 🌐 Documentación de la Red

| Dispositivo | Interfaz | Dirección IP | Máscara de Red |
|-------------|----------|--------------|----------------|
| R-1 | e0/0 | 6.6.1.1 | 255.255.255.0 |
| SW-1 | ---- | ----- | ----- |
| Kali Linux (Atacante) | e1 | 6.6.1.11 | 255.255.255.0 |
| Windows 7 (Víctima) | e0 | No se usó | No se usó |
| Cloud | net | 192.168.206.135 | 255.255.255.0 |

---

## 🛡️ Contramedidas para Mitigar el Ataque

### 1. Deshabilitar CDP en puertos de acceso
Desactivar el protocolo CDP únicamente en los puertos donde se conectan hosts, impidiendo que el switch procese cualquier mensaje CDP que llegue por esos puertos.

```
SW(config-if)# no cdp enable
```

### 2. Deshabilitar CDP globalmente
Desactivar CDP en todos los puertos del switch simultáneamente, eliminando por completo la capacidad del dispositivo de enviar o recibir mensajes CDP si no se está usando.

```
SW(config)# no cdp run
```

### 3. Limitar el rate de CDP con Storm Control
Función que monitorea el volumen de tráfico broadcast y multicast por puerto. Cuando supera el umbral definido, el switch apaga el puerto automáticamente para proteger los recursos del dispositivo.

---

> ⚠️ **Este script es únicamente con fines educativos y de investigación en entornos controlados.**
> ⚠️ **BY: Elianny**
