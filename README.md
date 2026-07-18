# Sistema club 360
Sistema Club 360 es un proyecto creado en el marco de la materia grupal **Ingeniería de Software 2** de la **UNLP**.

Provee una plataforma web para un club de deportes, permitiendo que clientes registrados reserven clases con distintas modalidades, efectúen pagos en línea y den asistencia.

---

## ⚠️ Warning

Debido al desarrollo en un tiempo muy acotado, el proyecto abunda en desperfectos. Tiene mucho código repetido, malos diseños, IA y elementos harcodeados. El objetivo de la materia es lograr un sistema que sea consistente con su documentación, no evalúa la calidad del código.

---

## 👥 Equipo

- [Natalia Gentili](https://github.com/NataliaM-Gentili)
- [Sol Grassi](https://github.com/solgrassi)
- [Santiago Ferreyra](https://github.com/aure-lab)
- [Enzo Ferreira Santos](https://github.com/FerreiraEnzo)
- [Fiona Zyserman](https://github.com/fionazeta)

---

# 👨‍💻 Stack 
Herramientas tecnológicas utilizadas en el proyecto

### Backend

- Python 3
- Flask
- Flask-SQLAlchemy
- SQLite
- Flask-Mail
- APScheduler

### Frontend

- React + Vite
- JavaScript
- React Router
- React Toastify
- CSS

---

# 💻 Requisitos

- Python 3.10 o superior
- pip
- Node.js
- npm

---

# Instalación 

## Backend

Preparar el entorno virtual de flask

cd backend
python -m venv venv

source venv/bin/activate (Linux/Mac)
venv\Scripts\Activate.ps1 (Windows PowerShell)

pip install -r requirements.txt 
Levantar el backend, corre en http://localhost:8080

python run.py

---
 
## Frontend

Preparar el entorno del front (seleccionar React + JavaScript)

 cd frontend
 npm install
 Levantar el frontend, corre en http://localhost:5173/

 npm run dev
