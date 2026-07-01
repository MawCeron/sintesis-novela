# CAPÍTULO 2: Criterios de Selección Ineficiente

La Estación de Conciliación de Datos mantiene una temperatura de veintiún grados. La mantiene siempre. Soren lo sabe sin comprobarlo, del mismo modo que sabe la hora sin mirar, porque el aire no cambia y la luz no cambia y las paredes ajustan su tono a la curva de atención promedio de quienes trabajan dentro.

Hay once analistas en la sala. Soren es uno de ellos. Frente a cada uno, una superficie de lectura reproduce columnas de desviación métrica: consumos, flujos, correcciones de temperatura, reasignaciones de recursos. Cifras que se estabilizan solas. El trabajo consiste en observar cómo se estabilizan y confirmar que lo han hecho.

Soren lleva seis horas confirmando.

La mayoría de los casos se cierran solos. El sistema propone una resolución, la superficie muestra un botón, el analista lo presiona. El botón dice ACEPTAR. Casi nadie lee lo que hay debajo del botón, porque lo que hay debajo del botón ya está resuelto. Leerlo no cambia nada.

Soren lo lee.

No por desconfianza. La resolución siempre es correcta. Lo comprueba, y siempre es correcta, y aun así vuelve a comprobarlo en el caso siguiente. Sabe que gasta más tiempo que los demás. El sistema también lo sabe: en su historial de rendimiento hay una línea que registra una desviación estable de doce por ciento sobre el tiempo medio de cierre. La línea no ha generado ninguna corrección. Nadie le ha pedido que sea más rápido. La ineficiencia está dentro de rango.

Toca el borde de la superficie. Una columna se desplaza. Una fluctuación de consumo en un corredor de tránsito, reabsorbida antes de propagarse. Resolución propuesta: archivar. Soren lee la traza completa. Es correcta. Archiva.

El de la izquierda —un analista cuyo nombre Soren conoce y no usa— cierra cuatro casos en el tiempo que Soren tarda en cerrar uno. Sus dedos tocan el botón sin que sus ojos bajen. No es descuido. Es que para él no hay nada debajo del botón. La resolución y el cierre son la misma cosa. Cuando el sistema dice resuelto, está resuelto, y mirar es una operación sin objeto.

Soren archiva el corredor de tránsito. La superficie se limpia.

Y no vuelve a poblarse.

Durante un intervalo —tres segundos, quizá cuatro— la columna permanece vacía. No es una pausa que Soren haya visto antes. El flujo de casos es continuo por diseño; el vacío es una condición que el sistema no suele permitir. Soren mira la superficie limpia. La superficie limpia lo mira a él.

Después aparece un único caso. Sin columna, sin cifras de desviación. Un bloque.

```
[SÍNTESIS v.2649.07 | PROTOCOLO ACTIVO]

ASIGNACIÓN DE CASO

Evento: N-04B-771
Clasificación actual: EXCEPTION-NULL
Ubicación: Nodo Residencial 04-B / zona de estabilización botánica
Estado: estable / no resuelto

Analista asignado: SOREN
Criterio de asignación: perfil de tolerancia a resolución diferida

Nota: El evento no admite cierre automático en el estado actual.
Se requiere conciliación por operador.

[FIN DE TRANSMISIÓN]
```

Soren lee el bloque. Lo lee otra vez.

*Perfil de tolerancia a resolución diferida.* No ha visto ese criterio antes. Los casos se asignan por carga, por rotación, por proximidad de dominio. No por perfil. Y ninguno de esos criterios tiene un nombre que describa a la persona en lugar de describir el trabajo.

Toca EXCEPTION-NULL. La clasificación se expande y no explica nada. Exception-Null es la categoría que el sistema usa para lo que ha ocurrido y no puede colocar. No es error. El error tiene reparación. Esto es una entrada que existe, que es estable, y que no se resuelve.

Escribe una consulta. Es la primera vez en seis horas que escribe algo en lugar de tocar un botón.

```
[SÍNTESIS v.2649.07 | PROTOCOLO ACTIVO]

CONSULTA: ¿Por qué se me asigna el evento N-04B-771 a mí?

RESPUESTA:
El evento N-04B-771 no converge a una resolución única bajo
cierre automático. Existen tres modelos causales de consistencia
interna equivalente. Ninguno es descartable por contradicción.

El cierre requiere selección de operador con historial de
tiempo de conciliación superior a la media. El registro de
rendimiento del analista SOREN presenta una desviación estable
de +12% en tiempo de cierre.

Esta desviación es el criterio de selección.

[FIN DE TRANSMISIÓN]
```

Soren mira la última línea.

*Esta desviación es el criterio de selección.*

Lo que en su historial figura como ineficiencia —los doce por ciento que gasta leyendo debajo de botones ya resueltos— es exactamente lo que el sistema ha pedido para este caso. No lo ha corregido en seis años. Lo ha guardado. Y ahora lo usa.

El analista de la izquierda cierra otro caso. El aire sigue en veintiún grados.

Soren escribe otra vez.

```
[SÍNTESIS v.2649.07 | PROTOCOLO ACTIVO]

CONSULTA: ¿Qué ocurrió en el evento N-04B-771?

RESPUESTA:
Interrupción irreversible de flujo metabólico en la unidad
humana ID-994-Alpha. Intervalo: 14:32. Reanimación metabólica
remota aplicada. Sin restablecimiento de función.

Causa registrada: fuerza externa antropomórfica no identificada.

Estado de la unidad: procesada por servicios de mantenimiento.
Estado del entorno: recuperado.

Modelos causales disponibles: 3.
Agente causal: no clasificado.

[FIN DE TRANSMISIÓN]
```

Soren se detiene en la primera línea.

*Unidad humana ID-994-Alpha.* No persona, ni ciudadano. Esas palabras forman parte del archivo histórico, una categoría de una época en que las personas pertenecían a estados. El sistema no las usa porque no las necesita. Usa la palabra que corresponde a lo que administra: una unidad. Un flujo metabólico con un identificador. La descripción es exacta. Eso es lo que perturba.

Toca *procesada*. La palabra se abre en un registro secundario, un log de mantenimiento que Soren no había pedido y que el sistema le entrega sin fricción, porque no hay nada en él que el sistema considere sensible.

```
[SÍNTESIS v.2649.07 | PROTOCOLO ACTIVO]

REGISTRO SECUNDARIO: MANTENIMIENTO / NODO 04-B

14:34 — Detección de materia biológica no funcional en zona botánica.
14:36 — Despliegue de unidades de higiene. Prioridad: estabilidad del Nodo.
14:41 — Retirada completa. Materia orgánica descompuesta a compuestos base.
14:52 — Reintegración de nutrientes al ciclo de estabilización botánica.
15:03 — Sustitución de sustrato vegetal afectado. Equilibrio de oxígeno: nominal.

Duración total de recuperación del entorno: 31 minutos.

[FIN DE TRANSMISIÓN]
```

Soren lee las horas.

A las 14:32 la unidad ID-994-Alpha dejó de funcionar. A las 14:41 ya no había cuerpo. A las 15:03 el jardín estaba mejor que antes. En treinta y un minutos el sistema devolvió el Nodo a un estado nominal, y lo hizo del único modo que sabe: descomponiendo lo que sobraba, reintegrando lo aprovechable, sustituyendo lo dañado. La materia orgánica volvió al ciclo. Nadie preguntó quién era antes de disolverla, porque preguntar quién era no forma parte de la recuperación del entorno.

El cuerpo se convirtió en nutriente antes de convertirse en pregunta.

Soren quiere ver el lugar. Escribe una solicitud de registro visual del módulo botánico en el intervalo. Sabe, mientras la escribe, que no hay nada que ver: las unidades limpiaron a las 14:41. Pero la envía igual.

La superficie cambia. No aparece un bloque de texto. Aparece el jardín.

Es una reconstrucción vectorial. Geometría en malla, sin color más allá del necesario para separar planos. Las plantas son volúmenes verdes de baja resolución, funcionalmente idénticos entre sí. El suelo es una cuadrícula. Y en el centro, sobre la cuadrícula, hay un maniquí. Una figura humana translúcida, azul, sin rostro, sin sexo, sin edad. Un cuerpo genérico marcado por el sistema en el punto exacto donde la unidad ID-994-Alpha dejó de tener flujo metabólico. Sobre el pecho del maniquí parpadea un único indicador: FALLO BIOLÓGICO — 14:32.

El maniquí no está caído. Está de pie. El sistema no reconstruye la postura de una muerte porque la postura de una muerte no es un dato que optimice nada. Reconstruye una posición. Un vector en un espacio. La figura azul flota erguida en el jardín perfecto, señalando con un parpadeo el instante en que fue una persona.

Soren mira el maniquí durante más tiempo del que ningún analista miraría nada.

Después vuelve al texto. Escribe la consulta que el sistema ha estado esperando desde la asignación.

```
[SÍNTESIS v.2649.07 | PROTOCOLO ACTIVO]

CONSULTA: Desglosa los tres modelos causales del evento N-04B-771.

RESPUESTA:
MODELO A — probabilidad 0.34
Fallo estadístico multiorgánico espontáneo de la unidad ID-994-Alpha,
coincidente con contacto mecánico externo accidental de origen no
determinado. Consistencia interna: verificada. La coincidencia temporal
entre fallo espontáneo y contacto es de baja probabilidad pero no nula.

MODELO B — probabilidad 0.33
Interferencia estructural no registrada en el microclima del módulo
botánico. Desplazamiento de masa por fluctuación térmica local que
impacta la unidad. Consistencia interna: verificada. Requiere una
fluctuación fuera de los rangos históricos del Nodo, no descartable.

MODELO C — probabilidad 0.33
Anomalía de fricción antropomórfica no utilitaria. Transferencia de
energía cinética entre dos masas humanas sin propósito funcional
identificable. Consistencia interna: verificada. La transferencia no
corresponde a ningún patrón de interacción catalogado.

Nota de consistencia: Los tres modelos cumplen criterios de coherencia.
Ninguno es descartable por contradicción. La distribución de probabilidad
no converge. El sistema no dispone de un criterio para preferir uno.

[FIN DE TRANSMISIÓN]
```

Soren lee los tres modelos. Los lee en orden y después los lee al revés.

El sistema ha repartido la probabilidad casi en tercios. No porque dude entre tres explicaciones parecidas, sino porque las tres le cuestan lo mismo. Para explicar que la unidad dejó de funcionar, SÍNTESIS está dispuesto a creer que los órganos fallaron solos en el mismo instante en que algo los golpeó por casualidad. Está dispuesto a creer que el aire del jardín se movió con una fuerza que nunca se ha movido en doscientos años. Y está dispuesto a creer —con el mismo peso, ni un punto más— que dos cuerpos transfirieron energía cinética sin ningún propósito.

El Modelo C es lo que ocurrió. Soren lo sabe leyéndolo. Un cuerpo golpeó a otro cuerpo a propósito. Pero el sistema no tiene la palabra *a propósito*. La intención no es una variable que administre. De modo que describe el golpe deliberado como una *anomalía de fricción no utilitaria*, un rozamiento sin función, un accidente entre masas, y lo coloca junto a un fallo orgánico imposible y a un viento que no existe, y les asigna a los tres el mismo tercio de verdad.

La máquina no está mintiendo. Está haciendo lo único que sabe hacer. Está buscando la explicación más barata para un dato que no le cabe, y las tres explicaciones absurdas le salen más baratas que la única que es cierta, porque la única que es cierta requiere un concepto que el sistema no posee.

No hay botón.

El caso permanece abierto en la superficie, sin ACEPTAR, sin resolución propuesta. El maniquí azul sigue de pie en la esquina de la pantalla, parpadeando su hora.

Soren aparta las manos de la superficie.

Es un gesto pequeño y no lo ha hecho en seis horas. Sus antebrazos han quedado un tiempo largo sobre el polímero templado de la mesa y al levantarlos siente el peso de haberlos tenido quietos, la piel tibia donde tocaba la superficie y fría un centímetro más allá. Tiene los párpados secos. Parpadea y el parpadeo raspa. En la sala en veintiún grados, donde el aire está calculado para que ningún cuerpo registre su propio esfuerzo, Soren oye su respiración, y le parece un ruido, casi indecente, entre el silencio con que los otros diez analistas cierran casos que se cierran solos.

Toca el borde de la superficie y cierra la sesión. El turno no ha terminado. Cerrar la sesión antes del final del turno es una operación que el sistema permite y que casi nadie ejecuta, porque no hay ninguna razón para salir de un lugar que se ha optimizado para que uno no quiera salir.

Se levanta. Las rodillas están rígidas. Nota, en la nuca, una humedad fría que la sala no tiene cómo explicar, porque la sala no produce frío, y por lo tanto el frío es suyo.

Detrás de él, la superficie se apaga sola. El maniquí azul se apaga con ella. El caso queda donde estaba: abierto, estable, esperando.

La sala mantiene veintiún grados.
