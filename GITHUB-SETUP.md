# 📝 Guía Paso a Paso para Publicar en GitHub Pages

## 🔧 PASO 1: Instalar Git (OBLIGATORIO)

### Opción A: Descargar Git para Windows
1. Ve a: https://git-scm.com/download/win
2. Descarga "64-bit Git for Windows Setup"
3. Ejecuta el instalador
4. Usa las opciones por defecto (solo hacer clic en "Next")
5. Reinicia la terminal de VS Code después de instalar

### Opción B: Instalar via Chocolatey (si tienes)
```powershell
choco install git
```

### Opción C: Instalar via winget
```powershell
winget install --id Git.Git -e --source winget
```

## 🌐 PASO 2: Crear cuenta en GitHub

1. Ve a: https://github.com
2. Haz clic en "Sign up"
3. Crea tu cuenta (gratis)
4. Verifica tu email

## 📁 PASO 3: Crear repositorio en GitHub

1. Una vez logueado, haz clic en el botón verde "New" o "+"
2. Nombre del repositorio: `padel-club-manager`
3. Descripción: "Sistema de gestión para club de pádel"
4. Selecciona "Public" (para que GitHub Pages sea gratis)
5. NO marques "Add a README file" (ya tienes archivos)
6. Haz clic en "Create repository"

## 💻 PASO 4: Comandos para subir tu código (DESPUÉS DE INSTALAR GIT)

Ejecuta estos comandos uno por uno en la terminal de VS Code:

### Configurar Git por primera vez:
```bash
git config --global user.name "Tu Nombre"
git config --global user.email "tu-email@ejemplo.com"
```

### Preparar y subir archivos:
```bash
git init
git add .
git commit -m "Primera versión del gestor de pádel"
git branch -M main
git remote add origin https://github.com/TU_USUARIO/padel-club-manager.git
git push -u origin main
```

## 🚀 PASO 5: Activar GitHub Pages

1. Ve a tu repositorio en GitHub
2. Haz clic en "Settings" (pestaña superior)
3. Busca "Pages" en el menú lateral izquierdo
4. En "Source" selecciona "Deploy from a branch"
5. En "Branch" selecciona "main"
6. En "Folder" deja "/ (root)"
7. Haz clic en "Save"

## ✅ PASO 6: Tu aplicación estará disponible

En unos minutos (máximo 10), tu aplicación estará en:
```
https://TU_USUARIO.github.io/padel-club-manager/
```

GitHub te mostrará la URL exacta en la sección Pages.

## 🔄 PASO 7: Actualizar la aplicación en el futuro

Cuando hagas cambios a tu código:
```bash
git add .
git commit -m "Descripción de los cambios"
git push
```

Los cambios aparecerán automáticamente en tu sitio web.

## ⚠️ IMPORTANTE: Qué hacer AHORA

1. **PRIMERO:** Instala Git siguiendo el Paso 1
2. **SEGUNDO:** Crea tu cuenta en GitHub (Paso 2)
3. **TERCERO:** Avísame cuando tengas Git instalado para continuar

## 🎯 Ventajas de GitHub Pages:

✅ **Hosting gratuito** para siempre
✅ **HTTPS automático** (seguro)
✅ **Actualizaciones automáticas** cuando subes cambios
✅ **URL personalizada** disponible
✅ **Respaldo automático** de tu código
✅ **Control de versiones** completo
✅ **Ideal para portfolios** profesionales

¿Ya tienes Git instalado o necesitas ayuda con la instalación?