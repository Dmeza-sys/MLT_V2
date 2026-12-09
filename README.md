# MLT Nestlé · Ensayo multilocalidad de variedades

Página del ensayo multilocalidad (MLT), protegida con contraseña. Pestañas: Precocidad, Suelos (con informe en PDF y los 15 informes de laboratorio de La FHIA), Desarrollo, Ficha por parcela, Seguimiento e Itinerario (con PDF descargable). Todo va dentro de `index.html`: no hay que subir PDF aparte.

- `index.html` está **cifrado** (StatiCrypt, AES-256 con clave derivada por PBKDF2). El repositorio solo contiene texto cifrado: los datos no se pueden leer sin la contraseña.
- La contraseña se comparte por un canal distinto al enlace. No la escriba en este repositorio, en issues ni en commits.
- `robots.txt` y las etiquetas `noindex` piden a los buscadores no indexar la página.

## Actualizar la página

1. Generar la nueva versión abierta del HTML.
2. Cifrarla con StatiCrypt (misma contraseña o una nueva).
3. Reemplazar `index.html` y hacer commit. Nunca subir la versión sin cifrar: quedaría en el historial.

Corte de datos: 8 de diciembre de 2026. Responsable: Monitoreo y Evaluación, Plan Nescafé.
