# Zabbix Azure Extended Template

Este repositorio contiene una versión modificada y extendida del [template oficial de Zabbix para Azure](https://www.zabbix.com/la/integrations/azure), incluyendo soporte adicional para más servicios de la nube de Microsoft.

## Descripción

El template original de Zabbix para Azure permite la monitorización de varios servicios básicos de Azure mediante Azure Monitor.  
Esta versión personalizada amplía su alcance, añadiendo soporte para servicios adicionales como:

- **Azure Service Bus**  
- **Azure Cosmos DB (DocumentDB API)**  
- **Azure Storage Accounts**  
- **Azure App Services**  
- **Azure SQL Database**  
- **Azure Virtual Machines**  
- **Azure Virtual Network**  
- **Azure Key Vault**  
- **Azure Redis Cache**  
- Otros recursos relevantes detectados en Azure Monitor

El objetivo de esta plantilla extendida es ofrecer una solución de monitorización más completa y lista para usar, reduciendo la necesidad de configuraciones adicionales para estos servicios.

## Uso

1. Descargar el archivo `Azure full.yaml` desde este repositorio.
2. Importarlo en la interfaz de Zabbix (`Configuration → Templates → Import`).
3. Configurar las credenciales de Azure y permisos necesarios en Azure Monitor para acceder a los recursos deseados.
4. Vincular la plantilla al host correspondiente en Zabbix.

## Requisitos

- Zabbix Server 7.4.1 o superior.
- Permisos en Azure para leer métricas y logs de los recursos especificados.
- Configuración correcta de la autenticación con Azure Monitor.

## Créditos

- Plantilla base: [Zabbix Azure Integration](https://www.zabbix.com/la/integrations/azure)
- Modificaciones y servicios adicionales: **[@j3udiel](https://github.com/j3udiel)**

---
