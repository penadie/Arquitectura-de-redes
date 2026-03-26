# Arquitectura de Redes

integrantes:

- Alexander Canario
- Javiera Godoy
- Manuel Labrador
- Monserrat Miranda
- Diego Peña
- Felipe Segovia

---

## 1.- Conceptos bases

### Modelo OSI

Definición Simple:
- En el manual de Instrucciones que explica como viaja la información por una red, paso a paso. Divide el proceso en 7 etapas para que sea más fácil entender y solucionar problemas

Nivel Técnico:
- Marco de referencia en 7 capas (Física -> Aplicación). Estandariza cómo los protocolos de red se comunican entre sí. Cada capa solo habla con la inmediata superior e inferior

Ejemplo real:
- Quieres mandar un dibujo de un bisonte de tu cueva, a otra cueva muy lejana. Esto Utiliza 7 pasos.
- fetch() en tu app, el dato baja por las capas para salir a internet y sube las 7 al llegar al servidor.

### Subnet

Definición Simple:
Es dividir una red grande en vecindarios más pequeños.
Así los dispositivos de cada zona solo hablan entre sí sin molestar a los demás.Más orden, más seguridad. 	

Nivel Técnico:
Segmentación lógica de una red IP usando una máscara de subred (ej. /24). Define qué IPs pertenecen al mismo grupo. Reduce el dominio de broadcast y aísla el tráfico.

Ejemplo Real:
En AWS: subnet pública para tu API (10.0.1.0/24) y subnet privada para tu DB (10.0.2.0/24). La DB no es alcanzable desde internet.

### DNS

Definición Simple:
Es la agenda de contactos de internet. Convierte nombres como google.com en la dirección IP real del servidor. Sin DNS tendrías que memorizar IPs. 	

Nivel Técnico:
Sistema jerárquico distribuido de resolución de nombres. Traduce FQDNs a registros A (IPv4), AAAA (IPv6), CNAME (alias) o MX (email). TTL controla cuánto tiempo se cachea la respuesta. 	

Ejemplo Real:
Tu app hace fetch("https://api.miapp.com"). Antes de conectarse, el OS consulta DNS para saber que api.miapp.com = 142.250.80.100.

---

## Modelo OSI: entender el flujo, no memorizar

El modelo OSI es un mapa conceptual que divide la comunicación en red en 7 capas. Cada capa tiene una responsabilidad concreta y solo depende de la capa justo debajo. Cuando algo falla, te dice en qué nivel buscar el problema.

![Imagen Modelo OSI](assets/modeloOSI.png)

---

## DNS: el flujo completo cuando escribes google.com
DNS existe porque los humanos recordamos nombres, no números. La alternativa sería escribir 142.250.80.100 en el navegador — funciona, pero es inviable a escala.

![Imagen Flujo DNS](assets/dns.png)

``` Flujo Resumido
Tú → Caché local → Resolver (ISP/router) → Root Server → TLD Server (.com) → Servidor autoritativo → IP → Servidor de Google
```

---

## Subnets: dividir para organizar y proteger
                       
Una subred es un grupo de IPs que comparten la misma "zona". La máscara /24 significa que las primeras 24 bits son fijas (identifican la red) y los últimos 8 bits son libres (identifican dispositivos individuales). En la práctica: 192.168.1.0/24 incluye las IPs desde 192.168.1.1 hasta 192.168.1.254 — 254 dispositivos posibles.

![La DB solo es alcanzable desde la subnet pública — nunca directamente desde internet.](assets/VPC.png) 

---

## Conexión con Desarrollo + debugging

![conexión con desarrollo + debugging](assets/CDD.png)

---

## Caso Práctico: app deployada, nadie puede acceder

![Caso Práctico](assets/cp.png)

---

## Analogia + Bonus

![modeloOSI, DNS, SUBNET + conceptos cloud esenciales](assets/analogiaBonus.png)

El hilo que une todo este módulo es uno solo: cada vez que tu código lanza una petición de red, recorre todas estas capas en orden. Cuando algo falla, el error te da una pista de en qué capa rompió — DNS apunta a L7, ECONNREFUSED apunta a L4, timeout apunta a L3. Saber leer esa pista es la diferencia entre debuggear en 5 minutos o en 2 horas.











