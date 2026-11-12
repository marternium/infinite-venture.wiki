# INFINITE VENTURES
## Game Design Document (GDD)

**Versión:** 1.0  
**Estado:** Diseño inicial consolidado  
**Género:** Idle / Incremental Tycoon  
**Plataforma inicial:** Web (HTML, CSS y JavaScript)  
**Idioma inicial:** Español  
**Modelo de ejecución:** Cliente local, sin servicios externos obligatorios.

**Tagline:** From humble beginnings to infinite possibilities.

---

# 1. Visión del juego

Infinite Ventures es un juego incremental de gestión empresarial donde el jugador comienza con un pequeño negocio y construye progresivamente una corporación capaz de dominar sectores industriales, países, planetas y finalmente el universo.

El jugador deberá invertir capital, adquirir negocios, contratar gestores, mejorar la producción y alcanzar objetivos empresariales para desbloquear nuevas etapas de expansión.

El universo del juego combina humor absurdo, sátira corporativa, tecnología steampunk y ciencia ficción.

La experiencia debe transmitir una sensación constante de crecimiento, descubrimiento y expansión.

**Concepto central:** convertir un negocio insignificante en el mayor imperio corporativo de la existencia.

# 2. Identidad y ambientación

## 2.1. Dirección artística

La identidad visual combinará tres influencias:

- Steampunk industrial: maquinaria, engranajes, tuberías, fábricas y estructuras metálicas.
- Cyberpunk elegante: paneles tecnológicos, interfaces luminosas y sistemas futuristas.
- Ciencia ficción empresarial: estaciones espaciales, megaciudades, planetas y estructuras cósmicas.

## 2.2. Paleta visual

- Azul marino y carbón: fondos principales.
- Cobre y bronce: maquinaria e identidad industrial.
- Dorado: riqueza, progreso y logros.
- Cian: tecnología y sistemas activos.
- Magenta y violeta: elementos especiales y futuristas.

## 2.3. Estilo gráfico

Se buscará una apariencia tridimensional simulada mediante ilustraciones SVG, gradientes, sombras y composición por capas.

Las ilustraciones de los negocios deben tener personalidad propia y evolucionar visualmente conforme avance la corporación.

La interfaz deberá ser moderna, legible, responsive y coherente con la ambientación.

# 3. Progresión general del juego

La progresión se organiza mediante una escalera de expansión de seis etapas.

Cada etapa representa un nuevo nivel de dominio empresarial y desbloquea un mapa o sector independiente.

## Etapa 1 — Emprendimiento local

**Ambientación:** pequeños negocios, talleres y comercios.

El jugador comienza con una empresa modesta y construye sus primeras fuentes de ingresos.

Negocios iniciales:

- Agua embotellada premium.
- Robots improductivos.
- Minería de calcetines perdidos.
- Fábrica de tacos sintéticos.
- Consultoría de productividad felina.
- Reparación de relojes que nunca funcionan.

Objetivo narrativo: demostrar que incluso una idea empresarial absurda puede generar beneficios.

## Etapa 2 — Potencia industrial

**Ambientación:** fábricas, complejos industriales y maquinaria pesada.

Nuevas actividades:

- Producción masiva de robots.
- Refinerías de agua y materiales.
- Complejos mineros automatizados.
- Fabricación de maquinaria.
- Logística mediante dirigibles.

Objetivo narrativo: transformar los pequeños negocios en una estructura industrial de gran escala.

## Etapa 3 — Dominio nacional

**Ambientación:** grandes ciudades, redes de infraestructura y centros financieros.

Nuevas actividades:

- Redes energéticas.
- Bancos corporativos.
- Construcción de megaciudades.
- Telecomunicaciones.
- Infraestructura nacional.

Objetivo narrativo: convertir la corporación en una potencia económica dominante.

## Etapa 4 — Expansión orbital

**Ambientación:** estaciones espaciales, satélites y complejos orbitales.

Nuevas actividades:

- Minería de asteroides.
- Estaciones orbitales.
- Transporte espacial.
- Turismo lunar.
- Redes de satélites.

Objetivo narrativo: abandonar los límites del planeta y conquistar el mercado espacial.

## Etapa 5 — Imperio planetario

**Ambientación:** colonias, terraformación y ciudades extraterrestres.

Nuevas actividades:

- Inmobiliarias en Marte.
- Terraformación.
- Agricultura extraterrestre.
- Construcción de océanos artificiales.
- Exportaciones interplanetarias.

Objetivo narrativo: convertir otros mundos en oportunidades comerciales.

## Etapa 6 — Dominio galáctico

**Ambientación:** estructuras cósmicas, megacorporaciones y tecnología avanzada.

Nuevas actividades:

- Comercio intergaláctico.
- Fabricación de estrellas artificiales.
- Minería de agujeros negros.
- Seguros contra extinciones universales.
- Franquicias planetarias.
- Consultoría de productividad para entidades cósmicas.

Objetivo narrativo: alcanzar el máximo nivel de expansión corporativa conocido.

# 4. Ciclo principal de juego

El ciclo de juego será:

1. Generar Créditos corporativos.
2. Comprar unidades de negocios.
3. Incrementar la capacidad productiva.
4. Contratar gestores para automatizar negocios.
5. Comprar mejoras y multiplicadores.
6. Alcanzar objetivos empresariales.
7. Desbloquear nuevas oportunidades.
8. Expandirse hacia un nuevo mapa o sector.
9. Reiniciar el imperio mediante prestigio cuando resulte conveniente.

El jugador debe tener decisiones estratégicas frecuentes. No queremos que la experiencia se reduzca a pulsar repetidamente un botón de compra.

# 5. Economía

## 5.1. Moneda universal

La moneda principal será:

**Créditos corporativos (CC).**

Se utilizará en todas las etapas del juego, desde el emprendimiento local hasta el dominio galáctico.

No se introducirán monedas independientes por sector en la versión inicial.

## 5.2. Negocios

Cada negocio tendrá, como mínimo:

- Identificador único.
- Nombre.
- Descripción.
- Etapa de expansión.
- Precio inicial.
- Cantidad adquirida.
- Producción base.
- Intervalo de producción.
- Estado de desbloqueo.
- Estado de automatización.
- Mejoras asociadas.

Los precios y la producción deberán configurarse de forma independiente para permitir balancear la economía sin modificar la lógica central.

## 5.3. Producción

Los negocios generarán ingresos de manera automática cuando se cumplan sus condiciones de funcionamiento.

La cantidad de negocios, sus mejoras y los multiplicadores determinarán su rendimiento.

## 5.4. Escalabilidad numérica

El motor económico deberá soportar valores elevados sin depender de operaciones numéricas inseguras.

Se deberá diseñar una estrategia de representación de números grandes, notación abreviada y precisión suficiente para las operaciones económicas.

# 6. Gestores y automatización

Los gestores serán responsables de automatizar permanentemente los negocios.

Reglas:

- Un negocio podrá funcionar sin gestor mediante intervención del jugador.
- Contratar un gestor desbloqueará su automatización permanente.
- No existirá mantenimiento periódico obligatorio para conservar gestores.
- La automatización deberá persistir al guardar y cargar la partida.
- Los gestores podrán recibir mejoras o bonificaciones en futuras versiones.

La contratación de gestores será una decisión estratégica: invertir ahora para reducir la intervención manual y aumentar la eficiencia futura.

# 7. Mejoras y multiplicadores

Las mejoras permitirán aumentar la rentabilidad y eficiencia de los negocios.

Se contemplan:

- Incrementos de producción.
- Reducción de tiempos de producción.
- Multiplicadores globales.
- Bonificaciones por cantidad de negocios.
- Bonificaciones por etapa.
- Recompensas por hitos empresariales.

Las mejoras deberán tener requisitos y costes configurables.

# 8. Hitos empresariales

Los hitos representan objetivos que el jugador debe alcanzar para obtener recompensas y avanzar.

Podrán considerar:

- Capital acumulado.
- Producción por segundo.
- Cantidad de negocios adquiridos.
- Negocios específicos desbloqueados.
- Gestores contratados.
- Proyectos empresariales completados.

Los hitos serán fundamentales para desbloquear las etapas de expansión.

El desbloqueo de una nueva etapa no dependerá exclusivamente de acumular dinero: deberá representar un logro empresarial.

# 9. Expansión y mapas

Cada etapa de expansión desbloqueará un nuevo mapa o sector.

Cada mapa deberá tener:

- Identidad visual propia.
- Ambientación específica.
- Negocios correspondientes a su etapa.
- Hitos y objetivos propios.
- Elementos narrativos de transición.

Los sectores anteriores deberán seguir formando parte del imperio y conservar su producción.

La arquitectura deberá permitir añadir nuevas etapas sin reescribir los sistemas económicos existentes.

# 10. Progreso offline

El juego deberá calcular la producción generada mientras el jugador permanece desconectado.

Reglas:

- El progreso offline estará habilitado.
- El límite máximo de acumulación será de 12 horas.
- Al regresar, se calculará el tiempo transcurrido desde la última sesión.
- El tiempo reconocido no podrá superar las 12 horas.
- Solo deberán producir los negocios que cumplan sus condiciones de funcionamiento y automatización.
- Los gestores contratados conservarán su automatización durante la ausencia.
- Se mostrará un resumen de las ganancias obtenidas offline.

El cálculo deberá evitar ganancias duplicadas o inconsistencias al cerrar y abrir repetidamente el juego.

# 11. Prestigio — Legado Corporativo

El prestigio será una mecánica de progresión a largo plazo.

Su nombre dentro del juego será:

**Legado Corporativo.**

El sistema utilizará un reinicio completo del imperio a cambio de bonificaciones permanentes.

Reglas:

- El jugador podrá activar el prestigio cuando alcance los requisitos establecidos.
- El proceso reiniciará completamente la progresión empresarial ordinaria.
- Se perderán los negocios, gestores, mejoras y progreso de expansión correspondientes a la partida reiniciada.
- El jugador recibirá Acciones de Prestigio.
- Las Acciones de Prestigio permitirán adquirir bonificaciones permanentes.
- Las bonificaciones facilitarán las siguientes partidas y permitirán alcanzar nuevas metas con mayor eficiencia.

Las Acciones de Prestigio y sus mejoras deberán permanecer después del reinicio.

El sistema deberá distinguir claramente entre progreso reiniciable y progreso permanente.

El prestigio se implementará después de estabilizar la progresión normal.

# 12. Persistencia y guardado

El juego deberá conservar el estado de la partida entre sesiones.

Se contemplan:

- Créditos corporativos.
- Negocios adquiridos.
- Cantidades y producción.
- Gestores contratados.
- Mejoras adquiridas.
- Hitos completados.
- Etapas y mapas desbloqueados.
- Información necesaria para el progreso offline.
- Acciones y bonificaciones de prestigio.

Se deberá implementar versionado del formato de guardado para permitir futuras modificaciones sin perder partidas existentes.

La persistencia inicial podrá utilizar almacenamiento local del navegador.

# 13. Interfaz y experiencia de usuario

La interfaz deberá comunicar claramente:

- Capital disponible.
- Ingresos por segundo.
- Estado general de la corporación.
- Negocios disponibles.
- Producción individual.
- Gestores y automatización.
- Mejoras disponibles.
- Hitos pendientes.
- Etapa de expansión actual.
- Acceso a mapas desbloqueados.

La información importante deberá ser fácil de consultar.

Se evitará saturar la pantalla con estadísticas innecesarias.

La interfaz deberá adaptarse a diferentes tamaños de pantalla.

# 14. Arquitectura y principios técnicos

El desarrollo deberá mantener una separación clara de responsabilidades.

Sistemas conceptuales:

- **Core:** inicialización y coordinación del juego.
- **Config:** parámetros, definiciones y balance.
- **State:** estado central de la partida.
- **Economy:** cálculos económicos.
- **Business:** administración de negocios.
- **Managers:** contratación y automatización.
- **Upgrades:** mejoras y multiplicadores.
- **Milestones:** hitos y recompensas.
- **Expansion:** etapas y mapas.
- **Prestige:** reinicio y bonificaciones permanentes.
- **Persistence:** guardado y recuperación.
- **Offline:** cálculo de progreso ausente.
- **UI:** presentación e interacción.

Estos son límites conceptuales. La estructura física de archivos se definirá durante la fase de arquitectura.

Principios obligatorios:

1. Separación entre lógica del juego y presentación.
2. Configuración de negocios y etapas independiente del motor.
3. Estado centralizado y consistente.
4. Operaciones económicas seguras.
5. Persistencia versionada.
6. Sistemas extensibles.
7. Identificadores estables para negocios, mapas y mejoras.
8. Validaciones reproducibles y acotadas.
9. No introducir dependencias innecesarias.
10. No implementar anticipadamente funcionalidades fuera del alcance de cada fase.

# 15. Alcance y prioridades

La visión completa contempla las seis etapas, el prestigio y todos los sistemas descritos.

Sin embargo, no se implementarán todos simultáneamente.

La primera versión jugable deberá concentrarse en:

- Una economía funcional.
- Los primeros negocios.
- Compras y producción.
- Gestores.
- Mejoras.
- Hitos.
- La progresión inicial.
- Guardado y recuperación.
- Interfaz funcional.

Las siguientes etapas ampliarán progresivamente el contenido.

El diseño deberá permitir que las funcionalidades futuras se integren sin reconstruir los fundamentos.

# 16. Fuera de alcance inicial

Quedan fuera de la primera versión:

- Multijugador.
- Cuentas de usuario.
- Servidores y sincronización en la nube.
- Microtransacciones.
- Publicidad.
- Integraciones externas obligatorias.
- Sistemas sociales.
- Eventos competitivos online.

# 17. Criterios generales de calidad

Infinite Ventures deberá ofrecer:

- Progresión comprensible y satisfactoria.
- Decisiones económicas relevantes.
- Automatización útil.
- Sensación constante de crecimiento.
- Humor consistente con la ambientación.
- Identidad visual reconocible.
- Guardado confiable.
- Progreso offline correcto.
- Arquitectura preparada para nuevas etapas.
- Código mantenible y verificable.

---

**Fin del Game Design Document v1.0**

Este documento define la visión y las reglas generales de Infinite Ventures. Las decisiones de implementación, estructura física, contratos entre módulos y criterios específicos de aceptación se definirán en las fases correspondientes del proyecto.