# 🏓 Gestión de Pádel - Club Deportivo

Una aplicación web completa para gestionar contenido relacionado con pádel, incluyendo jugadores, parejas, partidos y resultados.

## 🚀 Características

### ✨ Funcionalidades Principales
- **Gestión de Jugadores**: Agregar, editar y eliminar jugadores con información detallada
- **Formación de Parejas**: Crear parejas automáticamente o manualmente
- **Registro de Partidos**: Programar partidos y registrar resultados
- **Tabla de Resultados**: Sistema de puntuación y rankings automáticos
- **Información de Pádel**: Sección educativa sobre reglas y dimensiones

### 🎯 Características Técnicas
- **Responsive Design**: Optimizado para dispositivos móviles y escritorio
- **Almacenamiento Local**: Los datos se guardan en localStorage del navegador
- **Interfaz Intuitiva**: Navegación fácil con modales y formularios interactivos
- **Exportación de Datos**: Posibilidad de exportar resultados en formato CSV
- **Notificaciones**: Sistema de feedback visual para acciones del usuario

## 🛠️ Tecnologías Utilizadas

- **Frontend**: HTML5, CSS3, JavaScript (Vanilla)
- **Estilos**: CSS Grid, Flexbox, Animations
- **Iconos**: Font Awesome
- **Almacenamiento**: LocalStorage API

## 📁 Estructura del Proyecto

```
pryecto padel/
├── .github/
│   └── copilot-instructions.md
├── .vscode/
│   └── tasks.json
├── css/
│   └── styles.css
├── js/
│   └── app.js
├── images/
├── index.html
└── README.md
```

## 🚀 Instalación y Uso

### Prerrequisitos
- Navegador web moderno (Chrome, Firefox, Safari, Edge)
- Servidor web local (opcional para desarrollo)

### Ejecución

#### Opción 1: Abrir directamente
1. Abre el archivo `index.html` en tu navegador web

#### Opción 2: Servidor local (Recomendado)
1. Asegúrate de tener Python instalado
2. Abre una terminal en el directorio del proyecto
3. Ejecuta: `python -m http.server 8000`
4. Abre tu navegador en: `http://localhost:8000`

#### Opción 3: VS Code Task
1. Abre el proyecto en VS Code
2. Presiona `Ctrl+Shift+P` (o `Cmd+Shift+P` en Mac)
3. Escribe "Tasks: Run Task"
4. Selecciona "Servir Aplicación Pádel"
5. La aplicación se abrirá automáticamente

## 📖 Guía de Uso

### 1. Gestión de Jugadores
- **Agregar**: Haz clic en "Agregar Jugador" y completa el formulario
- **Buscar**: Usa la barra de búsqueda para filtrar jugadores
- **Editar/Eliminar**: Usa los botones de acción en cada tarjeta de jugador

### 2. Formación de Parejas
- Selecciona dos jugadores diferentes
- Opcionalmente, asigna un nombre personalizado a la pareja
- Las parejas no pueden duplicarse

### 3. Registro de Partidos
- Selecciona dos parejas diferentes
- Configura fecha, hora y pista
- Opcionalmente, registra el resultado si ya se jugó

### 4. Tabla de Resultados
- Se actualiza automáticamente con cada partido jugado
- Sistema de puntuación: 3 puntos por victoria + 1 punto por partido jugado
- Exporta los resultados en formato CSV

## 🎮 Funcionalidades Detalladas

### Sistema de Puntuación
- **3 puntos** por cada partido ganado
- **1 punto** por cada partido jugado
- Ordenamiento por puntos totales y porcentaje de victoria

### Validaciones
- No se pueden formar parejas con el mismo jugador
- No se pueden enfrentar parejas duplicadas
- Validación de resultados de sets en partidos

### Datos de Ejemplo
La aplicación incluye 4 jugadores de ejemplo para facilitar las pruebas:
- Carlos González (Avanzado)
- María López (Intermedio)
- José Martínez (Avanzado)
- Ana Rodríguez (Intermedio)

## 🎨 Personalización

### Colores y Estilos
Los colores principales se pueden modificar en `css/styles.css`:
- Azul principal: `#3498db`
- Azul oscuro: `#2c3e50`
- Verde éxito: `#27ae60`
- Rojo error: `#e74c3c`

### Agregar Nuevas Funcionalidades
El código está estructurado en clases para facilitar la extensión:
- `PadelManager`: Clase principal que maneja toda la lógica
- Métodos organizados por funcionalidad (jugadores, parejas, partidos)

## 📱 Responsive Design

La aplicación está optimizada para diferentes tamaños de pantalla:
- **Desktop**: Grid completo con todas las características
- **Tablet**: Adaptación de columnas y espaciado
- **Mobile**: Navegación hamburguesa y layout vertical

## 🔧 Desarrollo

### Agregar Nuevas Características
1. Modifica la clase `PadelManager` en `js/app.js`
2. Actualiza los estilos en `css/styles.css`
3. Agrega nuevos elementos HTML si es necesario

### Estructura de Datos
Los datos se almacenan en localStorage con las siguientes estructuras:

```javascript
// Jugador
{
    id: number,
    nombre: string,
    apellido: string,
    edad: number,
    nivel: string,
    telefono: string,
    email: string,
    fechaRegistro: string
}

// Pareja
{
    id: number,
    jugador1: Jugador,
    jugador2: Jugador,
    nombre: string,
    fechaFormacion: string,
    partidosJugados: number,
    partidosGanados: number,
    partidosPerdidos: number,
    setsAFavor: number,
    setsEnContra: number
}

// Partido
{
    id: number,
    pareja1: Pareja,
    pareja2: Pareja,
    fecha: string,
    hora: string,
    pista: string,
    estado: string,
    resultado?: {
        sets: Array,
        ganador: string,
        setsGanadosP1: number,
        setsGanadosP2: number
    }
}
```

## 🤝 Contribución

1. Fork el proyecto
2. Crea una rama para tu característica (`git checkout -b feature/AmazingFeature`)
3. Commit tus cambios (`git commit -m 'Add some AmazingFeature'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request

## 📄 Licencia

Este proyecto está bajo la Licencia MIT. Consulta el archivo `LICENSE` para más detalles.

## 👥 Autor

**Sebastián** - Proyecto INACAP

## 🙏 Agradecimientos

- Font Awesome por los iconos
- Google Fonts por las tipografías
- Comunidad de desarrolladores por las mejores prácticas

---

¡Disfruta gestionando tu club de pádel! 🏓