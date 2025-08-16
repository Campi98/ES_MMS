# Meteorological Moved Sports (MMS)

[English Version](README.en.md)

> Projeto académico de Engenharia de Software (ES) focado em análise, modelação e prototipagem de um sistema de recomendações desportivas baseadas em meteorologia.

O pressuposto do trabalho era, a partir de um projeto atribuído — no meu caso o _Meteorological Moved Sports (MMS)_ — **desenvolver um relatório completo de análise de sistemas e engenharia de software**.

## Visão Geral

O _Meteorological Moved Sports (MMS)_ é uma aplicação conceptual para apoiar praticantes ocasionais e atletas, sugerindo **atividades adequadas às condições meteorológicas** (dados IPMA) e promovendo **interação social, gamificação e reabilitação assistida**.

### Objetivos Principais

- Recomendar atividades seguras (outdoor vs. indoor) conforme parâmetros climáticos.
- Fomentar interação social: match, chat, comunidades e eventos.
- Apoiar utilizadores em reabilitação física (baixa intensidade / filtros específicos).
- Introduzir desafios, rankings e badges motivacionais.
- Permitir modelo freemium + subscrição premium e recolha anónima para análise agregada.

## Entregáveis Produzidos

- Levantamento e análise de requisitos (atores: Anónimo, Registado, Administrador, IPMA).
- Casos de Utilização detalhados (Registo, Login, Recomendações, Match, Comunidades, Rankings, Desafios, Gestão Admin).
- Modelo de Domínio + Modelo de Dados Persistente (utilizadores, perfis físicos, condições meteorológicas, atividades, comunidades, mensagens, eventos, desafios, métricas).
- Protótipos (mockups) de ecrãs chave: onboarding, registo, login, recuperar password, feed de recomendações, ranking, match, comunidades.
- Priorização e plano de implementação por fases (MVP → expansões sociais → monetização / analytics / IoT futuro).
- Proposta de arquitetura lógica e infraestrutura (preferência AWS: EC2 / RDS / CloudWatch; alternativa on-premises analisada).
- Considerações iniciais de segurança (hash de passwords, controlo de acesso por papel, limites de rate a APIs externas) e privacidade (anonimização de dados de uso agregados).

## Estrutura do Repositório

| Item                      | Descrição                                                                                                                                            |
| ------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| `a25269_Relatorio_ES.pdf` | Relatório completo (análise e modelos).                                                                                                              |
| `Protótipos/`             | Dois PDFs de protótipo: versão COM hints (anotações/guias) e versão SEM hints; ambos suportam navegação interna via botões/atalhos embutidos no PDF. |
| `imgReadMe/`              | Imagens usadas (diagramas, modelo de dados, protótipos parciais).                                                                                    |

> Os protótipos em PDF incluem botões clicáveis que funcionam como “atalhos” para navegar entre ecrãs (simulação de fluxo). A versão com hints mostra instruções contextuais; a versão sem hints destina‑se a testes de usabilidade mais realistas.

## Prints

| Imagem | Descrição |
|--------|-----------|
| ![Diagrama Geral de Casos de Uso](imgReadMe/diagrama_geral_useCase.png) | Diagrama de Caso de Uso - Visão agregada de alguns casos de utilização do sistema. |
| ![Descrição Caso de Uso](imgReadMe/descrição_useCase.png) | Descrição textual de um caso de uso representativo. |
| ![Diagrama de Atividades](imgReadMe/diagrama_atividades.png) | Diagrama de atividades do caso de uso acima|
| ![Modelo de Domínio](imgReadMe/modelo_dominio.png) | Modelo de domínio - Entidades de domínio e principais relações sem detalhes de persistência. |
| ![Modelo de Dados Persistente](imgReadMe/modelo_dados_persistente.png) | Modelo de dados Persistente (tabelas e relacionamentos). |
| ![Diagrama de Instalação](imgReadMe/diagrama_instalacao.png) | Diagrama de instalação - Esboço de deployment / infraestrutura (ex.: camadas e serviços). |
| ![Protótipo Boas Vindas](imgReadMe/protótipo_boasVindas.png) | Ecrã inicial / onboarding do protótipo. |
| ![Protótipo Recuperar Password](imgReadMe/protótipo_reporPassword.png) | Ecrã de recuperação de password no protótipo. |
