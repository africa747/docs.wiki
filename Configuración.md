# Configuración del entorno de desarrollo

## Requisitos previos

Antes de empezar, asegúrate de tener instalado:

- **Git** (versión 2.x o superior)
- **Python** (versión 3.7 o superior)
- **Cuenta de GitHub**

# 1. Instalación de Python

Descarga Python desde [python.org](https://www.python.org/downloads/) para poder utilizar MkDocs.

**Importante:** Durante la instalación, marca la opción **"Add Python to PATH"**.

<img width="240" height="111" alt="image" src="https://github.com/user-attachments/assets/3cc40717-8d8f-46ff-9c5f-28f0ebf98b91" />

# 2. Instalación de Git

También es necesario tener instalado Git (en mi caso ya estaba instalado)

# 3. Creación de la carpeta del proyecto

Desde la terminal de Visual Studio Code o git creamos la carpeta del proyecto:

<img width="886" height="235" alt="image" src="https://github.com/user-attachments/assets/02fd3637-5c52-4c59-8647-46b499bfdc22" />

# 4. Creación del entorno virtual

Para aislar las dependencias del proyectotenemos que crear un entorno virtual de Python.

<img width="866" height="24" alt="image" src="https://github.com/user-attachments/assets/54d1520d-462d-479d-a64f-fbf4796341bd" />
<img width="886" height="67" alt="image" src="https://github.com/user-attachments/assets/b1d45cb1-3b44-4db3-a439-d892fc4c635c" />
Cuando el entorno virtual se activa aparece `(venv)` al inicio de la terminal.

# 5. Instalación de MkDocs y Material

Con el entorno virtual activado se instalaron MkDocs y el tema Material.

<img width="886" height="219" alt="image" src="https://github.com/user-attachments/assets/e1dcb232-5c4e-4576-bf8e-98bcdb555371" />

# 6. Creación del proyecto MkDocs

Inicializar el proyecto MkDocs

<img width="886" height="182" alt="image" src="https://github.com/user-attachments/assets/d68aaca2-3a09-465f-a46b-010c3d6a0a59" />

Este comando genera automáticamente:

```text
mkdocs.yml
docs/index.md
```

# 7. Configuración del archivo mkdocs.yml

Se configura el archivo `mkdocs.yml` para utilizar el tema Material y mejorar la navegación.

<img width="412" height="269" alt="image" src="https://github.com/user-attachments/assets/93b2684c-d441-4301-b48d-544475ac6618" />

# 8. Creación de la estructura de documentación

Dentro de la carpeta `docs` hemos creado las siguientes carpetas y archivos:

<img width="209" height="314" alt="image" src="https://github.com/user-attachments/assets/3faac030-ffd5-4ed4-b025-64991755b60e" />

# 9. Creación del contenido Markdown

Añadimos contenidos básicos en todos los archivos Markdown creados.

<img width="549" height="225" alt="image" src="https://github.com/user-attachments/assets/92a10533-b24f-477b-872c-80dbd81d2817" />

# 10. Inicializar Git en tu proyecto local

A la izquierda en VSC vamos a control de codigo y le damos a la opción de publicar repositorio

# 11. Creación del archivo .gitignore

Creamos un archivo `.gitignore/workflows/deploy.yml` para evitar subir archivos innecesarios al repositorio.

# 12. Creación del repositorio en GitHub

Con esto, si vamos a nuestro GitHub, podremos ver nuestro repositorio creado.

# 13. Configuración de permisos de GitHub Actions

Desde GitHub, dentro de nuestro repositorio, vamos a 
```text
Settings → Actions → General
```

Una vez ahí, en la sección 
```text
Workflow permissions
```

Seleccionamos la opción: 
```text
Read and write permissions
```
<img width="849" height="294" alt="image" src="https://github.com/user-attachments/assets/b57e2241-ef51-476f-98a2-66fb6116bc1b" />

Esto permite que GitHub Actions pueda publicar correctamente en la rama `gh-pages`.

# 14. Configuración de GitHub Pages

Ahora en vez de ir a la pestaña de Actions en Settings, vamos a Pages
```text
Settings → Pages
```
En la pestaña de source, dejaremos la opción predeterminada 
```text
Deploy from a branch
``` 
y elegimos que rama de nuestro proyecto queremos.
<img width="598" height="439" alt="image" src="https://github.com/user-attachments/assets/90d7a860-0886-4314-841b-2d1c379fb79a" />

# 15. Subida final de cambios

Después de configurar GitHub Actions hacemos nuestro primer commit:

<img width="886" height="314" alt="image" src="https://github.com/user-attachments/assets/d95f44ad-10e3-4757-9647-56ef59fde79a" />

# 16. Ejecución automática del despliegue

Tras realizar el push, GitHub Actions ejecuta automáticamente el workflow de despliegue.

El progreso se puede comprobar desde: 
```text
GitHub → Actions
```
<img width="886" height="315" alt="image" src="https://github.com/user-attachments/assets/d5712fb8-ff16-4731-bcbb-268ddc3a1117" />

Cuando el proceso finalizó correctamente apareció un check verde indicando que el despliegue fue exitoso.

# 17. Publicación de la documentación

La documentación queda publicada en GitHub Pages mediante la URL:

```text
https://africa747.github.io/docs
```
