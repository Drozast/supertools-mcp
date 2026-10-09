---
name: subdominios
description: Publica una aplicación que corre en un VPS de Supertools en una dirección <nombre>.supertools.cl con HTTPS, y administra esos subdominios. Úsala cuando el usuario quiera "ponerle dirección", "publicar mi app", "que se vea en internet" o pida crear, listar o borrar un subdominio de su VPS.
---

# Subdominios de un VPS

`create_subdomain` deja `<nombre>.supertools.cl`, con HTTPS, apuntando a un puerto de **su VPS**. No es lo mismo que
`create_site` (que publica una página estática en hosting): aquí la aplicación corre en su propio servidor.

## Antes de crear

1. La aplicación ya debe estar **escuchando** en un puerto y responder por dentro del VPS (`curl localhost:PUERTO`
   con `vps_run_command`). Si no, el subdominio saldría roto. Usa la skill `vps` para dejarla lista.
2. El VPS debe estar **encendido** (`get_vps`).
3. Elige el nombre con la persona: de 3 a 30 letras minúsculas, números o guiones, parecido a su negocio
   (`mi-app`, no `test1`). **Siempre** pasa por `check_subdomain` primero: revisa formato, nombres reservados, otros
   clientes y el DNS real. Si está ocupado, ofrece dos o tres alternativas; no le agregues números al azar.
4. `list_subdomains` muestra los que ya tiene y el máximo permitido por VPS.

## Crear

`create_subdomain` con el VPS, el nombre y el puerto (1 a 65535, nunca el 22). Después ábrelo con `curl -sI https://nombre.supertools.cl`
para comprobar que responde, y entrégale la dirección completa (`https://...`). El certificado HTTPS puede tardar
un momento en activarse la primera vez: si falla de inmediato, espera un minuto y reintenta una sola vez.

## Borrar

`delete_subdomain` quita la dirección y deja el nombre libre; **no toca la aplicación** del VPS. Pide confirmación
mostrando cuál se va a borrar y recién entonces manda `confirm: true`. Nunca borres uno que no nombró.

## Cuando algo falla

- "No tienes ese permiso": la conexión no incluye "Crear y borrar subdominios". Que lo cambie en
  https://supertools.cl/dashboard/hosting/mcp.
- Llegó al máximo: díselo y ofrécele borrar uno que ya no use (preguntando cuál).
- La dirección responde error 502: casi siempre la aplicación no está escuchando en ese puerto; vuelve al paso 1.
