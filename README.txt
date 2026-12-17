# Tarifa del departamento

Aplicación web estática conectada a Supabase.

## Configuración
1. Abre `index.html` y sustituye:
   - `PEGA_AQUI_TU_PROJECT_URL` por `https://TU-PROYECTO.supabase.co`
   - `PEGA_AQUI_TU_PUBLISHABLE_KEY` por tu clave `sb_publishable_...`
2. Guarda el archivo.
3. Sube `index.html` al repositorio GitHub `tarifa-departamento`.

## Seguridad
La aplicación requiere inicio de sesión. La lectura y edición dependen de las políticas RLS de Supabase.
El correo administrador configurado en la interfaz es `pedropenon@gmail.com`.
No incluyas nunca una `service_role` key en esta aplicación.

## Publicación
En GitHub: Settings > Pages > Deploy from a branch > `main` > `/ (root)` > Save.
