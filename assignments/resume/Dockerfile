FROM docker.io/library/python:3.12-slim

WORKDIR /site

COPY --chown=65534:65534 . .

EXPOSE 3030

USER 65534:65534

CMD ["python", "-m", "http.server", "3030", "--bind", "0.0.0.0"]
