# Executando o Projeto

Existem algumas formas de rodar a aplicação do Votify, as mais recomendadas são as que usam container por conta da facilidade, como Kubernetes e Docker, porém, também é possível executar tudo manualmente, o que é mais trabalhoso.

## Executando pelo Kubernetes / Helm (Recomendado para Produção)
Com o serviço de kubernetes já executando na máquina, você deverá ir em /helm/votify e executar o seguinte comando:
```bash
helm install votify . -n votify --create-namespace
```

O comando irá instalar e executar todas as partes da arquitetura do projeto (Servidor WEB, API, NGINX e MySQL)

## Executando pelo Docker (Recomendado para Desenvolvimento)
