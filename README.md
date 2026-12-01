<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/motora-logo-oscuro.png">
    <img src="assets/motora-logo.png" alt="MOTORA" width="420">
  </picture>
</p>

# MOTORA · Prototipo MVP

**Dinos qué necesitas. Te decimos qué coche y por qué.**

MOTORA es un marketplace de coches donde venden concesionarios y particulares. A diferencia de los portales actuales, no se limita a listar anuncios: recomienda qué coche te conviene según cómo lo vas a usar, explica por qué, compara el precio con el mercado, protege el pago entre particulares y te acompaña después de la compra con *Mi garaje*.

👉 **Prueba el prototipo:** **[motoraloyola.github.io/motora_MVP](https://motoraloyola.github.io/motora_MVP/)**

## Qué es este MVP

Es un **MVP de validación**: lo mínimo para comprobar con usuarios reales las hipótesis más arriesgadas del modelo de negocio, sin construir todavía el marketplace completo.

| Hipótesis | Qué comprobamos con el prototipo | Validada si… |
|---|---|---|
| **H1** | Los compradores indecisos prefieren buscar por necesidades antes que por modelo | ≥ 40 % elige «Ayúdame a elegir» |
| **H2** | Los usuarios confían en la recomendación lo bastante como para contactar con el vendedor | ≥ 7 de 10 entienden el porqué de cada coche |
| **H3** | Los concesionarios pagarían por recibir leads cualificados | ≥ 3 de 5 pagarían ≥ 49 €/mes |

## Demo guiada (2 minutos)

1. En el inicio, pulsa **«No sé qué coche quiero»** y elige una frase de ejemplo o escribe la tuya.
2. Observa cómo se detectan tus criterios y cómo cambia el **ranking con % de encaje** al ajustar los filtros.
3. Abre el primer coche: **por qué encaja**, precio frente a mercado y cuota con coste total.
4. Pulsa **«Reservar con pago seguro»**, confirma y añade el coche a **Mi garaje**.
5. Activa el interruptor **«Modelo de negocio»** (arriba a la derecha) para ver dónde gana dinero MOTORA en cada pantalla.

## Qué incluye

- Inicio con los dos caminos: «Ayúdame a elegir» y «Buscar por modelo».
- Recomendador que interpreta lenguaje natural en español (presupuesto, plazas, etiqueta DGT, uso, consumo, tecnología, tipo de coche, vendedor).
- Ranking con % de encaje, motivos y precio frente a mercado.
- Ficha del coche con calculadora de cuota y coste total.
- Reserva con pago seguro (simulada).
- *Mi garaje*: avisos de ITV, seguro y revisión, ofertas de partners y venta con tasación instantánea.
- Modo «Modelo de negocio» que muestra las fuentes de ingresos en cada pantalla.

## Qué está simulado

- Los 32 coches, precios, vendedores y precios de mercado son **datos de ejemplo**.
- El recomendador usa reglas y palabras clave; la versión real usaría un modelo de lenguaje sobre fichas técnicas completas.
- Contactar, reservar, pagar, comparar seguros y publicar **no envían nada**.
- No hay registro ni se guardan datos personales.

## Documentación

- [Pitch](docs/pitch-motora.pdf)
- [Modelo de negocio](docs/motora-modelo-negocio.pdf): problema, clientes, propuesta de valor, Lean Canvas e hipótesis
- [Mercado, métricas y validación](docs/motora-mercado-validacion.pdf): competencia, DAFO, métricas, canales, plan de validación y conclusiones
- [Anexos](docs/motora-anexos.pdf): lienzos, enlace al MVP, guiones de entrevistas y cuestionarios

## Tecnología

Un único archivo `index.html` con HTML, CSS y JavaScript sin dependencias ni compilación. Se publica con GitHub Pages y funciona en ordenador y móvil.
