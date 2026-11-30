# Maverick Shift

O **Maverick Shift** é um projeto acadêmico desenvolvido para auxiliar a gestão da estética automotiva **El Possante**.

A proposta é criar uma aplicação web que centralize as informações do negócio e facilite as atividades diárias da equipe.

## Objetivo

Desenvolver um sistema para controlar clientes, veículos, produtos, serviços, agendamentos, ordens de serviço e movimentações financeiras.

## Funcionalidades planejadas

- Autenticação de usuários;
- Controle de acesso para administrador e funcionário;
- Cadastro de clientes e veículos;
- Controle de produtos e estoque;
- Cadastro de serviços;
- Gerenciamento de agendamentos;
- Controle de ordens de serviço;
- Registro de gastos e pagamentos;
- Geração de relatórios financeiros.

## Tecnologias

- Back-end: Java 25, Spring Boot 4 (Web MVC, Security com JWT, Data JPA);
- Front-end: Vue 3, Vue Router, Pinia;
- Banco de dados: MySQL (TiDB Cloud em produção, H2 em homologação);
- Implantação: Docker no Render;
- Testes: JUnit, Mockito, collection do Postman (newman) e CI no GitHub Actions.

## Status do projeto

Fase de **Transição** (SpinOff): sistema implantado em produção na Internet.

- Endereço de produção: https://maverick-shift-codigo.onrender.com
- Versão em produção: **v-1.0.1** (UC01 a UC09, com a correção do cadastro de gastos do UC06)
- Guia de Implantação e Manual do Usuário: pasta `5.Implantação`
- Evidências de testes: `4.Teste` (Roteiro de Teste e relatórios dos ciclos) e aba *Actions* do repositório de código

| Fase | Configuração base (tag) |
|---|---|
| Iniciação | v-0.1.0 |
| Elaboração | v-0.2.0 |
| Construção | v-0.3.0 |
| Transição | v-1.0.0 (implantação) e v-1.0.1 (correção do defeito #19) |

No repositório de código, as tags `v-1.0.0` e `v-1.0.1` marcam as versões implantadas; o submódulo `3.Implementacao/maverick_shift_codigo` aponta para a `v-1.0.1`.

## Uso de inteligência artificial

Em atendimento ao art. 7º da Portaria IFSP nº 136/2025, a equipe declara o uso de IA generativa neste projeto:

- **Ferramenta:** Claude (Anthropic).
- **Finalidade:** apoio na configuração da implantação (Docker, Render, TiDB Cloud), na integração contínua (GitHub Actions), na correção do cadastro de gastos (UC06), na execução e no registro dos testes e na revisão do Guia de Implantação e do Manual do Usuário.
- **Extensão:** parcial. Todo o conteúdo gerado foi revisado, testado e validado pela equipe, que é responsável pelo resultado.

## Estrutura do repositório

- `1.Requisitos`: requisitos, casos de uso e protótipos;
- `2.Analise e Design`: modelos e documentos de análise;
- `3.Implementacao`: código-fonte;
- `4.Teste`: documentação e resultados dos testes;
- `5.Implantação`: arquivos de implantação;
- `6.Gerenciamento de Projeto`: atas e documentos de acompanhamento.

## Equipe

| Integrante | Função |
|---|---|
| Pedro Henrique Modesto Marchiotto | Scrum Master |
| Gustavo Carvalho | Product Owner |
| Vitor Saviolli Gonsalez | Desenvolvedor |
| Lucas Carvalho Verissimo | Desenvolvedor |

## Organização do trabalho

As mudanças devem ser realizadas em uma branch própria e enviadas para revisão por meio de um Pull Request.

## Documentação

Os documentos do projeto estão disponíveis na [pasta do Google Drive](https://drive.google.com/drive/folders/1OVH7QIc-dakZMhOO5H128wI4K_BfhNNt?usp=drive_link).
