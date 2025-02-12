# Implementación de Red Doméstica para Anita Pérez y su familia

## Resumen
Este documento describe el diseño e implementación de una red doméstica para la familia de Anita Pérez, garantizando el acceso estable y seguro a Netflix desde sus dispositivos. La implementación se realizó mediante **CISCO Packet Tracer**, aplicando conceptos de redes, topologías, arquitecturas, servicios y protocolos. Se presentan los procedimientos seguidos, los retos enfrentados y las soluciones adoptadas.

## Introducción
El acceso a servicios de streaming en el hogar requiere una infraestructura de red eficiente. Este proyecto tiene como objetivo diseñar y configurar una red doméstica con conectividad inalámbrica, asegurando estabilidad y seguridad en la conexión a Netflix. Se utilizó **CISCO Packet Tracer** para simular y verificar el correcto funcionamiento de la red.

---

## Elementos de la Red

### **Dispositivos finales**
Estos dispositivos representan los equipos que utilizarán los miembros de la familia para acceder a Netflix y otros servicios en línea.

- **Laptop-PT**: Dispositivo portátil utilizado para navegar en Internet y acceder a servicios de streaming. Se conecta de forma inalámbrica a la red WiFi proporcionada por el router WRT300N.
- **PC-PT**: Computadora de escritorio conectada a la red por cable Ethernet. Se utiliza para tareas de mayor rendimiento y también permite acceder a servicios en línea.
- **SMARTPHONE-PT**: Dispositivo móvil que se conecta a la red WiFi para navegar por Internet y utilizar aplicaciones como Netflix.

<div align="center">
    <img src="https://github.com/user-attachments/assets/5e0f8e5c-d150-4d85-9073-d59baa61a08d" width="400" height="250">
</div>

### **Dispositivos de red**
Los dispositivos de red gestionan la conectividad y garantizan una comunicación eficiente entre los dispositivos finales e Internet.

- **WRT300N (Router Inalámbrico)**: Es el núcleo de la red doméstica, proporcionando conectividad inalámbrica y cableada. Administra las conexiones WiFi y distribuye direcciones IP a los dispositivos mediante el protocolo **DHCP**. También dirige el tráfico de red hacia Internet a través del módem.
- **Server-PT (Servidor DNS y DHCP)**: Se encarga de asignar dinámicamente direcciones IP a los dispositivos que se conectan a la red. Además, actúa como servidor **DNS**, resolviendo direcciones web como `www.netflix.com` en direcciones IP comprensibles para la red.
- **Cable-Modem-PT (Conexión a Internet)**: Simula el módem que proporciona acceso a Internet, conectando la red doméstica con la **Cloud-PT** (red WAN).
- **Cloud-PT (Simulación de la Red WAN)**: Representa la red de Internet externa, permitiendo que los dispositivos de la red doméstica accedan a páginas web y servicios en línea como Netflix.

---

## Tipos de Redes

Para la implementación de la red doméstica de Anita Pérez, se utilizó una combinación de diferentes tipos de redes para garantizar conectividad eficiente y estable.

### **Red de Área Local Inalámbrica (WLAN)**
La red principal dentro del hogar es una **WLAN (Wireless Local Area Network)**, que permite la conexión de los dispositivos finales (laptops y smartphones) sin necesidad de cables. El **router WRT300N** es el encargado de gestionar esta red y distribuir la señal WiFi a los dispositivos.

### **Red de Área Local (LAN)**
Además de la conexión inalámbrica, algunos dispositivos como la **PC-PT** están conectados a la red mediante **cable Ethernet**. Esto forma una **LAN (Local Area Network)**, que ofrece mayor estabilidad y velocidad en comparación con WiFi.

### **Red de Área Amplia (WAN)**
El acceso a Internet se realiza a través de una **WAN (Wide Area Network)**, representada en la simulación por la **Cloud-PT**. La WAN conecta la red doméstica con los servidores de Netflix y otros servicios en línea a través del **Cable-Modem-PT**, que simula la conexión con un proveedor de Internet (ISP).

---

## **Topología de la Red**

Para la implementación de la red doméstica de Anita Pérez, se utilizó una **topología en árbol**, que proporciona una estructura organizada y eficiente para la distribución de la conexión.

### **Descripción de la topología en árbol**
La **topología en árbol** combina características de la **topología en estrella** y la **topología jerárquica**, donde un dispositivo central (el **router WRT300N**) actúa como nodo principal y distribuye la conexión a los demás dispositivos. 

<div align="center">
    <img src="https://github.com/user-attachments/assets/7fca0aa8-0009-4800-9b03-fc50ebad4f40" width="400" height="250">
</div>

---

## **Arquitecturas y Servicios**
Los siguientes servicios de red se configuraron para optimizar el funcionamiento:

- **DNS (Sistema de Nombres de Dominio):** Traducción de `www.netflix.com` a direcciones IP.
- **DHCP (Protocolo de Configuración Dinámica de Host):** Asignación automática de direcciones IP.

---

## **Metodología**

### **Configuración del Router WRT300N**
- Creación de un **SSID** para la WLAN.
- Activación de **DHCP** para asignación dinámica de IPs.

### **Configuración del Servidor**
- Implementación del servicio **DNS** para resolver `www.netflix.com`.
- Activación del servicio **DHCP**.

<div align="center">
    <img src="https://github.com/user-attachments/assets/954f45e8-01fb-4f95-ac20-17de538106b8" width="400" height="250">
</div>

---

## **Pruebas y Verificación**
- Comprobación de conectividad entre dispositivos y router.
- Validación de resolución **DNS** accediendo a `www.netflix.com` en un navegador de Packet Tracer.
- Verificación de asignación correcta de **IPs** mediante **DHCP**.
- **Modificación de la interfaz web**: Se accedió al código HTML de la página de Netflix desde el servidor (*Server-PT*) para analizar su estructura y realizar ajustes en la presentación de ciertos elementos al momento de ingresar a la página.

---

## **Resultados y Discusión**
Durante la implementación se identificaron los siguientes retos:

- **Configuración del servidor DNS:** Inicialmente, la resolución de nombres no funcionaba correctamente. Se solucionó verificando la configuración del servidor y asegurando que las direcciones IP asignadas correspondieran a la tabla de nombres de dominio.
- **Conectividad de la red inalámbrica:** Se presentaron problemas de conectividad en ciertos dispositivos debido a una configuración incorrecta del SSID y parámetros de seguridad. Se resolvió asegurando que todos los dispositivos estuvieran correctamente configurados para conectarse a la red.

---

## **Conclusiones**
Se logró diseñar e implementar una red doméstica funcional y estable, permitiendo la conexión a Netflix sin interrupciones. La simulación en **CISCO Packet Tracer** validó el correcto funcionamiento de la configuración de dispositivos, servicios y protocolos.

---

## **Referencias**
1. CISCO Packet Tracer Documentation.  
2. Material de clase sobre redes y protocolos.  
3. "Crear una simple red en Cisco Packet Tracer", NetAcad. [En línea]. Disponible en: https://www.netacad.com/learning-collections/cisco-packet-tracer.com/  
4. Código Electrónica, 23 de julio de 2023. [En línea]. Disponible en: https://codigoelectronica.com/  

**Autores:**  
**María José García Castañeda**  
**Juan Diego Rojas Espitia**  
**Santiago Torres Porras** 