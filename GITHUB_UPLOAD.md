# 🚀 Instrucciones para Subir a GitHub

## Opción 1: Usar GitHub Desktop (Más Fácil)

1. **Descargar GitHub Desktop** (si no lo tienes):
   - Ve a https://desktop.github.com/
   - Descarga e instala

2. **Agregar el repositorio:**
   - Abre GitHub Desktop
   - File > Add Local Repository
   - Selecciona la carpeta: `C:\Users\hcabe\Downloads\PROYECTOS_N8N`
   - Click en "Add Repository"

3. **Publicar en GitHub:**
   - Click en "Publish repository" en la barra superior
   - Nombre sugerido: `smartflow-ai-chatbot`
   - Descripción: "Sistema de chatbot con IA y notificaciones automatizadas integrado con Bubble.io"
   - Elige si quieres que sea público o privado
   - Click en "Publish Repository"

¡Listo! Tu proyecto ya está en GitHub.

---

## Opción 2: Usar la Línea de Comandos

### Paso 1: Crear el repositorio en GitHub

1. Ve a https://github.com/new
2. Nombre del repositorio: `smartflow-ai-chatbot` (o el que prefieras)
3. Descripción: "Sistema de chatbot con IA y notificaciones automatizadas integrado con Bubble.io"
4. Elige Público o Privado
5. **NO marques** "Initialize this repository with a README" (ya lo tenemos)
6. Click en "Create repository"

### Paso 2: Conectar y subir desde la terminal

Copia estos comandos en PowerShell (reemplaza `TU-USUARIO` con tu usuario de GitHub):

```powershell
cd "C:\Users\hcabe\Downloads\PROYECTOS_N8N"

# Agregar el repositorio remoto
git remote add origin https://github.com/TU-USUARIO/smartflow-ai-chatbot.git

# Cambiar el nombre de la rama a 'main' (si es necesario)
git branch -M main

# Subir el código a GitHub
git push -u origin main
```

Cuando te pida credenciales:
- **Usuario:** Tu usuario de GitHub
- **Contraseña:** Usa un Personal Access Token (no tu contraseña normal)
  - Para crear un token: GitHub > Settings > Developer settings > Personal access tokens > Tokens (classic) > Generate new token

---

## Opción 3: Usar Visual Studio Code

1. **Abrir la carpeta en VS Code:**
   - File > Open Folder
   - Selecciona `C:\Users\hcabe\Downloads\PROYECTOS_N8N`

2. **Publicar en GitHub:**
   - Click en el icono de "Source Control" (panel izquierdo)
   - Click en "Publish to GitHub"
   - Selecciona si quieres que sea público o privado
   - Selecciona los archivos a incluir (todos)
   - Click en "OK"

VS Code se encargará del resto automáticamente.

---

## 📝 Después de Subir a GitHub

### Agregar más información al repositorio

1. Ve a tu repositorio en GitHub
2. Click en "Settings" > "General"
3. Agrega:
   - **Website:** https://hcaberocreus.bubbleapps.io/version-test?debug_mode=true
   - **Topics (etiquetas):** `chatbot`, `n8n`, `automation`, `ai`, `google-gemini`, `bubble-io`, `workflow`

### Configurar GitHub Pages (opcional)

Si quieres que el README se vea como una página web:
1. Settings > Pages
2. Source: Deploy from a branch
3. Branch: main > /root
4. Save

### Proteger información sensible

**IMPORTANTE:** Este repositorio no contiene credenciales sensibles (están en `.gitignore`), pero asegúrate de:
- **NO compartir** tus API keys de Google Gemini
- **NO compartir** los IDs completos de Google Sheets si son privados
- Considera hacer el repositorio privado si contiene información de negocio sensible

---

## 🔄 Comandos Útiles para el Futuro

### Cuando hagas cambios en los archivos:

```powershell
# Ver qué cambió
git status

# Agregar todos los cambios
git add .

# Crear un commit con descripción
git commit -m "Descripción de los cambios"

# Subir a GitHub
git push
```

### Para descargar cambios desde GitHub:

```powershell
git pull
```

---

## 📋 Nombre Sugerido y Descripción

**Nombre del Repo:** `smartflow-ai-chatbot`

**Descripción:**
```
Sistema de chatbot con IA y notificaciones automatizadas integrado con Bubble.io
```

**README Badge sugerido (opcional):**
```markdown
![n8n](https://img.shields.io/badge/n8n-Automation-ea4b71)
![Google Gemini](https://img.shields.io/badge/Google%20Gemini-AI-4285f4)
![Bubble.io](https://img.shields.io/badge/Bubble.io-Frontend-0052ff)
```

---

## ✅ Verificación

Después de subir, verifica que GitHub muestre:
- ✅ README.md con formato correcto
- ✅ 6 archivos totales
- ✅ Commit inicial con mensaje descriptivo

---

**¿Necesitas ayuda?** Avísame si tienes algún problema en cualquiera de los pasos.
