# Proyecto Daemon

# SNAPSHOT 0.1

**Versión:** 0.1  
**Estado:** Congelado  
**Fecha:** (completar al congelar)  
**Autor:** José Mauricio

---

# 1. Propósito

Este Snapshot representa una fotografía del estado de Proyecto Daemon al finalizar su etapa fundacional.

Su objetivo es preservar el contexto histórico del proyecto en este momento.

No reemplaza la documentación técnica ni deberá utilizarse para describir el estado actual del proyecto.

Toda evolución posterior se registrará mediante nuevos Snapshots.

---

# 2. Estado del Proyecto

Al momento de congelar este Snapshot:

- existe un repositorio Git inicial;
- se definió la organización documental del proyecto;
- se establecieron los principios metodológicos;
- la arquitectura técnica aún no fue diseñada;
- no existen prototipos físicos;
- no existen desarrollos de firmware;
- no existen aplicaciones desarrolladas.

Se considera finalizada la etapa fundacional.

---

# 3. Objetivo del Proyecto

Proyecto Daemon tiene como objetivo desarrollar una plataforma moderna de automatización residencial capaz de evolucionar durante muchos años sin depender de tecnologías específicas.

Hasta este momento se definieron como objetivos generales:

- automatizar la mayor cantidad posible de funciones de una vivienda;
- mantener independencia tecnológica;
- minimizar dependencias de fabricantes;
- evitar dependencias de servicios en la nube;
- priorizar mantenibilidad sobre soluciones rápidas;
- documentar las decisiones relevantes.

---

# 4. Decisiones Fundacionales

Al finalizar esta etapa quedaron establecidos los siguientes criterios generales:

## DEC-0001

La plataforma tendrá una arquitectura centralizada desde el punto de vista lógico.

---

## DEC-0002

La comunicación entre dispositivos podrá combinar tecnologías cableadas e inalámbricas según las necesidades de cada subsistema.

---

## DEC-0003

La arquitectura deberá permanecer independiente de tecnologías concretas.

---

## DEC-0004

Las decisiones relevantes deberán documentarse.

---

## DEC-0005

El proyecto evolucionará mediante iteraciones.

No se buscará una arquitectura perfecta antes de comenzar su construcción.

---

## DEC-0006

La metodología únicamente evolucionará cuando exista una necesidad técnica real.

---

# 5. Requisitos conocidos

Durante la etapa fundacional fueron identificados los siguientes requisitos generales.

## REQ-0001

La vivienda deberá continuar siendo utilizable ante la caída temporal del servidor central.

---

## REQ-0002

El sistema deberá funcionar sin depender de servicios en la nube.

---

## REQ-0003

La plataforma deberá permitir incorporar nuevas tecnologías sin rediseñar completamente la arquitectura.

---

## REQ-0004

El proyecto deberá mantener documentación suficiente para garantizar su continuidad.

---

# 6. Tecnologías estudiadas

Durante esta etapa fueron analizadas, entre otras, las siguientes tecnologías:

- Home Assistant
- MQTT
- HTTP REST
- ESP32
- Ethernet
- RS485
- Zigbee
- PLC
- PoE

El análisis realizado durante esta etapa no implica una selección definitiva.

---

# 7. Riesgos identificados

## RSK-0001

Dependencia excesiva del servidor central.

---

## RSK-0002

Agregar complejidad antes de tiempo.

---

## RSK-0003

Perder trazabilidad de las decisiones.

---

## RSK-0004

Quedar atado a una tecnología específica.

---

# 8. Próxima etapa

Con la etapa fundacional finalizada, el siguiente objetivo del proyecto consiste en diseñar la arquitectura técnica de la plataforma.

Las decisiones de implementación comenzarán a registrarse a partir del Documento de Arquitectura y de la documentación derivada.

---

# 9. Estado del Snapshot

Este documento representa únicamente el estado del proyecto al finalizar su etapa fundacional.

No deberá modificarse.

Los cambios posteriores quedarán registrados mediante nuevos Snapshots.

---

**Fin del documento**