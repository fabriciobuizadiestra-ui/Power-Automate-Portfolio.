# Diagrama de flujo (modelo simplificado del piloto)

```mermaid
flowchart TD
    A[Documento Word ficticio en SharePoint] --> B{¿Completo?}
    B -- No --> C[Aviso de faltantes por Outlook]
    C --> D[Pendiente de corrección]
    B -- Sí --> E[Solicitud de aprobación]
    E --> F{Decisión humana}
    F -- Devolver --> G[Notificación de devolución por Outlook]
    F -- Aprobar --> H[Conversión a PDF con OneDrive]
    H --> I[Archivo de PDF en SharePoint]
    I --> J[Aviso interno por Teams]
```

Diagrama documental. No representa un paquete importable ni una integración clínica en producción.
