# # # Documentación del Laboratorio: Implementación de Red Doméstica para Anita Pérez

## Introducción
Este documento describe el desarrollo de una red doméstica para Anita Pérez y su familia, permitiéndoles acceder a Netflix desde sus computadoras personales y teléfonos celulares. La implementación se realizó utilizando **CISCO Packet Tracer** y se documentan los elementos de red, tipos de redes, topologías, arquitecturas, servicios y protocolos utilizados.

## Objetivo
Diseñar e implementar una red doméstica eficiente que garantice el acceso estable y seguro a Netflix para todos los dispositivos de la familia de Anita Pérez.

## Elementos de la Red
Para la configuración de la red se utilizaron los siguientes dispositivos y elementos:

### Dispositivos finales:
- Laptop-PT
- PC-PT
- SMARTPHONE-PT

### Dispositivos de red:
- **WRT300N** (Router Inalámbrico)
- **Server-PT** (Servidor para DNS y DHCP)
- **Cable-Modem-PT** (Conexión a Internet)
- **Cloud-PT** (Simulación de la red WAN)

## Tipos de Redes
Se configuró una **WLAN (Red de Área Local Inalámbrica)** para proporcionar conectividad vía WiFi a los dispositivos de la familia.

## Topología de la Red
Se utilizó una **topología en árbol**, donde el router WRT300N actúa como nodo central, distribuyendo la conexión a los dispositivos finales y al servidor de red.

## Arquitecturas y Servicios
Para facilitar la navegación en Netflix, se implementaron los siguientes servicios de red:

- **DNS (Sistema de Nombres de Dominio):** Traduce la dirección `www.netflix.com` en direcciones IP.
- **DHCP (Protocolo de Configuración Dinámica de Host):** Asigna direcciones IP automáticamente a los dispositivos.

## Protocolos y Modelos
Se utilizó el modelo **TCP/IP**, el cual define los protocolos de comunicación en la red. Dentro de este modelo, se emplearon:

- **Protocolo IP (Internet Protocol):** Para la identificación y dirección de los dispositivos.
- **Protocolo TCP (Transmission Control Protocol):** Para la transmisión fiable de datos.

## Desarrollo de la Solución

### 1. Configuración del Router WRT300N
- Se estableció un **SSID** para la WLAN.
- Se activó **DHCP** para la asignación de direcciones IP dinámicas.

### 2. Configuración del Servidor
- Se implementó el servicio **DNS** para resolver `www.netflix.com`.
- Se activó **DHCP** para gestionar direcciones IP.

### 3. Pruebas y Verificación
- Se verificó la conectividad entre los dispositivos y el router.
- Se probó la resolución **DNS** accediendo a `www.netflix.com` desde un navegador en Packet Tracer.
- Se comprobó la asignación correcta de direcciones **IP** mediante **DHCP**.

## Desafíos y Soluciones
Algunos de los retos encontrados durante la implementación fueron:

- **Configuración del servidor DNS:** Se solucionó verificando la correspondencia entre nombres de dominio y direcciones IP.
- **Conectividad de la red inalámbrica:** Se optimizó ajustando los parámetros del router.

## Conclusiones
La implementación de la red doméstica permitió garantizar una conexión estable y eficiente para la navegación en Netflix. Se logró una configuración funcional en **CISCO Packet Tracer** aplicando conocimientos sobre redes, topologías y protocolos.

## Referencias
- **CISCO Packet Tracer Documentation**
- **Material de clase sobre redes y protocolos**
- **Guías de configuración de dispositivos en curso Getting started with Packet Tracer**
- **O. (2023, julio 23). "Crear una simple red en Cisco Packet Tracer," Código Electrónica. [Online]. Available: https://codigoelectronica.com/**