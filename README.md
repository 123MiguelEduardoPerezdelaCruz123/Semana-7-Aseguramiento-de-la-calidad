# Proyecto de credenciales (Flask + Pytest + CI)

Pequeña app Flask con formulario de login, pruebas en Pytest y pipelines listos para GitHub Actions, GitLab CI y Jenkins.

## Ejecutar local
```bash
python -m venv venv
# Windows: venv\Scripts\activate
# macOS/Linux:
source venv/bin/activate
pip install -r requirements.txt
python app.py  # o: flask run --port=5001
```

## Probar
```bash
pytest -q
```

## CI
- GitHub Actions: `.github/workflows/ci.yml`
- GitLab CI: `.gitlab-ci.yml`
- Jenkins: `Jenkinsfile`
"# Semana-7-Aseguramiento-de-la-calidad"  
