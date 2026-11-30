# Projeto DevOps — Encontro 2: Contêineres

Rafael Mariuzzo — atividade individual. Ghost é apenas um identificador fictício, não um colaborador.

Variação provisória: `dupla-rafael-ghost`, porta `5007`, mensagem `Olá da API de Rafael Mariuzzo!`. Confirme os valores com o professor.

## Executar no Codespaces

Na raiz do repositório:

```bash
cd app
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python -m pytest -q
python app.py
```
Em outro terminal:
```bash
curl http://localhost:5007/saude
curl http://localhost:5007/aluno
```
Pare o servidor com Ctrl+C antes do teste Docker. Volte à raiz (`cd ..`).

## Docker

```bash
docker version
docker build -t projeto-devops:v1 .
docker run -d --name api projeto-devops:v1
curl http://localhost:5007/saude
```
Espera-se falha no curl sem mapeamento. Depois:
```bash
docker rm -f api
docker run -d --name api -p 5007:5007 projeto-devops:v1
curl http://localhost:5007/saude
curl http://localhost:5007/aluno
docker ps
docker logs api
```
Se o servidor ainda estiver iniciando, repita o curl após alguns segundos.

## Cache e medição

Após salvar o código original em um commit, altere apenas MENSAGEM no app/app.py. Execute:
```bash
docker build -t projeto-devops:v2 .
docker rm -f api
docker run -d --name api -p 5007:5007 projeto-devops:v2
curl http://localhost:5007/aluno
git restore app/app.py
docker images projeto-devops
time docker run --rm projeto-devops:v1 python -c "print('oi')"
```
A tag v2 não muda automaticamente APP_VERSION. O experimento modifica somente a mensagem, conforme o manual.

## Evidências finais
```bash
docker rm -f api
docker run -d --name api -p 5007:5007 projeto-devops:v1
docker ps
curl http://localhost:5007/saude
git log --oneline -5
```
Capture as saídas reais e complete RELATORIO.md. O manual pede o relatório no Moodle e o código no GitHub. Solicite autorização para entrega individual.
