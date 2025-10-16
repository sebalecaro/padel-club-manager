# Guía para Publicar en GitHub Pages

## Pasos para publicar tu aplicación:

### 1. Crear repositorio en GitHub
1. Ve a github.com y crea una cuenta si no tienes
2. Crea un nuevo repositorio público llamado "padel-manager"
3. No agregues README, .gitignore o licencia (ya tienes archivos)

### 2. Subir tu código
```bash
# En tu carpeta del proyecto, ejecuta:
git init
git add .
git commit -m "Primera versión del gestor de pádel"
git branch -M main
git remote add origin https://github.com/TU_USUARIO/padel-manager.git
git push -u origin main
```

### 3. Activar GitHub Pages
1. Ve a tu repositorio en GitHub
2. Click en "Settings" > "Pages"
3. En "Source" selecciona "Deploy from a branch"
4. Selecciona "main" branch y "/ (root)"
5. Click "Save"

### 4. Tu aplicación estará disponible en:
`https://TU_USUARIO.github.io/padel-manager/`

## Ventajas de GitHub Pages:
- ✅ Completamente gratuito
- ✅ HTTPS automático (seguro)
- ✅ Actualizaciones automáticas cuando subes cambios
- ✅ URL personalizable
- ✅ Hosting confiable