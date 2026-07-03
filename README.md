# ⚡ Executando Tarefas Automatizadas com Lambda Function, Amazon S3 e LocalStack

Este repositório reúne os aprendizados, anotações e a arquitetura desenvolvida durante o laboratório prático da DIO voltado para o desenvolvimento de soluções **Serverless orientadas a eventos** utilizando serviços essenciais da AWS.

---

## 🎯 Objetivo do Laboratório

O foco deste desafio foi construir um pipeline automatizado onde o upload de um arquivo em um repositório de armazenamento dispara um processamento de dados de forma assíncrona, salvando os logs e metadados em um banco de dados NoSQL, simulando perfeitamente um ambiente produtivo real.

---

## 🏗️ Arquitetura do Fluxo Orientado a Eventos

A lógica do pipeline segue um fluxo contínuo e automatizado baseado em eventos da infraestrutura:

<img width="585" height="448" alt="image" src="https://github.com/user-attachments/assets/4606df5e-274e-4a8b-a1df-ecfe1218f17a" />


### 🧠 Componentes e Aprendizados Técnicos:

1. **Amazon S3 (Simple Storage Service):** Entendimento profundo sobre buckets, controle de versionamento, políticas de acesso e, principalmente, a configuração de **Event Notifications** (notificações de eventos).
2. **AWS Lambda:** Desenvolvimento de funções serverless orientadas a eventos. A função permanece inativa, sendo acordada pela AWS apenas quando um novo arquivo entra no bucket S3, processando o payload recebido e se desligando em seguida (gerando alta economia de recursos).
3. **Persistência com DynamoDB:** Mapeamento do evento e gravação das informações extraídas do arquivo (como nome, tamanho, tipo e data de upload) em uma tabela NoSQL de alta performance.
4. **Simulação Local com LocalStack:** Um dos grandes diferenciais do laboratório foi configurar a stack AWS localmente. O LocalStack permite simular S3, Lambda e DynamoDB direto na máquina local, acelerando o ciclo de desenvolvimento e testes sem gerar custos na conta real da AWS.

---

## 💡 Principais Insights da Prática

* **Arquitetura Desacoplada (Event-Driven):** Sistemas modernos evitam servidores ligados 24/7 processando pastas em loops infinitos. O modelo orientado a eventos do S3 + Lambda garante resiliência e escalabilidade nativa.
* **Redução de Custo Operacional:** O modelo Serverless cobra exclusivamente pelo tempo de execução do código (em milissegundos). Se não houver uploads, o custo de computação é exatamente zero.
* **Importância do LocalStack no Pipeline:** Validar permissões de IAM, criação de tabelas e buckets localmente antes de aplicar o deploy na nuvem pública mitiga erros de configuração comuns em times de DevOps.

---

## 🛠️ Tecnologias e Ferramentas Utilizadas
* **AWS Lambda** (Computação Serverless)
* **Amazon S3** (Armazenamento de Objetos)
* **Amazon DynamoDB** (Banco de Dados NoSQL)
* **LocalStack** (Ambiente de simulação AWS Local)
* **Markdown** para documentação de arquitetura

---
Documentação desenvolvida para consolidação de conhecimentos na trilha Fundamentos de Cloud com AWS.
