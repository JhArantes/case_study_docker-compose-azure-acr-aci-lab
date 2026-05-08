# Docker, Docker Compose, Azure CLI, ACR e ACI

## Visão geral

Este repositório reúne dois estudos práticos sobre containers.

- `projects/out_stock`: aprendizado de Docker Compose com uma API Flask e um banco MySQL rodando no mesmo ambiente.
- `projects/getting-started-docker`: aprendizado de Docker CLI, Azure CLI, Azure Container Registry (ACR) e Azure Container Instances (ACI) a partir da imagem `list-manager`.

Os materiais de apoio usados no estudo estão em `docs/`, e o histórico publicado de comandos foi sanitizado em `notes/codigoCLI.safe.txt`.

| Projeto | Tema principal | Tecnologias | Objetivo |
| --- | --- | --- | --- |
| `out_stock` | Docker Compose | Flask, MySQL, Docker Compose, Postman | Subir API e banco em múltiplos containers |
| `getting-started-docker` | Docker CLI, Azure CLI, ACR e ACI | Node.js, Docker CLI, Azure CLI, ACR, ACI | Buildar, publicar e executar imagem na nuvem |

## Estrutura do repositório

```text
.
├── README.md
├── docs/
│   ├── FIAP - Azure ACI e ACR (1).pdf
│   └── FIAP - Docker Compose (2).pdf
├── notes/
│   ├── codigoCLI.safe.txt
│   └── codigoCLI.txt
├── projects/
│   ├── getting-started-docker/
│   │   └── app/
│   └── out_stock/
└── Aula-Resumo-Rep/
```

## Parte 1 — Docker Compose com `out_stock`

### Conceito

Docker permite empacotar uma aplicação com tudo o que ela precisa para rodar.

- Imagem é o molde da aplicação.
- Container é a execução da imagem.
- Dockerfile é o arquivo que descreve como a imagem será criada.
- Docker Compose é a ferramenta que define e sobe vários containers juntos por meio de um arquivo `docker-compose.yml`.
- `services` representam os containers gerenciados pelo Compose.
- `ports` fazem o mapeamento entre a máquina local e o container.
- `networks` permitem a comunicação interna entre os serviços.
- `volumes` persistem dados fora do ciclo de vida do container.
- `depends_on` define dependência de inicialização entre serviços, mas não garante que o banco já esteja pronto para receber conexões.

### Como aparece no projeto

O projeto está em `projects/out_stock` e usa:

- [app.py](projects/out_stock/app.py): API Flask com rotas `GET`, `POST`, `PUT` e `DELETE` para `/out_stock`.
- [Dockerfile](projects/out_stock/Dockerfile): cria a imagem da API em Python 3.9.
- [docker-compose.yml](projects/out_stock/docker-compose.yml): sobe a API e o MySQL juntos.

No `docker-compose.yml`:

- o serviço `db` usa a imagem `mysql`
- o serviço `app` usa `build: .` para construir a imagem localmente
- a API expõe `5000:5000`
- o MySQL expõe `3306:3306`
- a API acessa o banco pelo host interno `db`
- a rede `outstock_network` conecta os dois serviços
- o volume `db_data` persiste os dados do MySQL

Fluxo do ambiente:

```text
Postman ou navegador
        ↓
http://localhost:5000
        ↓
Container da API Flask
        ↓
Rede Docker interna
        ↓
Container MySQL
        ↓
Volume Docker com dados persistidos
```

No `Dockerfile` da API:

```dockerfile
FROM python:3.9
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
CMD ["python", "app.py"]
```

Esse fluxo mostra bem a sequência básica:

- `FROM`: imagem base
- `WORKDIR`: diretório de trabalho
- `COPY`: cópia dos arquivos para o container
- `RUN`: instalação das dependências
- `CMD`: comando padrão de inicialização

### Comandos usados

Para subir o projeto:

```bash
cd projects/out_stock
docker-compose --version
docker-compose up -d --build
docker-compose ps
docker-compose logs
```

Para inspecionar rede e volume:

```bash
docker network ls
docker network inspect <nome-da-rede>
docker volume ls
docker volume inspect <nome-do-volume>
```

Para acessar o MySQL dentro do container:

```bash
docker exec -it db mysql -u admdimdim -p
```

Consultas usadas na prática:

```sql
show databases;
use out_stock;
SELECT * FROM out_stock;
DESCRIBE out_stock;
SHOW TABLES;
SHOW GRANTS FOR admdimdim;
exit;
```

Para parar o ambiente:

```bash
docker-compose down
docker-compose down -v
```

### Testes com Postman

As rotas reais da API estão em `projects/out_stock/app.py`.

Verificação do serviço:

```http
GET http://localhost:5000/
```

Lista de registros:

```http
GET http://localhost:5000/out_stock
```

Criação de registro:

```http
POST http://localhost:5000/out_stock
Content-Type: application/json
```

```json
{
  "codigo": "001",
  "descricao": "Produto 1",
  "data_solicitacao": "2022-03-10"
}
```

Atualização:

```http
PUT http://localhost:5000/out_stock/1
Content-Type: application/json
```

```json
{
  "codigo": "001",
  "descricao": "Produto 1 atualizado",
  "data_solicitacao": "2022-03-09"
}
```

Remoção:

```http
DELETE http://localhost:5000/out_stock/1
```

Observação importante: no código atual, o `GET` retorna `id`, `code`, `description` e `date`, enquanto `POST` e `PUT` recebem `codigo`, `descricao` e `data_solicitacao`.

### O que aprendi

- Docker Compose facilita muito quando a aplicação depende de mais de um serviço.
- Rede Docker interna evita usar `localhost` entre containers.
- Volume é essencial quando existe banco de dados.
- `depends_on` ajuda na ordem, mas não resolve sozinho o tempo de prontidão do banco.
- Postman foi útil para validar o CRUD da API depois que os containers estavam no ar.

## Parte 2 — Docker CLI, Azure CLI, ACR e ACI com `getting-started-docker`

### Conceito

Nesta parte, o foco deixa de ser um ambiente com múltiplos serviços e passa para o fluxo manual de imagem e publicação.

- Docker CLI é a interface de linha de comando usada para buildar imagens, rodar containers, listar processos e criar tags.
- Azure CLI é a ferramenta de terminal para criar e administrar recursos na Azure.
- Azure Container Registry (ACR) é um registry privado para armazenar imagens Docker.
- Azure Container Instances (ACI) permite executar containers isolados na nuvem sem administrar máquinas virtuais.

Em termos práticos, o fluxo foi:

1. buildar a imagem localmente
2. testar o container com `docker run`
3. criar uma tag apontando para o ACR
4. fazer `docker push`
5. usar a imagem publicada em uma instância no ACI

### Como aparece no projeto

O projeto está em `projects/getting-started-docker/app`.

- [Dockerfile](projects/getting-started-docker/app/Dockerfile): cria a imagem `list-manager` com Node.js.
- [src/index.js](projects/getting-started-docker/app/src/index.js): sobe a aplicação na porta `3000`.
- a aplicação expõe rotas `/items` para listar, criar, atualizar e remover itens.

No `Dockerfile`:

```dockerfile
FROM node:12-alpine
RUN apk add --no-cache python3 g++ make
WORKDIR /app
COPY . .
RUN yarn install --production
CMD ["node", "src/index.js"]
EXPOSE 3000
```

Esse arquivo mostra um caso clássico de imagem de aplicação:

- base leve com Alpine
- instalação das dependências de build
- cópia do projeto
- instalação das dependências Node
- exposição da porta `3000`
- comando final para iniciar o servidor

### Comandos usados

Build da imagem:

```bash
cd projects/getting-started-docker/app
docker build -t list-manager .
```

Verificação de containers:

```bash
docker ps
docker ps -a
```

Execução local:

```bash
docker run --name list-manager -d -p 3000:3000 list-manager
```

Remoção do container:

```bash
docker rm list-manager -f
```

Criação do Resource Group:

```bash
az group create --name <RESOURCE_GROUP> --location <LOCATION>
```

Criação do ACR:

```bash
az acr create --resource-group <RESOURCE_GROUP> --name <ACR_NAME> --sku Basic
```

Login no ACR:

```bash
az acr login --name <ACR_NAME>
```

Tag correta da imagem:

```bash
docker tag <IMAGE_NAME> <ACR_LOGIN_SERVER>/<IMAGE_NAME>:v1
```

Push para o registry:

```bash
docker push <ACR_LOGIN_SERVER>/<IMAGE_NAME>:v1
```

Remoção da tag local:

```bash
docker rmi <ACR_LOGIN_SERVER>/<IMAGE_NAME>:v1 -f
```

Listagem de repositórios no ACR:

```bash
az acr repository list --name <ACR_NAME> --output table
```

Deploy em Azure Container Instances, com base no histórico da prática:

```powershell
az container create `
  --resource-group <RESOURCE_GROUP> `
  --name <CONTAINER_INSTANCE_NAME> `
  --image <ACR_LOGIN_SERVER>/<IMAGE_NAME>:v1 `
  --os-type Linux `
  --cpu 1 `
  --memory 1 `
  --registry-login-server <ACR_LOGIN_SERVER> `
  --registry-username <REGISTRY_USERNAME> `
  --registry-password <PASSWORD> `
  --ip-address Public `
  --dns-name-label <DNS_LABEL> `
  --ports 3000
```

### Erros encontrados e correções

#### 1. Nome do ACR com letras maiúsculas

Tentativa com erro:

```bash
az acr create --resource-group <RESOURCE_GROUP> --name <ACR_NAME_COM_MAIUSCULAS> --sku Basic
```

Mensagem:

```text
Registry name must use only lowercase.
```

Correção: usar apenas letras minúsculas no nome do registry.

#### 2. Uso incorreto de JSON no `az acr login`

Tentativa incorreta:

```bash
az acr login --name "loginServer": "<ACR_LOGIN_SERVER>",
```

Correção:

```bash
az acr login --name <ACR_NAME>
```

#### 3. Domínio errado: `azure.io` em vez de `azurecr.io`

Tentativa incorreta:

```bash
docker tag <IMAGE_NAME> <ACR_NAME>.azure.io/<IMAGE_NAME>:v1
docker push <ACR_NAME>.azure.io/<IMAGE_NAME>:v1
```

Correção:

```bash
docker tag <IMAGE_NAME> <ACR_LOGIN_SERVER>/<IMAGE_NAME>:v1
docker push <ACR_LOGIN_SERVER>/<IMAGE_NAME>:v1
```

#### 4. `tag does not exist`

Causa: tentativa de `push` antes de criar localmente a tag correta com o endereço do ACR.

Correção:

```bash
docker tag <IMAGE_NAME> <ACR_LOGIN_SERVER>/<IMAGE_NAME>:v1
docker push <ACR_LOGIN_SERVER>/<IMAGE_NAME>:v1
```

#### 5. Credenciais em linha de comando

No histórico original aparecem comandos com `--registry-password` preenchido. Isso funciona para estudo e teste, mas não deve ser publicado em texto puro.

#### 6. Quebra incorreta de comando no PowerShell

No histórico também aparecem tentativas de continuar `az container create` em linhas separadas sem usar a continuação correta do PowerShell. O resultado foram erros de parser com parâmetros soltos como `--resource-group` e `--image`.

### O que aprendi

- Docker CLI é ótimo para entender o ciclo completo de imagem e container de forma manual.
- O ACR entra quando a imagem deixa de ser só local e passa a ser publicada.
- O endereço correto do ACR faz diferença total no `docker tag` e no `docker push`.
- O ACI fecha o fluxo, porque permite consumir a imagem publicada diretamente na Azure.
- Em comandos de nuvem, segurança importa tanto quanto funcionamento.

## Diferença entre Docker CLI e Docker Compose

| Tema | Docker CLI | Docker Compose |
| --- | --- | --- |
| Uso principal | Operações manuais | Coordenação de múltiplos serviços |
| Arquivo principal | `Dockerfile` | `docker-compose.yml` |
| Exemplo típico | `docker run` | `docker-compose up -d` |
| Melhor cenário | Imagem única e testes pontuais | API + banco + rede + volume |
| Exemplo neste repositório | `getting-started-docker` | `out_stock` |

## Como executar os projetos

### `out_stock`

```bash
cd projects/out_stock
docker-compose up -d --build
docker-compose ps
docker-compose logs
```

Acessos:

- `http://localhost:5000`
- `http://localhost:5000/out_stock`

### `getting-started-docker`

```bash
cd projects/getting-started-docker/app
docker build -t list-manager .
docker run --name list-manager -d -p 3000:3000 list-manager
```

Acesso local:

- `http://localhost:3000`

## Cuidados de segurança

O arquivo `notes/codigoCLI.safe.txt` contém a versão sanitizada do histórico de comandos usado na prática. Informações como e-mails, IDs de assinatura, senhas, tokens, caminhos locais, hashes e identificadores sensíveis foram substituídas por placeholders.

O arquivo `notes/codigoCLI.txt` foi mantido apenas como referência local e não deve ser versionado se contiver dados reais.

Nunca publique em repositórios públicos:

- senhas
- tokens
- subscription IDs
- e-mails institucionais
- caminhos absolutos da máquina
- credenciais de banco
- comandos com secrets em texto puro

## Materiais de apoio

- `docs/FIAP - Docker Compose (2).pdf`
- `docs/FIAP - Azure ACI e ACR (1).pdf`
- `notes/codigoCLI.safe.txt`

## Checklist do aprendizado

- [x] Entender o conceito de imagem Docker
- [x] Entender o conceito de container
- [x] Criar imagem com Dockerfile
- [x] Subir container manualmente com Docker CLI
- [x] Mapear portas com `-p`
- [x] Usar Docker Compose para múltiplos serviços
- [x] Configurar API e MySQL no mesmo ambiente
- [x] Criar rede Docker
- [x] Criar volume Docker
- [x] Persistir dados do banco
- [x] Testar API com Postman
- [x] Usar Azure CLI
- [x] Criar Resource Group
- [x] Criar Azure Container Registry
- [x] Fazer login no ACR
- [x] Criar tag correta da imagem
- [x] Fazer push da imagem para o ACR
- [x] Usar Azure Container Instances
- [x] Corrigir erros de tag, domínio, autenticação e formatação de comando

## Conclusão

Esse repositório ajudou a conectar duas visões complementares. No `out_stock`, ficou claro como o Docker Compose simplifica um ambiente com API e banco, usando rede interna e volume para persistência. No `getting-started-docker`, o aprendizado foi mais manual: buildar, rodar, versionar a imagem, publicar no ACR e depois usá-la no ACI.

No fim, a prática não foi só sobre comandos. Ela ajudou a entender como containers isolam aplicações, como uma API conversa com o banco dentro de uma rede Docker, como o Postman valida o comportamento da API e como uma imagem pode sair do ambiente local e chegar a um registry e a uma instância na nuvem.
