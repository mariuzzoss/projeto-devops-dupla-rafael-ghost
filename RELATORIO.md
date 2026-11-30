# Relatório — Encontro 2: Contêineres

## Identificação
- Aluno A: Rafael Mariuzzo
- Aluno B: Ghost (identificador fictício; atividade individual)
- NOME_DUPLA: dupla-rafael-ghost
- MENSAGEM: Olá da API de Rafael Mariuzzo!
- PORTA: 5007 (provisória)
- Usuário GitHub: [preencher]
- Repositório: [preencher após publicação]

## Parte 1 — Registro individual
Preencher com suas próprias palavras após executar o README.

1. O que fiz: [arquivos, comandos e papel desempenhado]
2. O que aprendi: [Dockerfile, imagem e contêiner]
3. Do Dockerfile ao contêiner: [sequência build, run, curl]
4. Contêiner x máquina virtual: [diferença e medida real]
5. Dificuldade e solução: [registrar ocorrência real]
6. Dúvida restante: [registrar]
7. Extra A: [explicar cache de dependências e comparar com o build v2]
8. Extra B (adaptado à execução individual): [listar etapas de configuração manual e explicar quais o Docker evita]

## Parte 2 — Previsões e resultados

| Passo | Previsão técnica de referência | Resultado observado |
|---|---|---|
| 3. Rotas /saude e /aluno | Status ok, versão v1; nome e mensagem configurados. Dois testes devem passar. | [executar] |
| 6. Sem mapear a porta | Curl no localhost deve falhar se nenhum outro processo ocupar a porta. Com -p deve funcionar. | [executar] |
| 7. Alteração de MENSAGEM | Camadas anteriores à cópia do código devem ser reaproveitadas, se o cache estiver disponível. | [executar] |

### Contêiner x máquina virtual
| Característica | Máquina virtual | Contêiner |
|---|---|---|
| Sistema operacional completo próprio | Sim | Não; compartilha kernel |
| Tamanho | Geralmente GB | [SIZE da imagem] |
| Tempo de início | Geralmente segundos a minutos | [real do time docker run] |
| Compartilhamento | Hardware virtualizado | Kernel do hospedeiro Linux |

### Evidências
- Imagem prevista: projeto-devops:v1
- Porta mapeada: 5007:5007
- Dockerfile: linha 6, EXPOSE 5007
- Print 1: [docker ps real]
- Print 2: [curl real]

### Linha do tempo
Cole aqui `git log --oneline -5` e explique cada commit real. Não há histórico de um segundo colaborador.

### Um problema e a solução
[Descrever um problema efetivamente encontrado e a solução utilizada.]

### Aprendizados em três frases
[Escrever três frases próprias após a prática.]
