# Plan de desarrollo del dashboard de la influencer

## Objetivo y alcance

- Consolidar Instagram, TikTok y YouTube en un informe mensual en español. Distinguir cuánto cobra la influencer de cuánto venden los productos y mostrar dónde conviene revisar la inversión.
- Usar datos ficticios identificados como tales de noviembre frente a octubre de 2026. Incluir solo indicadores comerciales respaldados por esos datos, sin métricas de suscripción, satisfacción ni retención.
- Limitar la aplicación a `Proyecto_Dashboard_Influ/index.html`, con HTML semántico y clases de Tailwind CSS precompilado enlazado mediante CDN. Sin JavaScript, CSS propio, bibliotecas gráficas ni archivos de datos. La presentación necesita conexión.

## Tareas

1. Documentar este plan como lista en `Proyecto_Dashboard_Influ/planDesarrollo.md` tras la aprobación. Registrar cada tarea terminada en `progress.md` siguiendo las reglas del proyecto.
2. Preparar los datos de ambos meses.
   - Cubrir las nueve combinaciones de producto y plataforma por mes. Por campaña, definir fechas, cuenta, producto, publicaciones, impresiones, alcance, clics, ventas atribuidas, coste y desglose de interacciones.
   - Asignar cada venta a una sola campaña y un solo producto. Sumar alcances de campañas como alcance acumulado, no como personas únicas entre redes.
   - Calcular los totales de ambos meses y los subtotales por producto y plataforma con las fórmulas siguientes.
3. Diseñar la cabecera y el bloque de resultados.
   - Mostrar período, comparación, aviso de datos simulados y enlaces internos a las tres secciones.
   - Destacar comisiones, ventas, conversión, retorno y engagement con variación mensual. Añadir facturación bruta, coste y alcance como contexto. Usar puntos porcentuales para diferencias entre tasas.
4. Explicar los resultados en el bloque intermedio.
   - Mostrar el embudo alcance → clics → ventas con volúmenes y tasas de paso. Distinguir clics/alcance del CTR.
   - Comparar las tres plataformas y los tres productos con barras proporcionales en clases de ancho disponibles en Tailwind y valores exactos en texto. Destacar líderes en comisiones, retorno, conversión y engagement, indicando empates.
   - Desglosar publicaciones e interacciones por red y mostrar el engagement por producto.
5. Dar detalle operativo en el bloque inferior.
   - Productos: precio, ventas, facturación, comisiones, coste, conversión, engagement y ROI.
   - Plataformas: alcance, interacciones, engagement, ventas, conversión, comisiones, coste y retorno.
   - Campañas: fechas, cuenta, producto, alcance, clics, ventas, comisiones, coste y retorno.
   - Incluir listas preordenadas por comisiones de producto, retorno de plataforma y rendimiento de campaña. Usar enlaces internos y `details` con `summary` para consultar vistas predefinidas sin simular filtros dinámicos.
   - Señalar subidas y caídas de conversión frente al mes anterior con su magnitud y oportunidades de mejora cuando las comisiones no cubran el coste. Asociar cada aviso a una fila y una acción de revisión.
6. Validar el informe.
   - Recalcular las cifras de ambos períodos, comprobar que los tres desgloses cuadran con los KPI y verificar líderes, alertas, comparativas y denominadores nulos.
   - Verificar el enlace CSS, las clases disponibles, la navegación por teclado y el diseño en móvil y escritorio. Mantener jerarquía de títulos, contraste, encabezados de tabla y desplazamiento horizontal limitado a tablas anchas. No depender solo del color.
   - Confirmar que la aplicación usa únicamente el HTML y la hoja remota aprobada. Conservar los cambios previos ajenos a la tarea.

## Criterios de cálculo

- Una conversión equivale a una venta de una unidad. Precios: A 50 €, B 120 €, C 80 €. Comisión del 15 %: 7,50 €, 18 € y 12 € por unidad, respectivamente.
- Facturación bruta = suma de unidades por su precio. Ingresos de la influencer = comisiones, antes de descontar costes.
- Conversión = ventas / alcance. Engagement = (me gusta + comentarios + compartidos + guardados) / alcance. CTR = clics / impresiones. Expresar las tasas en porcentaje.
- Retorno = comisiones / coste publicitario, como múltiplo. ROI = (comisiones − coste publicitario) / coste publicitario, en porcentaje.
- Dividir sumas para calcular ratios agregados, sin promediar porcentajes. Redondear solo al presentar. Si el denominador es cero, mostrar «N/D» y excluir el resultado de clasificaciones y comparaciones no definidas.

## Registro de progreso

- Usar una lista numerada con nombre de tarea, solicitante «Planificación», fecha de realización, agente de IA y pasos enlazados a las secciones correspondientes. Registrar únicamente tareas realizadas.
