# Libro Rojo · iOS 1.8 · build 34

Proyecto SwiftUI para iOS 26. Conserva el identificador com.libro.rojo.ios. Antes de instalar, exporta una copia JSON desde el menú de la versión anterior. Usa la misma identidad de firma y evita desinstalar la app.

## Archivo fuente completo

El ZIP de build 34 está dividido en dos partes por el límite de carga de GitHub. Para reconstruirlo sin alterar ningún archivo: `cat Libro-Rojo-34.zip.part-00 Libro-Rojo-34.zip.part-01 > Libro-Rojo-34.zip`. El SHA-256 del ZIP completo es `9690ba8e784f7d3b4076687777fdee001409d2a6e88372a6b1fb67ac22bdca07`. Incluye todos los recursos originales y los avisos de licencia.

## Normas · build 34

Toca la portada roja para abrir Normas. Desliza el estante o toca el lomo azul y luego la portada para leer Marco Común. Toca el centro de la página para volver a mostrar los controles. En la esquina superior, el menú de tres puntos abre Configuración de Folio. Los ajustes originales de Folio están en inglés. Las opciones de luz, encuadernación y tipografía se encuentran también en las barras del lector.

Total, Vigentes y Derogadas abren listas nativas filtrables. Toca una norma para consultar sus correspondencias, modificarla o derogarla. El botón + inferior crea una norma. El acceso inferior Marco Común abre la edición de reglas. Los libros se componen localmente al cambiar el contenido. Cada norma vigente empieza en una página nueva, en orden de publicación descendente. Sin registros se muestra una página informativa. Las opciones de estilo conservan los saltos de página obligatorios.

La copia JSON de Libro Rojo contiene las normas y reglas originales. Las anotaciones y los ajustes de Folio usan el almacenamiento de WebKit en el dispositivo. La copia ZIP de Folio es independiente y contiene texto y PDF privados. Al restaurar solo se combinan las marcas de los tomos con el mismo contenido. Para evitar que las notas se atribuyan a otra norma, las páginas se relacionan por identificador y posición dentro de cada norma. Al editar un texto, las marcas manuscritas pueden desplazarse. Al eliminar una página o derogar una norma, sus marcas salen de la edición activa. Exporta la copia Folio si deseas conservar la edición anterior.

El lector usa WKWebView y un origen local 127.0.0.1 para cargar los módulos y recursos estáticos de la aplicación. Las normas se entregan con la API de WebKit. No se necesita el sitio remoto. El catálogo externo y la importación o eliminación arbitraria de libros están desactivados. Si WebGL no está disponible, siguen funcionando los contadores y las listas nativas.

## Integración de Folio

Folio © 2026 proclus381, https://github.com/proclus381/folio, revisión 1a4b5ab22fdd4788951b8c64538ca834d533693c. Se incluyen el código fuente del lector, sus dependencias y los avisos y términos originales en LibroRojo/Folio/COPYRIGHT y LICENSE (GPLv3). Cambios del 26 de diciembre de 2026 en index.html, js/main.js, js/library.js, js/type/worker.js y js/type/compose.js. Se añadieron js/libro.js y js/type/libro.js para la integración y la composición por norma. Conserva las licencias de las fuentes y bibliotecas incluidas. Se pueden consultar en las carpetas fonts, assets/type y vendor.

## Comprobación en iPhone

Después de compilar, verifica en modo avión las dos portadas, cambios de orientación y gestos. Prueba una ley corta, otra larga y una tercera corta. Deroga la segunda y verifica que Total la conserva, Vigentes la excluye y Derogadas la muestra. Cierra y abre la app y comprueba los ajustes. La prueba automática de Swift se ejecuta con bash Tests/run.sh. Las pruebas del lector en navegador usan datos de ejemplo y no sustituyen la prueba de WebKit en un dispositivo.

## Novedades del build 33

- En Militar → Comando, el primer miembro de la Junta Militar es el Jefe Supremo. El borrado se recuerda por identificador. Una lista vacía en una copia válida se respeta al iniciar. Si una versión anterior ya guardó miembros restaurados, hay que borrarlos una última vez.
- La línea temporal incluye Periódico y ordena de más reciente a más antiguo por instante. Las horas se muestran en Lima. Las fechas sin hora quedan al final de su día, sin inventar una hora visible.
- En Información, mantén pulsada una tarjeta y arrástrala sobre otra. El borde dorado indica el destino. El orden se guarda en el libro y se incluye en la exportación JSON.
- Objetos sagrados permite registrar ubicación, motivo, origen y cuidados. En Datos importantes escribe un nombre y un valor, por ejemplo «Talla de short» y «XL». En Rituales personales usa una línea por ítem o paso. Las marcas de progreso duran mientras tienes abierto el ritual. Puedes reiniciar cada lista.
- Las fichas personales pertenecen al libro y siguen su configuración de sincronización. Las copias JSON también contienen estos datos.
- Para verificar en iOS, borra el último miembro y vuelve a abrir la app antes y después de sincronizar. Prueba también el arrastre con un espacio propio y la navegación con VoiceOver y Reducir movimiento.

## Exportar una IPA sin firmar

1. Descomprime el ZIP y sube LibroRojo, LibroRojo.xcodeproj, Tests y .github/workflows/build-ipa.yml a la raíz del repositorio. Reemplaza los archivos anteriores. Si la carpeta .github está oculta, crea el archivo de flujo en esa ruta con el contenido de workflow-para-github.txt.
2. Si prefieres subir el ZIP entero, conserva el nombre Libro-Rojo-34.zip en la raíz y coloca también el nuevo workflow fuera del ZIP en .github/workflows/build-ipa.yml. Si están las dos versiones, el workflow prioriza ese ZIP. Retíralo si vas a editar las fuentes sueltas.
3. En Actions abre «Compilar IPA de Mi Libro Rojo». Un push a main o master activa la compilación. También puedes usar Run workflow. Descarga el artefacto Mi-Libro-Rojo-iOS y extrae Mi-Libro-Rojo.ipa. Firma la IPA antes de instalarla.

## Economía · Deslizar para registrar

En Externo, elige Sumar o Restar, completa el movimiento y pulsa Revisar. Puedes volver a Editar antes de registrar. Desliza la barra hacia arriba hasta sentir el toque y suelta. Para cancelar vuelve al punto de partida. Confirmar abre una alternativa de dos toques. El gesto registra el movimiento en Libro Rojo sin transferir dinero. Editar movimientos existentes y depositar efectivo conservan sus flujos anteriores.

La animación en SwiftUI adapta las tres grabaciones compartidas, en especial Pull to Send de @suriadesign. La luz inferior sigue el dedo y el borde se ilumina con la confirmación. Con Reducir movimiento se omite el vuelo de la flecha.

En iPhone prueba un arrastre incompleto, uno que cruce el umbral y vuelva, un gasto válido y un ingreso en efectivo. Solo los dos últimos deben crear registros. El efectivo queda pendiente hasta depositarlo. Verifica también VoiceOver, Reducir movimiento y el botón Editar.

## Información

Pulsa la portada para registrar el primer gobierno. El mandato vigente con inicio más reciente ocupa la portada. Las fechas usan Lima y el conteo incluye el primer día. Los hechos se agregan desde el botón + de Línea temporal. Los vínculos manuales se ven en ambos sentidos. Las coincidencias por fecha muestran actividad durante el mandato, sin atribuir autoría.

Proyectos conserva el historial y añade estado, inicio y plazo. La agenda reúne plazos, términos y próximos aniversarios. Las elecciones calculan porcentajes sobre los votos de las candidaturas ingresadas. Para crear un espacio toca + junto a Espacios. Mantén pulsada su tarjeta para cambiar el nombre o eliminarlo cuando esté vacío.

Cada registro permite un adjunto de hasta 5 MB desde Archivos. Fotos, PDF, texto, RTF y audio se incluyen en la copia JSON y, si está vinculada, en la sincronización con Mi Central. No publiques tus copias en GitHub. Esta entrega no modifica el servidor. Una política de tamaño o compatibilidad del servidor puede impedir la sincronización.

## Comportamiento y comprobaciones

Los datos antiguos de Cuarteles se conservan en las copias. El primer miembro de Comando tiene la jefatura. La compra crea un avance con el precio estimado y no modifica saldos. El almacenamiento principal pasa a archivos privados de Application Support al guardar y conserva una copia anterior. La primera lectura admite los datos del build 30.

Ejecuta bash Tests/run.sh para verificar la sintaxis y las pruebas del modelo. En iPhone comprueba también lo siguiente.

- Crea una norma y usa Revisar con Apple Intelligence. Comprueba el texto al volver, el crecimiento del campo y que una norma guardada abra sin teclado.
- Arrastra al último miembro al primer puesto y reinicia. Verifica que el cambio no altere los votos registrados.
- Desliza una compra, toca Comprado y comprueba el aviso, el total y Avances.
- Crea un mandato y una autoridad. Comprueba el gráfico, las fechas límite y los vínculos. Exporta y recupera un adjunto desde la copia. Revisa la sincronización si usas Mi Central.

## Diseño nativo

El sello geométrico se dibuja en Canvas. La portada combina tinta granate, lámina dorada y numeración monoespaciada. Se usan controles del sistema, tarjetas con respuesta al toque, entrada escalonada, transiciones numéricas y detalle desplegable. Se respeta Reducir movimiento en los efectos principales.

Referencias de diseño consultadas para adaptar patrones a SwiftUI, sin dependencias de JavaScript:

- https://reactbits.dev/ y https://ui.aceternity.com/ para movimiento escalonado y composición de la portada.
- https://motion-primitives.com/docs/animated-number y https://www.cult-ui.com/docs/components/expandable para contadores y expansión de hechos.
- https://animate-ui.com/ y https://libraries.dev/ para microinteracciones.
- https://github.com/emilkowalski/skills, https://github.com/Leonxlnx/taste-skill, https://www.ui-skills.com/ y https://github.com/vercel-labs/agent-skills para ritmo y respuesta táctil.
- https://github.com/Appllama/appllama-skills para jerarquía, tipografía dinámica y navegación nativa.
