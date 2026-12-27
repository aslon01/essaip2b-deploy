# Image de l'app d'exemple, construite par .github/workflows/livrer.yml pour linux/amd64.
# Image de base épinglée par digest (mise à jour par Dependabot) ; utilisateur non root à UID numérique : runAsNonRoot
# refuse un nom d'utilisateur.
FROM docker.io/library/python:3.15.3-slim@sha256:0f67aa500f18586fe4e9bb124c4431661e28e5254fddab76027fc8b8fc751b8a
ARG APP_VERSION=inconnue
ENV APP_VERSION=$APP_VERSION \
    PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1
WORKDIR /app
COPY main.py .
USER 10001:10001
EXPOSE 8080
CMD ["python", "main.py"]
