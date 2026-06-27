José Alejandro López Trejo
Tarea Módulo 2
27 de junio de 2026

El bloque de código que se utilizó para la auditoria de la IA es el de los botones y se presenta a continuacion:
    .tarjeta-contenido button {
    background: linear-gradient(135deg, #f7971e, #ffd200);
    border: none;
    color: #0d0f14;
    font-weight: 700;
    font-size: 0.95rem;
    padding: 0.6rem 1rem;
    border-radius: 40px;
    cursor: pointer;
    transition: transform 0.15s, box-shadow 0.2s;
    align-self: flex-start;
    letter-spacing: 0.3px;
    width: 100%;
    max-width: 140px;
    }

    .tarjeta-contenido button:hover {
        transform: scale(1.04);
        box-shadow: 0 4px 14px rgba(247, 151, 30, 0.4);
    }

    .tarjeta-contenido button:active {
        transform: scale(0.96);
    }

El promp usado para dicha auditoria fue este:
    Actúa como auditor web, el siguiente código css es de un pequeño Proyecto que simula una aplicacion de streaming, mas especificamente es de los botones. Analiza el código y optimiza ese codigo, generando colores de contraste accessible (AAA) y aade variables CSS, sé técnico.

Y la respuesta sugerida fue la siguiente

    Como auditor CSS, veo tres áreas de mejora principales:
    Accesibilidad (WCAG 2.2 AAA): el gradiente amarillo/naranja puede perder contraste dependiendo del punto del gradiente y del brillo de la pantalla.
    Mantenibilidad: los colores, radios y transiciones están hardcodeados.
    Experiencia de interacción: falta estado :focus-visible para navegación por teclado.

    Propuesta optimizada
    Suponiendo una interfaz de streaming con tema oscuro:
    :root {
    /* Colores */
    --color-primary: #F5C542;
    --color-primary-hover: #FFD95A;
    --color-primary-active: #E6B93D;

    /* Contraste AAA */
    --color-text-on-primary: #111827;

    /* Sombras */
    --shadow-primary: 0 4px 12px rgba(245, 197, 66, 0.25);
    --shadow-primary-hover: 0 6px 18px rgba(245, 197, 66, 0.35);

    /* Bordes */
    --radius-pill: 999px;

    /* Espaciado */
    --btn-padding-y: 0.75rem;
    --btn-padding-x: 1rem;

    /* Tipografía */
    --btn-font-size: 0.95rem;
    --btn-font-weight: 700;
    --btn-letter-spacing: 0.02em;

    /* Animaciones */
    --transition-fast: 150ms ease;
    --transition-normal: 220ms ease;

    /* Focus */
    --focus-ring: 0 0 0 3px rgba(255, 217, 90, 0.45);
    }

    .tarjeta-contenido button {
        background-color: var(--color-primary);
        color: var(--color-text-on-primary);

        border: none;
        border-radius: var(--radius-pill);

        padding: var(--btn-padding-y) var(--btn-padding-x);

        width: 100%;
        max-width: 140px;

        font-size: var(--btn-font-size);
        font-weight: var(--btn-font-weight);
        letter-spacing: var(--btn-letter-spacing);

        cursor: pointer;
        align-self: flex-start;

        box-shadow: var(--shadow-primary);

        transition:
            background-color var(--transition-normal),
            transform var(--transition-fast),
            box-shadow var(--transition-normal);
    }

    .tarjeta-contenido button:hover {
        background-color: var(--color-primary-hover);
        transform: translateY(-1px);
        box-shadow: var(--shadow-primary-hover);
    }

    .tarjeta-contenido button:active {
        background-color: var(--color-primary-active);
        transform: translateY(1px);
    }

    .tarjeta-contenido button:focus-visible {
        outline: none;
        box-shadow:
            var(--shadow-primary-hover),
            var(--focus-ring);
    }

    .tarjeta-contenido button:disabled {
        opacity: 0.55;
        cursor: not-allowed;
        transform: none;
        box-shadow: none;
    }

Analisis:
¿El código generado por la IA respetó el diseño responsivo? 
¿Qué ventajas técnicas aportó la refactorización de la IA en comparación con su código manual?
    La alternativa de codigo que brindó la IA si respetó el diseño responsivo y brindó una propuesta bastante interesante a la vez que útil mencionando unos detalles y puntos a mejorar, con esas modificaciones se logró una mejor legibilidad, contraste, un rendimiento visual mejorado dicho de otra forma y alineado a los sistemas modernos