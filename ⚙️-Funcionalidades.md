# Funcionalidades
Nesse tópico será mostrado as funcionalidades feitas e não feitas, baseado no documento de requisitos inicial disponibilizado pelo professor do Projeto de Bloco.

## Funcionalidades Implementadas

### 1.​ Cadastro e Autenticação de Usuários:
- Registro de novos usuários com validação de email.
- Login seguro com autenticação via email e senha.
- Recuperação de senha e funcionalidades de segurança (autenticação
multifatorial, caso necessário).

### 2.​ Criação de Votações:
- Usuários podem criar novas votações definindo o título, descrição, data
de início e término, e opções de votação.
- Suporte para votação com múltiplas opções ou apenas uma opção de escolha.
- Opções de votação anônima ou com registro dos usuários que participaram. (Internamente existe o registro, mas ainda não é disponibilizado pela API)

### 3.​ Participação nas Votações:
- Usuários podem visualizar as votações abertas e participar das que estão
disponíveis.
- O sistema verifica se o usuário já votou, evitando votos duplicados.
- Possibilidade de votar em uma única opção ou, em alguns casos, múltiplas
opções, dependendo do tipo de votação configurada.

### 4.​ Visualização de Resultados:
- Resultados em tempo real, com gráficos de barras ou pizza, para mostrar a
distribuição dos votos. (Os resultados são em tempo real, mas falta os gráficos)
- Atualização automática dos resultados conforme os votos são registrados.
- Relatórios detalhados de votos, incluindo total de participantes e opções mais
votadas.

### 5.​ Controle de Privacidade e Anonimato:
- Opção para as votações serem anônimas (sem registro de quem votou) ou
públicas (registro de votos para fins de auditoria). (Lógica implementada, mas sem endpoint)

### 7.​ Gestão de Votações:
- Criador da enquete pode gerenciar as votações criadas, com a opção de editar ou
cancelar enquetes ativas. (Só é possível por enquanto apenas cancelar pela API)

### 8.​ Controle de Acesso e Permissões:
- Definição de permissões para diferentes tipos de usuários (administradores,
votantes, etc.).
- O criador da enquete pode editar e excluir votações, enquanto votantes só podem
participar e visualizar resultados.

## Funcionalidades não implementadas

### 5.​ Controle de Privacidade e Anonimato:
- Opção de esconder os resultados até o término da votação ou mostrá-los
imediatamente após o voto.
- Sistema de verificação de IP para impedir votos múltiplos da mesma pessoa (se
necessário).

### 6.​ Notificações:
- Notificação por email ou dentro da plataforma para informar os usuários sobre
novas votações, prazos de votação e quando a votação estiver prestes a
encerrar.
- Alerta quando os resultados estiverem disponíveis.

### 7.​ Gestão de Votações:
- Controle sobre o tempo de duração da votação, com possibilidade de extender
ou finalizar prematuramente, conforme necessidade.
- Funcionalidade de remoção de votos inválidos, caso haja alguma suspeita de
manipulação ou fraude.

### 8.​ Controle de Acesso e Permissões:
- Restrição de acesso a certas votações, caso o administrador deseje limitar a
participação (por exemplo, apenas para usuários autenticados ou convidados).

### 9.​ Sistema de Feedback:
- Após votar, os usuários podem deixar comentários ou feedback sobre a votação,
caso o administrador permita.
- Sistema de validação para garantir que os comentários sejam construtivos e
dentro das regras da plataforma.

### Possíveis Extensões:

### 1.​ Integração com Redes Sociais:
- Permitir que os usuários compartilhem votações em suas redes sociais
(Facebook, Twitter, etc.), aumentando o alcance da votação.
- Opção para login via redes sociais (Google, Facebook, Twitter) para facilitar o
registro e login.

### 2.​ Análise de Votos Detalhada:
- Gráficos avançados de distribuição dos votos (ex: gráficos de barras, linhas,
radar, etc.) para uma visualização mais detalhada.
- Relatórios exportáveis (CSV, PDF) para análise posterior dos resultados.
- Histórico das votações anteriores, permitindo comparar resultados ao longo do
tempo.

### 3.​ Votação com Propostas de Texto (Votação com Argumentos):
- Permitir que cada opção de votação seja acompanhada por um texto explicativo
ou um argumento que justifique a escolha.
- Possibilidade de os participantes também apresentarem propostas alternativas.

### 4.​ Sistema de Votação por SMS:
- Permitir que os usuários votem através de SMS, além da plataforma web.
- Envio de um código de votação via SMS para autenticar a participação.

### 5.​ Segurança Avançada:
- Criptografia dos dados de votos para garantir confidencialidade.
- Implementação de métodos de prevenção contra fraudes, como autenticação via
biometria ou confirmação via SMS.
- Auditoria e logs de todos os votos para garantir a integridade do processo
eleitoral.

### 6.​ Votação Multi-Idiomas:
- ​Suporte a múltiplos idiomas para que a plataforma seja acessível para usuários
de diferentes partes do mundo.
- Opção para os administradores definirem o idioma da votação ou permitir que o
sistema escolha automaticamente o idioma do usuário.