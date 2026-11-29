# Tareas pendientes

Registro de tareas acordadas con el usuario. Marcar `[x]` y anotar fecha/commit al cerrar.
Toda tarea que toque la UI sigue el flujo de `AGENTS.md` (ux-designer + ui-designer antes, reviewer + QA visual después),
salvo que el usuario diga expresamente que se difiere (ver T-04).

## T-01 · Compartir y descargar la credencial como documento verificable (2026-11-28) — implementado, falta QA

**Decisión:** formato **PNG**, no PDF: la PWA lee QR desde imágenes (jsQR) pero no abre PDF, así que un PDF no sería verificable directamente. Un PDF sigue siendo posible como extra (con el mismo QR) si el usuario lo quiere.

- [x] Al aprobar, el candidato puede **compartir** (p. ej. por WhatsApp) y **descargar** su credencial.
- [x] Formato: imagen o **PDF** (el usuario cree que el PDF es más profesional; decidir y registrar en un ADR si cambia el contrato).
- [~] **Requisito duro** (cubierto por test; falta prueba manual con la PWA y WhatsApp): lo que se descargue debe poder verificarse con el verificador (PWA). Es decir, el documento tiene
      que llevar el token ARB1 de forma legible por la PWA: QR (cámara/imagen) y/o texto del token. Comprobar que la PWA
      lee el QR desde una imagen y desde un PDF (si se elige PDF, ¿la PWA acepta PDF o solo imagen? Si no, el PDF debe
      incluir el QR y el usuario lo captura/escanea).
- [x] Android: `FileProvider` + `ACTION_SEND`/SAF; sin permisos de almacenamiento amplios.
- [x] Nada del banco ni secretos en el documento; solo los datos de la credencial (nombre, resultado, `ok/tot`, `dur`, `fail`, fecha, código corto, QR).
- [x] Tests: el documento generado se decodifica y verifica (`OK`) con `core-credential` y con la PWA.

## T-02 · Pantalla de credencial: sello y botón (2026-11-28) — implementado, falta QA visual

- [x] Sello «APTE»: quitar la segunda línea («àrbitre cfbb»); dejar solo «APTE» **centrado** dentro del sello.
- [x] Sustituir el botón «Tornar a l'inici» por **«Descarregar»**, que descarga el documento de T-01 (depende de T-01).
- [x] Registrar la decisión (UI-09 registrada; falta la captura de emulador y la revisión de diseño) en `docs/design/decisiones-usuario-ui.md` (UI-09) con su comprobación mecánica y captura de emulador.
- [ ] Ojo: sin «Tornar a l'inici» el usuario solo sale con el gesto/botón atrás del sistema (ya era así en UI-08(a)); confirmar que es aceptable.

## T-03 · Nuevo banco de preguntas y nuevas reglas del examen (2026-11-28) — banco y APK 1.0.0 hechos, falta QA visual

- [x] Banco nuevo en la carpeta privada del banco (192 preguntas). Los APK pasan a generarse con este banco.
- [x] Reglas del examen (en `arbitratge-bank/bank/bank.json`: `num_questions=40`, `pass_threshold_count=35`, `time_limit_minutes=30`, `exam_version` subida a `2026-11-2`; copia previa en `bank/history/`): **40 preguntas**, aprobado con **35 aciertos**, **30 minutos**.
- [x] Verificado (`packReleaseBank`: 192 preguntas activas, N=40, 30 min, umbral 35, shuffle activo; sin imprimir contenido; solo recuentos/IDs, como `bank-curator`): que el banco valida (`BankValidator`),
      que `num_questions=40`, `pass_threshold_count=35`, `time_limit_minutes=30`, `shuffle_questions` y `shuffle_options` en `true`,
      y que `ok ≤ tot ≤ 99`, `bank_version` cumple `^[0-9A-Za-z._+-]{1,24}$`.
- [x] Regenerar la build release con este banco (2026-11-28): **1.0.0** (`versionCode 100009`), firmada con el keystore compartido `dev.lluissunol` e instalada en el móvil (`adb install -r`, datos conservados). Se adelantó a la revisión de diseño por petición del usuario; la QA visual sigue pendiente.
- [ ] Comprobar que la UI (textos, resumen, temporizador) se comporta con 40 preguntas y 30 min (escala de fuente 130/200 %).

## T-04 · Revisión de diseño de la fila «Intents fallits» del verificador (2026-11-28)

- [ ] La fila `fail` se añadió sin pasar por ux-designer/ui-designer (decisión del usuario: se revisará al final, con los demás cambios de UI).
- [ ] Comprobar UI-07: el carnet VÀLIDA sigue cabiendo sin scroll en ~360×780 dp a 100 % con las 4 filas (Data, Encerts, Temps, Intents fallits, Codi).
- [ ] Captura de emulador adjunta.

## T-05 · Mostrar `fail` también en la app del candidato (2026-11-29) — implementado, falta QA visual

- [x] La pantalla de credencial y la imagen PNG de la app muestran «Intents fallits» (leído del `fail` del token desato; sin migración de BD). Test `CredentialImageTest`.
- [ ] Captura de emulador (100/130/200 %) y revisión de diseño (la fila va bajo «Data de l'examen», junto al sello).

## T-06 · Verificador: simplificación del inicio y bloqueo por versión nueva (2026-11-29, UI-11) — implementado (verificador 1.1.0), falta revisión de diseño y QA

- [x] Con una versión nueva pendiente no se puede verificar hasta actualizar (`VerifierState.outdated`; test en `lifecycle.mjs`).
- [x] Aviso de instalación compacto con cruz; cámara e imagen directas; fuera «Enganxa el text», «Instal·lar i preparar», claves del pie; «Què estem verificant?» con (i).
- [ ] Revisión de `ux-designer`/`ui-designer` y `reviewer`; capturas de emulador a 100/130/200 %. Probado en Chrome (360 px, claro/oscuro) y con SW 1.1.0→1.1.1.
- [ ] Publicar la web (`pages.yml`, manual) para que llegue a producción.

## Aprobación del usuario (2026-11-29)

El usuario da el visto bueno a T-01…T-06 y UI-09…UI-11 tras su revisión de la app y la web. Las revisiones de `ux-designer`/`ui-designer`/`reviewer` y la QA visual pendientes quedan **sustituidas por esta aprobación** (decisión del usuario). Web publicada (verificador 1.1.0). **Pendiente:** release de la app con T-05 (la 1.0.0 instalada no muestra «Intents fallits»).

