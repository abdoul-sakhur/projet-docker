# j'utilise python 3.11
FROM python:3.11-slim

# Le maintenancier 
LABEL maintainer="sarbaabdoulsacourou@gmail.com"

# Le répertoire de travail
WORKDIR /

# j'installe les paquets
RUN apt update -y && apt install -y \
    python3-dev \
    libsasl2-dev \
    libldap2-dev \
    libssl-dev \
    gcc \
    && rm -rf /var/lib/apt/lists/*

# je copie les fichiers du projet
COPY student_age.py /

# j'installe les paquets
COPY requirements.txt /

# j'installe les paquets
RUN pip3 install -r /requirements.txt

# Création du dossier de données et déclaration comme volume
RUN mkdir /data
VOLUME ["/data"]

# j'expose le port 5000
EXPOSE 5000

# Commande pour démarrer l'application au lancement du conteneur
CMD ["python3", "student_age.py"]