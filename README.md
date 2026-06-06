# Sistema de Consulta Archivística - Mejoras

Este repositorio contiene las mejoras de diseño responsivo y optimización de componentes para el Sistema de Consulta Archivística del Archivo Regional de Arequipa.

## Mejoras Implementadas
1. **Diseño Responsivo de 3 Breakpoints**:
   - **Móvil (< 768px)**: Menú de navegación inferior, paneles tipo slide y optimizaciones táctiles.
   - **Tablet (768px - 1100px)**: Auto-colapso del panel de filtros, distribución del detalle del documento y visor de PDF en pestañas (tabs) apiladas para evitar saturación visual.
   - **Escritorio (> 1100px)**: Paneles ajustables horizontales y verticales.
2. **Corrección del Visor PDF**:
   - Corrección de la segmentación de altura en los paneles de `react-resizable-panels` mediante el uso de propiedades Flex (`display: flex`) en lugar de depender exclusivamente de alturas absolutas.
   - Solución al problema de colapso de altura al 100% de zoom del navegador.
3. **Optimización Visual de Selección**:
   - Indicador visual claro en las tarjetas de documentos seleccionados.
