# FUA Canaca — instrucciones para Codex

- Proyecto migrado a `C:\Users\marco\Documents\Codex\Proyectos\fua-canaca`.
- Es una aplicación estática de un solo archivo, sin dependencias externas para ejecutarse.
- El ranking global usa Firebase Realtime Database con autenticación anónima y reglas en `database.rules.json`, por autorización explícita del usuario. No añadir ni cambiar otros servicios online sin una nueva autorización explícita.
- Verificar en local con `python -m http.server 8080` y una prueba visual del juego.
- Conservar el historial Git y no sobrescribir cambios locales del usuario.
