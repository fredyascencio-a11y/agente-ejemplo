# Subir a Git y desplegar en Railway

Igual en Mac (Terminal) y Windows (PowerShell).

## 0. Una sola vez
Instalar **Git**, **GitHub CLI (gh)** y **Railway CLI**. Luego:

```
gh auth login
railway login
```

## 1. Subir a GitHub
```
cd ~/Desktop/agente_ejemplo
git init -b main
git add .
git commit -m "Primer commit"
gh repo create agente-ejemplo --public --source=. --push
```

## 2. Desplegar en Railway
```
railway init --name agente-ejemplo
railway add --service agente-ejemplo --repo TU_USUARIO/agente-ejemplo
railway domain
```
En el panel de Railway → **Variables**, agrega `GROQ_API_KEY` con tu clave.

## 3. Probar
Abre el dominio que dio `railway domain` y añade `/health`.

## 4. Actualizar
```
git add .
git commit -m "Cambio"
git push
```
Railway vuelve a publicar solo.

> La clave nunca se sube a Git: `.env` está en `.gitignore`.
