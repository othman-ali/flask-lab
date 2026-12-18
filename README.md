# cognome-nome-flask-lab

Laboratorio 04.04: backend Flask + frontend Angular nello stesso repository.

## Avvio

**Backend** (terminale 1)
```bash
cd backend
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python app.py
```
Poi, in Codespaces, rendi **Public** la porta 5000 dalla scheda PORTS.

**Frontend** (terminale 2)
```bash
cd frontend
npm install
ng serve
```
Scrivi l'URL del backend (`.../api`) in `src/environments/environment.ts` e `environment.development.ts`.
