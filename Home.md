# :abcd: Projeto Segurança da Informação 
[![](https://img.shields.io/badge/python-v3.8-blue)](https://github.com/DevExpress/testcafe) ![](https://img.shields.io/badge/docker%20build-automated-066da5)

## Sumário

1. [Visão geral](#visao-geral)
2. [Objetivos](#objetivos)
3. [Abordagem](#abordagem)
4. [Demonstração](https://github.com/maiconandsilva/LGPD-compliant-website/wiki/Demonstração-5º-sprint)
5. [Inicialização](#inicializacao)
6. [Processo de Desenvolvimento](#desenvolvimento)
    1. [Sprint 1](#sprint1)
    2. [Sprint 2](#sprint2)
    3. [Sprint 3](#sprint3)
    4. [Sprint 4](sprint4)
    5. [Sprint 5](#sprint5)
    6. [Sprint 6](#sprint6)
7. [Fontes](#fontes)
8. [Licença](#license)

## Visão geral<a name="visao-geral"></a>

Esse projeto tem o intuito de demonstrar a aplicação de técnicas de anonimização para um banco de dado, ideal para uma empresa seguindo as regras da Lei Geral de Proteção de Dados, fazendo com seja possível o armazenamento e a exclusão dos dados sensíveis dos clientes sem a necessidade da exclusão de dados importantes para a empresa, como informações de vendas e possíveis estatísticas. 
 
## :dart: Objetivos<a name="objetivos"></a>

Projeto designado à matéria de Segurança da Informação, lecionado pelo professor Eduardo Sakaue, trouxe consigo o desafio de implementar uma solução para tópicos abordados na Lei Geral de Proteção de Dados (LGPD).

A Lei Geral de proteção de Dados, de caráter Multidisciplinar e extraterritorial, é a legislação que regula a coleta, armazenamento, tratamento e compartilhamento de dados pessoais, impondo um padrão mais elevado de proteção e penalidades significativas para o não cumprimento da norma. Ela é um marco legal de grande impacto, englobando instituições públicas e privadas.

Essa lei surge com a finalidade de proteger direitos fundamentais como:

- Privacidade;
- Autodeterminação informativa;
- Liberdade de expressão, de informação, de comunicação e de opinião;
- Inviolabilidade da intimidade da honra e da imagem;
- Desenvolvimento econômico, tecnológico e a inovação;
- A livre iniciativa, a livre concorrência e a defesa do consumidor;
- Direitos humanos: o livre desenvolvimento da personalidade, dignidade e o exercício da cidadania pelas pessoas naturais.

## :mag: Abordagem<a name="abordagem"></a>

> Estudo de caso sobre Anonimização de Dados sensíveis dos clientes da Dell Store usando [PostgreSQL](https://www.postgresql.org/) 

- Seguindo um conceito para maior segurança dos dados, nesse projeto foi feito uma pseudonimização na base de dados, que consiste em separar dados sensíveis do cliente dos dados de estatísticas para a empresa, armazenando-os em bancos diferentes resultando em mais segurança na base de dados dos clientes, pois o mesmo conta com criptografia AES.

**Imagem de exemplo:**

![Exemplo](https://github.com/WilliamBarretoH/photos/blob/master/pseudo.jpeg)

- Com isso e possível acessar e alterar dados estatísticos sem a necessidade de violar a privacidade dos clientes. 

- Pensando também na exclusão dos dados de um cliente, realizamos uma anonimização, facilitando essa requisição. Quando o mesmo a solicita, desvinculamos ou eliminamos dados que possam identificar um titular desses dados.

##  :rocket: Inicialização<a name="inicializacao"></a>

``` bash
# Executar aplicação pela primeira vez 
docker-compose up --build -d

# Executar
docker-compose up -d

# URL de acesso 
url: http://127.0.0.1/signup
```


## :gear: Processo de Desenvolvimento<a name="desenvolvimento"></a>

Como framework de desenvolvimento dessa aplicação foi aplicada o Scrum - Metodologia Ágil de Desenvolvimento de softwares, e as entregas desse projeto foram
divididas em sprints, e para controle dessas, foram utilizados ferramentas como o Nosso [Board no Trello](https://trello.com/b/PyOFWkYC/si) e também nossa Planilha de [BurnDown](https://docs.google.com/spreadsheets/d/1tDluxMUywgS5cD-ZQRGEMXdzJRsSD_wp/edit#gid=699714556).


### Sprint 1<a name="sprint1"></a>

**Destinada à pesquisas e à configuração inicial do projeto.**

- [x] Inicialização do projeto.
- [x] Configuração do ambiente em Docker (serviços de banco de dados e aplicação Flask)

### Sprint 2<a name="sprint2"></a>

**Destinada à criação de rotas e telas principais.**

- [x] Exclusão de usuário com técnica de anonimização
- [x] Rota de listagem dos dados dos clientes pós anonimização.

### Sprint 3<a name="sprint3"></a>

**Destinada à criação de rotas e telas para registro e autenticação.**

- [x] Rota para criar conta, login e visualizar dados
- [x] Rota de requisição para deletar conta de usuário (para anonimizar e pseudonimizar)

### Sprint 4<a name="sprint4"></a>

**Destinada à Pseudonimização dos dados do usuário/cliente através de requisição e criação de máscaras após requisição para deletar conta (anonimização com fim analítico).**

- [x] Pseudonimização dos dados do usuário
- [x] Aplicar máscaras para os campos e-mail e telefone
- [x] Aplicar máscaras para visualização de dados pessoais na conta do usuário

<a name="sprint5"></a>
### [Sprint 5](https://github.com/maiconandsilva/LGPD-compliant-website/milestone/1)

_A partir da sprint 5 o gerenciamento das tarefas mudou para o [Kanban](https://github.com/maiconandsilva/LGPD-compliant-website/projects/1?fullscreen=true) e o [Milestones com Issues](https://github.com/maiconandsilva/LGPD-compliant-website/milestones) do Github._

**Destinada à [revisão da documentação](https://github.com/maiconandsilva/LGPD-compliant-website/issues/5) e à funcionalidade de [solicitação de relatório](https://github.com/maiconandsilva/LGPD-compliant-website/issues/3).**

- [Tarefas abertas](https://github.com/maiconandsilva/LGPD-compliant-website/milestone/1)
- [Tarefas fechadas](https://github.com/maiconandsilva/LGPD-compliant-website/milestone/1?closed=1)

### [Sprint 6<a name="sprint6"></a>](https://github.com/maiconandsilva/LGPD-compliant-website/milestone/2)

**Destinada à correção de bugs, implementação final de telas e demonstração do projeto.**

- [Tarefas abertas](https://github.com/maiconandsilva/LGPD-compliant-website/milestone/2)
- [Tarefas fechadas](https://github.com/maiconandsilva/LGPD-compliant-website/milestone/2?closed=1)

## :anchor: Fontes<a name="fontes"></a>

- [Banco de dados Dell Store](https://linux.dell.com/dvdstore/) utilizado para anonimização.

## :lock: Licença<a name="license"></a>

Consulte o arquivo [LICENSE](LICENSE) para obter os direitos e limitações da licença (FATEC).

