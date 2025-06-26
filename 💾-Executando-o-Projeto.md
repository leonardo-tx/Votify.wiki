# Executando o Projeto

Existem algumas formas de rodar a aplicação do Votify, as mais recomendadas são as que usam container por conta da facilidade, como Kubernetes e Docker, porém, também é possível executar tudo manualmente, o que é mais trabalhoso.

Nesse tópico será mostrado apenas como executar pelo Kubernetes utilizando o Helm e pelo composer do Docker. Porém antes de iniciar, é necessário clonar o projeto com o seguinte comando:
```bash
git clone git@github.com:leonardo-tx/Votify.git # Ou https://github.com/leonardo-tx/Votify.git
cd Votify
```

## Executando pelo Kubernetes / Helm (Recomendado para Produção)
Com o serviço de kubernetes já executando na máquina, você deverá ir em /helm/votify e executar o seguinte comando:
```bash
helm install votify . -n votify --create-namespace
```

O comando irá instalar e executar todas as partes da arquitetura do projeto (Servidor WEB, API, NGINX e MySQL). As imagens do Votify são resgatadas do DockerHub, já que estão testadas e prontas para execução em produção

## Executando pelo Docker (Recomendado para Desenvolvimento)

Há atualmente três dockers compose para o projeto, cada um engloba um ambiente diferente. Todos eles se encontram no diretório /docker.
- PROD: Lança todas as partes da arquitetura e executa todo o projeto em modo de produção.
- DEV: Lança todas as partes da arquitetura e executa todo o projeto em modo de desenvolvimento. Com a adição de Hot Reload para o ambiente WEB.
- TEST: Lança todas as partes da arquitetura e cria um grid selenium para executar todos os testes disponíveis.

É possível executar eles pelo Intellij de modo facilitado ou com os seguintes comandos:
```bash
# Executar ambiente de produção (Requer variáveis)
DB_PASSWORD=Admin@123
REFRESH_TOKEN_SECRET=V3RY_$ECRET_REFRESH_TOKEN_KEYyui943yriy384u5yu385ygu83
MAIL_HOST=smtp.gmail.com
MAIL_USERNAME=mailvotify@gmail.com
MAIL_PASSWORD=colocar_a_senha_do_app
MAIL_PORT=587
docker-compose -f docker-compose.yml up --build
# Executar ambiente de desenvolvimento
docker-compose -f docker-compose.dev.yml up --build
# Executar ambiente de testes
docker-compose -f docker-compose.test.yml up --build --abort-on-container-exit
```