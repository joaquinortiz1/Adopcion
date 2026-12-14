# Adopción de mascotas

Plataforma web que conecta a organizaciones de rescate animal con personas que quieren adoptar. Las organizaciones publican a sus mascotas y gestionan las adopciones; los usuarios buscan, postulan y agendan una visita.

Proyecto universitario desarrollado en 2023.

## Funcionalidades

- **Organizaciones:** registro de mascotas con fotos, especie, raza y sedes; control de vacunas y estado de salud; seguimiento después de la adopción.
- **Usuarios:** galería de mascotas disponibles, postulación a una adopción y agendamiento de citas.
- **Colectas:** las organizaciones crean campañas y los usuarios pueden donar.
- Inicio de sesión separado para usuarios y organizaciones.

## Tecnologías

Python · Django 4.2 · SQLite · HTML · CSS

## Cómo ejecutarlo

```bash
git clone https://github.com/joaquinortiz1/Adopcion.git
cd Adopcion
pip install "django>=4.2,<5" pillow
python manage.py migrate
python manage.py runserver
```

Luego abre http://127.0.0.1:8000 en el navegador.

## Autor

[Joaquín Ortiz Quenaya](https://github.com/joaquinortiz1)
