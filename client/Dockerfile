# Utiliser une image Python officielle
FROM python:3.9

# Définir le répertoire de travail
WORKDIR /app

# Copier les fichiers nécessaires
COPY requirements.txt requirements.txt

# Installer hping3
RUN apt-get update && apt-get install -y hping3 && apt-get clean

# Installer les dépendances
RUN pip install --no-cache-dir -r requirements.txt

# Copier tout le contenu du projet
COPY . .

# Définir le PYTHONPATH
ENV PYTHONPATH=/app

# Exposer le port sur lequel FastAPI s'exécute
EXPOSE 8000

# Démarrer le service avec Uvicorn
CMD ["uvicorn", "zombie_script:app", "--host", "0.0.0.0", "--port", "8000"]
