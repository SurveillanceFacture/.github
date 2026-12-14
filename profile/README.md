## SurveillanceFacture

Conciliação fiscal que compara notas fiscais eletrônicas (XML de NF-e/NFC-e) com as movimentações do ERP (JSON) e mostra onde eles não batem.

Projeto acadêmico desenvolvido por uma equipe de 5 pessoas para atender a uma demanda da **Certacon Soluções Tributárias**, usando dados da rede fictícia Rede Bom Preço (3 lojas).

## O que o sistema faz

- Recebe os arquivos XML e os dados do ERP
- Aponta divergências de quantidade, valor unitário, NCM, CFOP, unidade de medida e código do produto
- Calcula o impacto de cada divergência e classifica por gravidade
- Gera explicações com IA, com texto padrão quando a IA não está disponível
- Apresenta painel, diagnóstico e acompanhamento das divergências

## Repositórios

| Repositório | Conteúdo | Tecnologias |
|---|---|---|
| [Back-Surveillance](https://github.com/SurveillanceFacture/Back-Surveillance) | API e motor de conciliação | C#, ASP.NET Core, EF Core, SQL Server |
| [Front-Surveilance](https://github.com/SurveillanceFacture/Front-Surveilance) | Interface web | Next.js, React, TypeScript |

## Arquitetura

Front-end em Next.js consumindo uma API monolítica em ASP.NET Core, com SQL Server, autenticação JWT e limite de requisições.

## Como trabalhamos

- Scrum, com o backlog no Jira
- Git Flow, com revisão por pull requests
- Integração e deploy com GitHub Actions; API e banco na Azure
