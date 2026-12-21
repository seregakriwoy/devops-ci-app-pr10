# devops-ci-app-pr10

Практическая работа № 10. Flask и Gunicorn, порт 5000, проверка /health.
Pylint → pytest → Docker build → smoke-test → GHCR.
Публикация ghcr.io/seregakriwoy/devops-ci-app-pr10 выполняется только при push в main.
Проверки PR выполняются без публикации. Конфигурация в .github/workflows/ci.yml.
