# CEASA – Guias de Rateio (Flask + Supabase)

## Rodar localmente
1. Crie `.env` a partir de `.env.example` com suas chaves do Supabase.
2. `pip install -r requirements.txt`
3. `python app.py` → http://localhost:5000

## Deploy gratuito (Render)
- `Procfile` e `requirements.txt` já prontos.
- Start command: `gunicorn app:app`
- Configure as variáveis no painel: `SUPABASE_URL`, `SUPABASE_ANON_KEY`, etc.
- Conecte um domínio em Settings → Custom Domains.
