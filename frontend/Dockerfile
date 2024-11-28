# Utiliser une image Python officielle
FROM python:3.9

# Définir le répertoire de travail
WORKDIR /app

# Copier les fichiers nécessaires
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copier le reste de l'application
COPY . .

# Définir le PYTHONPATH
ENV PYTHONPATH=/app

# Exposer le port sur lequel l'application s'exécute
EXPOSE 8501

# Commande pour lancer l'application
CMD ["python", "dashboard.py"]
