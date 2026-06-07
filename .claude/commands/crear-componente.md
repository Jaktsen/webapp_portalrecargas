# Crear Componente

Crea un componente nuevo para el portal de recargas.

**Argumento:** $ARGUMENTS (nombre del componente, ej: "FormularioRecarga" o "TarjetaPlan react")

## Instrucciones

1. Parsea el argumento: el primer token es el nombre del componente, el segundo (si existe) es el framework (`react`, `vue`, `vanilla`). Si no se especifica framework, detecta cuál usa el proyecto o usa `vanilla` por defecto.

2. Crea el archivo del componente en la carpeta apropiada del proyecto con:
   - Estructura básica del componente
   - Props/parámetros documentados
   - Estilos básicos inline o en archivo separado según el proyecto
   - Un ejemplo de uso comentado al final

3. Si existe un archivo de índice o barrel (`index.js`, `index.ts`), exporta el componente desde ahí.

4. Confirma al usuario qué archivos creaste y cómo usarlo.
