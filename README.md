# Cuadre PILA — valor Empleado por administradora vs. bolsa de deducciones

Herramienta de control interno para conciliar el **valor a cargo del empleado** de la
planilla PILA contra las **bolsas de deducciones** de SIIF, por subunidad ejecutora y
por administradora.

Desarrollada para la Dirección Seccional de Administración Judicial.

**▶ [Abrir la herramienta](https://clauderama6-bot.github.io/cuadre-pila/)**

---

## Para qué sirve

El pago de la planilla PILA es **empleado + patrón**. El patrón está comprometido
presupuestalmente por un valor fijo, así que si lo recaudado en la bolsa de
deducciones no alcanza a cubrir el valor Empleado que exige PILA, la planilla no se
puede pagar completa. La diferencia hay que identificarla **por administradora y por
subunidad**, porque ese es el importe que el patrón tendría que asumir.

## Los datos no salen de su equipo

Todo el procesamiento ocurre dentro del navegador. La página **no envía ningún
archivo a ningún servidor**, no usa servicios externos y no guarda nada. Puede
descargar el archivo `index.html` y abrirlo sin conexión a internet: funciona igual,
porque trae la librería de lectura de Excel incorporada.

## Qué archivos recibe

| Archivo | Qué es |
|---|---|
| Resumen de Pago por Administradora | La planilla PILA. Una general con las subunidades en columnas, o una por subunidad. |
| Bolsa de deducciones | El reporte de deducciones de SIIF de cada subunidad. |

Acepta `.xlsx`, `.xls` y `.csv`. Se pueden cargar varias planillas a la vez: el valor
Empleado se suma por subunidad y por administradora.

## Cómo trabaja

**De la planilla** toma las filas de detalle —las que traen código y NIT—, ignora las
filas de grupo y la de TOTAL, y **agrupa por NIT**, porque una misma entidad puede
venir en varias filas con códigos distintos (Mutual Ser como EPS048 y ESSC07, Nueva
EPS como EPS037 y EPS041, Coosalud como EPS042 y ESSC24). Después verifica su propia
lectura contra la fila TOTAL del archivo.

**De la bolsa** filtra los conceptos que empiezan por `DTOS EMPLEADO` —EPS privadas,
pensión sector privado, pensión sector público y fondo de solidaridad— y descarta
todo lo demás: libranzas, sindicatos, cooperativas, embargos, retenciones, medicina
prepagada, AFC y aportes patronales. Agrupa por el NIT del beneficiario de la
deducción, que es la llave del cruce, y suma. Eso resuelve el fraccionamiento: las
administradoras de pensiones vienen en dos renglones —pensión y fondo de
solidaridad— que sumados dan el valor Empleado.

**Separa por orden de pago**, porque la bolsa mezcla la nómina general con las
adicionales. A cada planilla le propone su orden comparando administradora por
administradora, e indica cuántas coinciden al peso.

## Qué entrega

- Totales por subunidad: Empleado PILA, bolsa, diferencia neta, faltante y sobrante.
- Detalle por administradora, con una columna por planilla cuando hay varias.
- Hallazgos agrupados: faltantes que debe cubrir el patrón, sobrantes deducidos de
  más, y **pares que se compensan exactamente**, que casi siempre significan una
  deducción registrada contra el tercero equivocado.
- Exportación a CSV y versión imprimible.

### Cómo leer la diferencia

| Signo | Significa | Consecuencia |
|---|---|---|
| Positivo | PILA exige más de lo que se dedujo | Faltante: el patrón debe cubrirlo |
| Negativo | Se dedujo más de lo que PILA exige | Sobrante sin destino en esta planilla |

El **faltante bruto** —la suma de las diferencias positivas— es el que hay que
fondear si el pago se hace tercero por tercero, porque el sobrante de una
administradora no compensa el faltante de otra. El neto solo sirve como referencia
global.

## Nombres de archivo que se reconocen solos

| Se llama así | Se interpreta como |
|---|---|
| `UE 02.xlsx`, `ue 08.xlsx`, `SUBUNIDAD 09.xlsx` | Bolsa de deducciones de esa subunidad |
| `NOMINA GENERAL.xlsx` | Planilla general, con las subunidades en columnas |
| `PLANILLA PILA … UNIDAD 08 …` | Planilla de la subunidad 08 |

Todo es corregible a mano en la pantalla de carga, incluidas las columnas del archivo.

## Advertencia

Es una herramienta de apoyo al control interno, **no la liquidación oficial**. Antes
de gestionar ajustes, correcciones o traslados presupuestales, confronte los
resultados contra SIIF y contra la planilla del operador.
