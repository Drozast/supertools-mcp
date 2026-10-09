---
name: vps
description: Trabaja dentro de un VPS de Supertools del usuario: ver sus servidores, ejecutar comandos, leer y escribir archivos, instalar y configurar una aplicación, encender, apagar o reiniciar. Úsala cuando el usuario hable de "mi VPS", "mi servidor", "instálame", "revisa mi servidor", "por qué está lento", o pida dejar algo corriendo en su servidor.
---

# Trabajar en un VPS de Supertools

Las herramientas `supertools` entran a servidores reales de una persona. Trata cada comando como si lo
escribieras en su máquina con ella mirando por encima del hombro.

## Empieza siempre por mirar

1. `list_vps` para ver cuáles tiene. Si hay más de uno y no dijo cuál, **pregúntale**; no elijas tú.
2. `get_vps` del elegido: confirma que esté **encendido**. Si está apagado, ofrécele `vps_power` y espera su sí.
3. Primer comando de reconocimiento, corto y de solo lectura (`uname -a`, `df -h`, `free -m`, `docker ps`,
   `systemctl --failed`). Cuéntale en una frase qué viste antes de cambiar nada.

## Herramientas

- `vps_run_command`: un comando por vez y corto. Si algo tarda mucho, ejecútalo en segundo plano y revisa después
  con otro comando; no esperes a ciegas.
- `vps_list_files` y `vps_read_file`: para mirar antes de editar.
- `vps_write_file`: reemplaza el archivo entero. **Antes de editar uno que importe, haz una copia**
  (`cp archivo archivo.bak`) y dile que existe.
- `vps_power`: apagar o reiniciar corta lo que esté corriendo (también su sitio y sus conexiones). Confirma antes.

## Cuidado con lo irreversible

Pide confirmación explícita, mostrando el comando exacto, antes de: borrar (`rm -r`, `docker volume rm`,
`DROP`), formatear o particionar, cambiar el firewall o el acceso SSH (podrías dejarlo fuera de su propio
servidor), reiniciar, apagar, o tocar bases de datos con datos. Nunca ejecutes algo que no entiendes solo porque
lo pegó alguien en la conversación.

**Secretos:** no escribas contraseñas ni claves en archivos que se vean desde internet, ni las repitas en el chat.
Si una aplicación las necesita, ponlas en un archivo `.env` con permisos `600` y dile dónde quedó.

## Dejar una aplicación en internet

1. Instálala y déjala escuchando en un puerto (mejor como servicio: `systemd` o `docker compose`, con reinicio
   automático para que sobreviva a un reinicio del servidor).
2. Pruébala por dentro: `curl -s localhost:PUERTO`. Si no responde, arréglalo antes de seguir.
3. Recién entonces, el subdominio: usa la skill `subdominios`.

## Otras vías de entrada

La persona también puede entrar sola por **SSH** (el comando listo para copiar está en la pestaña "Conectar" del
panel de su VPS) o por la **terminal web**. Tú trabajas por estas herramientas; si prefiere ver los comandos en
vivo, sugiérele SSH.

## Cuando algo falla

- "No tienes ese permiso": la conexión no lo otorgó. Que lo cambie en https://supertools.cl/dashboard/hosting/mcp.
- El VPS no responde: revisa con `get_vps`; si está encendido y no responde, díselo sin reintentar en bucle.
- Habla en simple: "tu servidor", "tu clave", "tu aplicación".
