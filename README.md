# Mi Panel

Panel personal: sesiones de trabajo/estudio, clientes y pagos, ingresos, hábitos, notas, guiones y tareas.
Datos en Firebase (Firestore) con inicio de sesión.

## Archivos
- `index.html` : la app completa (sube esta a GitHub).
- `firestore.rules` : reglas de seguridad para pegar en Firebase.

## Pasos
1. Firebase -> Firestore Database -> Reglas: pega `firestore.rules` y Publica.
2. Firebase -> Authentication -> Configuración -> Dominios autorizados: agrega `tuusuario.github.io`.
3. GitHub: crea un repositorio y sube `index.html` a la raíz.
4. Settings -> Pages -> Deploy from a branch -> main -> / (root).
5. Abre `https://tuusuario.github.io/tu-repo/` e inicia sesión.
6. Estadísticas -> Importar copia: sube tu `jornadas.json` (exportado antes desde la versión anterior).
