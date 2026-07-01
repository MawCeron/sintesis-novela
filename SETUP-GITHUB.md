# Trabajando una novela con un repositorio de GITHUB

## 1. Crear Ramas de Trabajo

```bash
# Crear rama de desarrollo
git checkout -b draft
git push -u origin draft

# Crear rama para primer capítulo (opcional)
git checkout -b feature/cap-01
# Luego volta a main cuando termines
```

---

## 2. Estructura de Branches Recomendada

```
main/
  └─ Versión estable, capítulos finales revisados

draft/
  └─ Capítulos en progreso, compilación actual

feature/cap-X/
  └─ Rama individual por capítulo
  └─ Merge a draft cuando esté listo
```

---

## 3. Workflow Típico para Escribir un Capítulo

```bash
# 1. Estar en draft
git checkout draft
git pull origin draft

# 2. Crear rama de trabajo
git checkout -b feature/cap-02

# 3. Escribir el capítulo
# (editar CAP-02.md)

# 4. Hacer commits frecuentes
git add 04-capitulos/CAP-02.md
git commit -m "Cap 2: Primera interacción Soren-SÍNTESIS

- Soren recibe la Exception-Null
- Primer output de SÍNTESIS (establece tono)
- Explicación de 'ineficiencia cognitiva'"

# 5. Cuando termines, push
git push origin feature/cap-02

# 6. Abrir PR en GitHub
# (desde feature/cap-02 → draft)

# 7. Después de merge
git checkout draft
git pull origin draft
```

---

## 4. Archivos Importantes para Editar en GitHub

### .md files (Markdown)

Todos los documentos en el proyecto son .md y se ven perfectamente en GitHub:

- README.md
- /00-core/*.md
- /01-worldbuilding/*.md
- /02-personajes/*.md
- /03-narrativa/*.md
- /04-capitulos/*.md
- /05-recursos/*.md

### SÍNTESIS Outputs

Los outputs formateados se ven así en GitHub (usando triple backtick):

```
[SÍNTESIS v.2649.07 | PROTOCOLO ACTIVO]

CONSULTA: ejemplo

RESPUESTA: respuesta

[FIN DE TRANSMISIÓN]
```

---

## 5. Configuración de .gitignore (Ya Hecho)

El archivo `.gitignore` ya está configurado para:
- Ignorar archivos de sistema (.DS_Store, etc.)
- Ignorar IDEs (.vscode/, .idea/)
- Ignorar temporales (*.bak, *.tmp)

No necesitas cambiar nada.

---

## 6. Commits Frecuentes

**Recomendación:** Hacer commits pequeños y frecuentes

Ejemplo de commits buenos:

```
Cap 2: Primera interacción Soren-SÍNTESIS
Cap 2: Añadir output de SÍNTESIS que establece tono
Cap 2: Revisar prosa - eliminar adjetivos innecesarios
Docs: Actualizar INDICE.md con Cap 2
```

---

## 7. Chequeo Final Antes de Push

```bash
# Verificar que todo esté en orden
git status

# Ver commits
git log --oneline

# Verificar remoto configurado
git remote -v

# Si todo se ve bien:
git push -u origin main
```