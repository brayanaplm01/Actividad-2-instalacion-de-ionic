# Visor de Perfiles de Usuario - Ionic App

Este es un proyecto de demostración desarrollado con **Ionic Framework** usando la plantilla de **Tabs**. La aplicación muestra la instalación y configuración básica de Ionic y sus dependencias.

## Requisitos Previos

- **Node.js** (versión 14 o superior)
- **npm** (incluido con Node.js)
- **Ionic CLI** (instalado globalmente)

## Cómo Iniciar la Aplicación

### 1. Instalar dependencias (solo la primera vez)
```bash
npm install
```

### 2. Ejecutar la aplicación en modo desarrollo
```bash
ionic serve
```

### 3. Ver la aplicación
- La aplicación se abrirá automáticamente en tu navegador predeterminado
- Por defecto se ejecuta en: `http://localhost:8100`
- Si no se abre automáticamente, copia la URL en tu navegador

## Comandos Útiles

| Comando | Descripción |
|---------|-------------|
| `ionic serve` | Inicia el servidor de desarrollo |
| `ionic serve --lab` | Inicia con vista de múltiples plataformas |
| `ionic build` | Construye la aplicación para producción |
| `ionic capacitor add android` | Añade soporte para Android |
| `ionic capacitor add ios` | Añade soporte para iOS |

## Estructura del Proyecto

```
visor-perfiles/
├── src/
│   ├── app/
│   │   ├── tabs/           # Estructura principal de tabs
│   │   ├── tab1/           # Primera pestaña
│   │   ├── tab2/           # Segunda pestaña
│   │   └── tab3/           # Tercera pestaña
│   ├── assets/             # Recursos estáticos
│   └── theme/              # Estilos personalizados
├── android/                # Proyecto Android (si se añade)
├── ios/                    # Proyecto iOS (si se añade)
└── www/                    # Archivos compilados
```

## Notas

- El servidor de desarrollo se recarga automáticamente cuando haces cambios en el código
- Para detener el servidor, presiona `Ctrl + C` en la terminal
- La aplicación incluye tres pestañas de ejemplo con navegación funcional

## Objetivo Cumplido

Esta aplicación demuestra:
-  Instalación exitosa de Ionic CLI y dependencias
-  Creación de proyecto tipo Tabs
-  Ejecución funcional en navegador
-  Programa completamente operativo

---

**Desarrollado por:** [Tu Nombre]  
**Materia:** Aplicaciones Móviles I  
**Actividad:** Instalación y primer programa en Ionic
