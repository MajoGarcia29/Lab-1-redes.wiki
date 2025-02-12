# Implementación de Red Doméstica para Anita Pérez y su familia

## Resumen
Este documento describe el diseño e implementación de una red doméstica para la familia de Anita Pérez, garantizando el acceso estable y seguro a Netflix desde sus dispositivos. La implementación se realizó mediante **CISCO Packet Tracer**, aplicando conceptos de redes, topologías, arquitecturas, servicios y protocolos. Se presentan los procedimientos seguidos, los retos enfrentados y las soluciones adoptadas.

## Introducción
El acceso a servicios de streaming en el hogar requiere una infraestructura de red eficiente. Este proyecto tiene como objetivo diseñar y configurar una red doméstica con conectividad inalámbrica, asegurando estabilidad y seguridad en la conexión a Netflix. Se utilizó **CISCO Packet Tracer** para simular y verificar el correcto funcionamiento de la red.

## Elementos de la Red
La red se conforma de los siguientes dispositivos:

### Dispositivos finales
- **Laptop-PT**
- **PC-PT**
- **SMARTPHONE-PT**

### Dispositivos de red
- **WRT300N** (Router Inalámbrico)
- **Server-PT** (Servidor para DNS y DHCP)
- **Cable-Modem-PT** (Conexión a Internet)
- **Cloud-PT** (Simulación de la red WAN)

## Tipos de Redes
Se configuró una **WLAN (Red de Área Local Inalámbrica)** para la conectividad inalámbrica de los dispositivos.

## Topología de la Red
Se implementó una **topología en árbol**, con el router WRT300N como nodo central, permitiendo la conexión entre los dispositivos y el servidor.

## Arquitecturas y Servicios
Los siguientes servicios de red se configuraron para optimizar el funcionamiento:

- **DNS (Sistema de Nombres de Dominio):** Traducción de `www.netflix.com` a direcciones IP.
- **DHCP (Protocolo de Configuración Dinámica de Host):** Asignación automática de direcciones IP.

## Protocolos y Modelos
La configuración de la red sigue el modelo **TCP/IP**, utilizando:

- **Protocolo IP (Internet Protocol):** Identificación y direccionamiento de dispositivos.
- **Protocolo TCP (Transmission Control Protocol):** Transmisión confiable de datos.

## Metodología

### Configuración del Router WRT300N
- Creación de un **SSID** para la WLAN.
- Activación de **DHCP** para asignación dinámica de IPs.

### Configuración del Servidor
- Implementación del servicio **DNS** para resolver `www.netflix.com`.
- Activación del servicio **DHCP**.

### Pruebas y Verificación
- Comprobación de conectividad entre dispositivos y router.
- Validación de resolución **DNS** accediendo a `www.netflix.com` en un navegador de Packet Tracer.
- Verificación de asignación correcta de **IPs** mediante **DHCP**.
- Modificación de la interfaz web: Se accedió al código HTML de la página de Netflix desde el servidor(ServerPT) para analizar su estructura y realizar ajustes en la presentación de ciertos elementos al momento de ingresar a la pagina.

## Resultados y Discusión
Durante la implementación se identificaron los siguientes retos:

- **Configuración del servidor DNS:** Inicialmente, la resolución de nombres no funcionaba correctamente. Se solucionó verificando la configuración del servidor y asegurando que las direcciones IP asignadas correspondieran a la tabla de nombres de dominio.
- **Conectividad de la red inalámbrica:** Se presentaron problemas de conectividad en ciertos dispositivos debido a una configuración incorrecta del SSID y parámetros de seguridad. Se resolvió asegurando que todos los dispositivos estuvieran correctamente configurados para conectarse a la red.

## Conclusiones
Se logró diseñar e implementar una red doméstica funcional y estable, permitiendo la conexión a Netflix sin interrupciones. La simulación en **CISCO Packet Tracer** validó el correcto funcionamiento de la configuración de dispositivos, servicios y protocolos.

## Referencias
[1] CISCO Packet Tracer Documentation.
[2]Material de clase sobre redes y protocolos.
[3] "Crear una simple red en Cisco Packet Tracer", NetAcad. [En línea]. Disponible en: https://www.netacad.com/learning-collections/cisco-packet-tracer.com/  
[4] Código Electrónica, 23 de julio de 2023. [En línea]. Disponible en: https://codigoelectronica.com/

