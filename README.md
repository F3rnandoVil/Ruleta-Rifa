# Ruleta-Rifa
🎯 Sorteo de Rifas - Ruleta Interactiva

Este proyecto es una aplicación web de un solo archivo (index.html) que simula un sorteo mediante el uso de dos ruletas concéntricas. Fue diseñado a medida basándose en una base de datos específica (proveniente de un archivo Excel/PDF) y cuenta con reglas de validación estrictas para garantizar que el sorteo sea justo y exacto.

📋 Descripción de las Reglas y Lógica Aplicada

El sistema fue programado siguiendo una serie de instrucciones específicas sobre cómo tratar los datos de los participantes:

1. Filtro de Folios Válidos (El criterio del "No")

La regla más importante del sorteo es que no todos los números del 1 al 201 participan.
En la base de datos original, la columna "I" indicaba el estatus de la rifa. Los registros que contenían la palabra "No" fueron clasificados como valid: false en el código.

¿Por qué no se contaron estos folios? Porque representan las rifas que no se entregaron o no cumplieron con los requisitos de participación. La ruleta omite automáticamente estos bloques, asegurando que solo los participantes que sí entregaron sus rifas tengan la posibilidad de ganar.

2. Generación Progresiva de Folios

Los números no se ingresan uno por uno manualmente, sino que se calculan mediante una lógica progresiva.

El sistema lee el "Folio de inicio" (Columna G) y la "Cantidad" de rifas (que generalmente van de 3 en 3, o de 2 en 2).

A partir del número de folio, el sistema suma hacia adelante. Por ejemplo: si un participante válido tiene el folio inicial 6 y una cantidad de 3 rifas, el sistema ingresa a la ruleta los folios 6, 7 y 8.

3. La Segunda Ruleta (Números del 1 al 10)

Para cumplir con el requisito de tener un número ganador adicional, se implementó una segunda ruleta interna más pequeña.

Originalmente se pensó del 1 al 20, pero fue corregida para mostrar únicamente los números del 1 al 10.

El resultado final del sorteo siempre arroja una combinación: [Un Folio Válido] + [Un Número del 1 al 10].

🎬 Animación y Suspenso (Sistema de Fases)

Para hacer el sorteo más emocionante, la animación no se ejecuta al mismo tiempo. Se diseñó un Motor de Animación por Fases:

Fase 1 (La Ruleta Exterior): Al presionar "GIRAR RULETA", arranca únicamente la ruleta grande que contiene los folios. Gira durante 6 segundos con un sonido de tick grave.

Fase 2 (La Ruleta Interior): Justo cuando la ruleta de folios se detiene por completo en el ganador, arranca automáticamente la ruleta interna pequeña (del 1 al 10). Gira durante 5 segundos con un sonido de tick más agudo, generando suspenso antes de revelar el segundo número ganador.

Fase 3 (Celebración): Al detenerse ambas ruletas, aparece un modal resaltado en pantalla mostrando la combinación ganadora junto con una animación de confeti.

💻 Estructura Técnica

El proyecto está construido enteramente en un solo archivo para facilitar su uso y portabilidad:

HTML5: Estructura semántica del documento y contenedores.

Tailwind CSS (via CDN): Para los estilos, colores, gradientes, sombras y diseño responsivo (adaptable a celulares y computadoras).

JavaScript Puro (Vanilla JS): * Manejo del <canvas> para dibujar los triángulos matemáticos (slices) de la ruleta.

Curvas de aceleración (easeOutCubic) para simular la física del giro y la fricción.

Web Audio API para generar los sonidos de forma nativa sin depender de archivos .mp3 externos.

Lógica del generador de partículas para el confeti.

🚀 Cómo usarlo

Copia el código HTML generado en un archivo llamado index.html dentro de tu entorno (como GitHub Codespaces).

Abre el archivo index.html o levanta un servidor de desarrollo (por ejemplo usando Live Server o el preview de Codespaces).

Asegúrate de tener conexión a internet la primera vez que lo abres (para cargar los estilos de Tailwind CSS).

Haz clic en el botón "¡GIRAR RULETA!" y prueba el sistema tu mismo.
