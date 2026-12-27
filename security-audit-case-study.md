# Security Audit Case Study — E-Commerce Company

**Author:** Ramón González Balcarce
**Type:** Authorized external security audit
**Date:** December 2026
**Status:** Report delivered to the owner, remediation pending verification

---

## Executive summary

A small e-commerce company had just rebuilt its website on a modern cloud platform. The new site was fast, static, and well configured. The owner was confident the business was secure.

He was half right.

During the audit I found that the old hosting server was still online. The previous store, its admin login, its FTP service, and its database port were all reachable from the internet through a forgotten subdomain. The company had moved, but it had left the old house unlocked — with the database inside.

I did not access any system, download any data, or modify anything. This report documents what an external attacker could see, why it matters, and how to close it.

## Scope and rules of engagement

- Written authorization from the owner before testing
- External enumeration only: DNS, subdomains, ports, services, versions
- No exploitation, no credential attacks against production, no data extraction
- Findings reported privately to the owner with remediation priorities

## Methodology

1. **Reconnaissance** — DNS records, subdomains, mail records (MX, SPF, DMARC), certificate and hosting fingerprinting.
2. **Surface enumeration** — Open ports, running services, and exact software versions on every reachable host.
3. **Vulnerability correlation** — Each version checked against official vendor security advisories.
4. **Risk analysis** — Findings ranked by real-world exploitability, not just severity scores.
5. **Reporting** — Evidence, impact, and a verification plan for after remediation.

## Findings

| # | Finding | Severity | Impact |
|---|---------|----------|--------|
| 1 | Database port exposed to the internet | High | Automated scanners test weak and leaked credentials against exposed database ports at scale. The service required authentication, but the door should never have been public. |
| 2 | Legacy store still online | High | The previous WordPress/WooCommerce store remained reachable, including its admin login, through a forgotten subdomain pointing to the old server. |
| 3 | Store plugin missing a security patch | Medium | Installed version was one release behind a security update fixing a stored XSS that requires a contributor-level account. Not a direct break-in, but proof the legacy stack was unmaintained. |
| 4 | FTP service open | Medium | An unnecessary file-transfer door on the same server that hosts the legacy store files. |
| 5 | DMARC in monitoring mode | Low | Forged email from the company domain would not be blocked, enabling phishing against customers and suppliers. |

## What was done right

The new website itself was solid: static architecture, HTTPS with HSTS, security headers present, two-factor authentication on the platform account, and a single account member. The problem was never the new site. It was the forgotten one.

## Risk narrative

Internet-wide scanners do not choose targets. They sweep address ranges, fingerprint services and versions, and test credential lists against every login, FTP, and database door they find. This server presented three of those doors on one host, running software nobody was patching anymore. Every additional day online was free risk with no business benefit, because the store had already moved.

## Remediation plan

1. **Shut down the legacy hosting.** This single action closes findings 1–4.
2. **Remove the forgotten subdomain** from DNS.
3. **Move DMARC from monitoring to enforcement** (`p=none` → `p=quarantine` → `p=reject`).
4. **Verify closure** by re-scanning the old server address and confirming the subdomain no longer resolves.

## Lessons learned

- Migrating a website is not the same as decommissioning the old one.
- Forgotten subdomains are a map to forgotten infrastructure.
- A database port should answer to the application, never to the internet.
- Security posture is defined by the weakest system you still own, not the newest one you bought.

## Skills demonstrated

External reconnaissance, DNS and subdomain enumeration, service fingerprinting, vulnerability research and correlation, risk prioritization, and client reporting.

---

# Caso de estudio de auditoría de seguridad — Empresa de comercio electrónico

**Autor:** Ramón González Balcarce
**Tipo:** Auditoría externa de seguridad autorizada
**Fecha:** Diciembre 2026
**Estado:** Reporte entregado al dueño, remediación pendiente de verificación

## Resumen ejecutivo

Una empresa chica de comercio electrónico acababa de renovar su web en una plataforma moderna en la nube. El sitio nuevo era rápido, estático y estaba bien configurado. El dueño estaba seguro de que el negocio estaba protegido.

Tenía razón a medias.

Durante la auditoría encontré que el servidor de hosting viejo seguía en línea. La tienda anterior, su login de administrador, su servicio FTP y el puerto de su base de datos eran alcanzables desde internet por un subdominio olvidado. La empresa se había mudado, pero había dejado la casa vieja sin llave, con la base de datos adentro.

No accedí a ningún sistema, no bajé datos y no modifiqué nada. Este reporte documenta lo que un atacante externo podía ver, por qué importa y cómo cerrarlo.

## Alcance y reglas

- Autorización escrita del dueño antes de probar
- Solo enumeración externa: DNS, subdominios, puertos, servicios, versiones
- Sin explotación, sin ataques de credenciales contra producción, sin extracción de datos
- Hallazgos reportados en privado al dueño con prioridades de remediación

## Metodología

1. **Reconocimiento** — Registros DNS, subdominios, correo (MX, SPF, DMARC), certificados y huella del hosting.
2. **Enumeración de superficie** — Puertos abiertos, servicios y versiones exactas en cada host alcanzable.
3. **Correlación de vulnerabilidades** — Cada versión contra avisos oficiales de seguridad del fabricante.
4. **Análisis de riesgo** — Hallazgos ordenados por explotabilidad real, no solo por puntaje.
5. **Reporte** — Evidencia, impacto y plan de verificación posterior a la remediación.

## Hallazgos

| # | Hallazgo | Gravedad | Impacto |
|---|----------|----------|---------|
| 1 | Puerto de base de datos expuesto a internet | Alta | Los escáneres automáticos prueban credenciales débiles y filtradas contra puertos de base expuestos a gran escala. El servicio pedía autenticación, pero la puerta nunca debió ser pública. |
| 2 | Tienda vieja todavía en línea | Alta | La tienda anterior WordPress/WooCommerce seguía alcanzable, incluido su login de administrador, por un subdominio olvidado que apuntaba al servidor viejo. |
| 3 | Plugin de tienda sin parche de seguridad | Media | La versión instalada estaba una atrás de una actualización que corregía un XSS almacenado que requiere cuenta de colaborador o superior. No es entrada directa, pero prueba que el sistema viejo no se mantenía. |
| 4 | Servicio FTP abierto | Media | Una puerta de transferencia de archivos innecesaria en el mismo servidor que guarda los archivos de la tienda vieja. |
| 5 | DMARC en modo monitoreo | Baja | Un correo falsificado desde el dominio de la empresa no sería bloqueado, habilitando phishing contra clientes y proveedores. |

## Lo que estaba bien hecho

La web nueva era sólida: arquitectura estática, HTTPS con HSTS, cabeceras de seguridad, doble factor en la cuenta de la plataforma y un único miembro. El problema nunca fue el sitio nuevo. Fue el olvidado.

## Narrativa de riesgo

Los escáneres de internet no eligen objetivos. Barren rangos de direcciones, identifican servicios y versiones, y prueban listas de credenciales contra cada login, FTP y base de datos que encuentran. Este servidor presentaba tres de esas puertas en un solo host, con software que nadie actualizaba. Cada día extra en línea era riesgo gratis sin beneficio, porque la tienda ya se había mudado.

## Plan de remediación

1. **Apagar el hosting viejo.** Esta sola acción cierra los hallazgos 1 a 4.
2. **Eliminar el subdominio olvidado** del DNS.
3. **Pasar DMARC de monitoreo a bloqueo** (`p=none` → `p=quarantine` → `p=reject`).
4. **Verificar el cierre** reescaneando la dirección del servidor viejo y confirmando que el subdominio ya no resuelve.

## Lecciones aprendidas

- Migrar una web no es lo mismo que dar de baja la vieja.
- Los subdominios olvidados son un mapa a la infraestructura olvidada.
- El puerto de una base de datos debe responder a la aplicación, nunca a internet.
- La postura de seguridad la define el sistema más débil que todavía tenés, no el más nuevo que compraste.

## Habilidades demostradas

Reconocimiento externo, enumeración DNS y de subdominios, identificación de servicios, investigación y correlación de vulnerabilidades, priorización de riesgo y reporte a cliente.
