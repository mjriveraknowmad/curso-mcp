# Curso MCP - Model Context Protocol

Repositorio educativo con ejemplos progresivos de servidores Model Context Protocol (MCP), siguiendo el curso de www.udemy.com/course/curso-de-mcp-para-agentes-de-ia-claude-vscode-y-github-copilot. Cada carpeta contiene un ejemplo diferente que demuestra capacidades específicas del protocolo MCP.

## 📋 Descripción de MCPs

### 02-primer-mcp
**Primer Servidor MCP - Conceptos Básicos**

Servidor introductorio que demuestra los fundamentos de MCP:
- **Herramientas**: Multiplicación de dos números
- **Recursos Dinámicos**: Endpoint para saludar a personas por nombre
- **Stack**: TypeScript, Zod para validación de esquemas
- **Propósito**: Aprender la estructura básica de un servidor MCP, registro de herramientas y recursos

### 03-calculadora-mcp
**Servidor MCP - Calculadora Completa**

Servidor de calculadora con operaciones matemáticas básicas:
- **Herramientas**:
  - `sumar`: Suma dos números
  - `restar`: Resta dos números
  - `multiplicar`: Multiplica dos números
  - `dividir`: Divide dos números
- **Stack**: TypeScript, Zod para validación
- **Propósito**: Demostrar el registro de múltiples herramientas en un servidor MCP y manejo de operaciones matemáticas

### 04-monedas-mcp
**Servidor MCP - Conversor de Monedas**

Servidor que integra con APIs externas para conversión de monedas:
- **Herramientas**:
  - `convertir_monedas`: Obtiene el valor actual de cualquier moneda (USD, EUR, etc) respecto a USD
  - `conversor_tipo_cambio`: Convierte una cantidad de una moneda a otra
- **APIs Utilizadas**: MoneyConvert API
- **Stack**: JavaScript, Zod para validación
- **Propósito**: Aprender a integrar servidores MCP con APIs externas y manejo de respuestas JSON

### 05-tiempo-mcp
**Servidor MCP - Información Meteorológica**

Servidor que proporciona datos climáticos en tiempo real:
- **Herramientas**:
  - `el_tiempo_de_una_ciudad`: Obtiene información meteorológica actual de cualquier ciudad (temperatura, precipitación, etc)
- **APIs Utilizadas**: 
  - Open-Meteo Geocoding API (búsqueda de ciudades)
  - Open-Meteo Weather API (datos climáticos)
- **Stack**: JavaScript, Zod para validación
- **Propósito**: Demostrar consultas a múltiples APIs externas, geocodificación y manejo de datos geoespaciales

### 06-proyectos-mcp
**Servidor MCP - Gestión de Proyectos**

Servidor que se integra con una API REST local para gestionar proyectos:
- **Herramientas**:
  - `guardar_proyecto`: Crea un nuevo proyecto
  - `actualizar_proyecto`: Actualiza datos de un proyecto existente
  - `obtener_proyectos`: Obtiene lista de todos los proyectos
  - `obtener_proyecto`: Obtiene detalles de un proyecto específico
  - `eliminar_proyecto`: Elimina un proyecto
  - `cargar_imagen`: Carga una imagen asociada a un proyecto
- **API Backend**: API REST Node.js en `api-rest-node-proyectos` (puerto 3977)
- **Stack**: JavaScript, Zod para validación, FormData para upload de archivos
- **Propósito**: Integración completa MCP + API REST, CRUD completo, manejo de archivos y uploads

## 🚀 Estructura del Proyecto

```
curso-mcp/
├── 02-primer-mcp/          # Ejemplo básico MCP
├── 03-calculadora-mcp/     # Calculadora multi-operación
├── 04-monedas-mcp/         # Conversor de monedas
├── 05-tiempo-mcp/          # Información meteorológica
├── 06-proyectos-mcp/       # CRUD de proyectos
└── api-rest-node-proyectos/ # Backend API para 06-proyectos-mcp
    ├── controllers/
    ├── database/
    ├── models/
    ├── routes/
    └── uploads/
```

## 🛠️ Requisitos

- Node.js 18+
- npm o yarn
- Para 06-proyectos-mcp: API REST corriendo en puerto 3977

