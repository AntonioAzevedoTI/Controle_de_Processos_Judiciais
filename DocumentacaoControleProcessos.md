# **CONTROLE DE PROCESSOS JUDICIAIS**

## **1 – Introdução**

Este projeto consiste no desenvolvimento de uma solução com o Microsoft Excel para acompanhar os processos desde a preparação de documentos para confecção da petição inicial até a distribuição do processo e desdobramentos. O sistema foi criado para centralizar informações sobre os processos, registrar desdobramentos e disponibilizar consultas rápidas pelo número do CPF/CNPJ, Contrato, Banco e Processo para apoio aos processos operacionais e gerenciais.

## **2 – Problema**

A empresa não tinha um sistema para controle de todos os contratos que entravam em sua base, a única fonte de pesquisa era um sistema próprio não muito confiável.

As principais dificuldades observadas eram:

- Dificuldade para localizar rapidamente o andamento de um contrato.
- Ausência de um controle consolidado de contrato e processo.
- Falta de rastreabilidade das movimentações.
- Dificuldade para gerar relatórios de gerenciais.
- Demora em dar uma resposta ao cliente.

## **3 - Objetivo**

Desenvolver uma solução em Excel capaz de centralizar o cadastro de contratos, controlar o andamento dos documentos necessários para confeccionar a petição inicial e fornecer consulta imediata do contrato atualizado.

## **4 – Solução Desenvolvida**

A solução desenvolvida com o Microsoft Excel foi estruturada nas seguintes abas:

- Cadastro
- Movimentação
- Dados de Apoio
- Painel Gerencial

## **5 – Levantamento de Requisitos**

### **5.1 Requisitos Funcionais**

#### **RF01 Registrar Cadastro.**

- Banco
- Contrato
- Devedor
- CPF/CNPJ (Chave)
- UF
- Comarca
- Enquadramento
- Marca Veículo
- Modelo Veículo
- Chassi

#### **RF02 Registrar Movimentações**

- Contrato (Chave Composta)
- Data Contrato Recebido
- CPF/CNPJ (Chave Principal)
- UF
- Comarca
- Notificação Status
- Data de recebimento da notificação
- Protesto Status
- Data de envio do protesto ao cartório
- Data de recebimento do protesto
- Petição inicial Status
- Data de envio das custas processuais para pagamento
- Data do recebimento do comprovante de pagamento
- Fórum
- Data de envio da petição ao Fórum
- Data da distribuição processual
- Número do processo
- Liminar Status
- Última informação processual
- Observações

#### **RF03 Painel**

- Ranking de Carteira
- Evolução do Contrato
- Etapas do Fluxo Processual
- Comparação de Prazos Médios
- Detalhamento Operacional

## **6 – Regras de Negócio**

### **RN01.**

- CPF/CNPJ único como chave principal.
- Número do Contrato como chave composta.

### **RN02**

- Toda movimentação deve estar vinculada a um CPF/CNPJ válido.

### **RN03.**

- O painel deve apresentar em tempo real o ranking de carteira, evolução dos contratos, etapas do fluxo processual, comparação de prazos médios e detalhamento operacional.

## **7 – Dicionário de Dados**

### **Aba Cadastro**

| **Campo**     | **Tipo**           | **Descrição**                                          |
| ------------- | ------------------ | ------------------------------------------------------ |
| Banco         | Validação de Dados | Identificador das instituições financeiras cadastradas |
| Contrato      | Texto              | Identificador correspondente do contrato               |
| Devedor       | Texto              | Identificador do devedor                               |
| CPF/CNPJ      | Texto              | Identificador principal                                |
| UF            | Validação de Dados | Identificador da unidade federativa                    |
| Comarca       | Validação de Dados | Identificador correspondente a UF                      |
| Enquadramento | Validação de Dados | Identificador da categoria da garantia                 |
| Marca         | Texto              | Identificador da marca da garantia                     |
| Modelo        | Texto              | Identificador do modelo da garantia                    |
| Chassi        | Texto              | Identificador único da garantia                        |

### **Aba Movimentação:**

| **Campo**                     | **Tipo**           | **Descrição**                                                |
| ----------------------------- | ------------------ | ------------------------------------------------------------ |
| CPF/CNPJ                      | Texto              | Identificador principal                                      |
| UF                            | Validação de Dados | Identificador da unidade federativa                          |
| Comarca                       | Validação de Dados | Identificador correspondente a UF                            |
| Contrato                      | Texto              | Identificador correspondente do contrato                     |
| Data Contrato Recebido        | Data               | Data de recebimento do contrato                              |
| Notificação Status            | Validação de Dados | Identificador das opções cadastradas                         |
| Notificação Recebida          | Data               | Data de recebimento da notificação                           |
| Protesto Status               | Fórmula            | Lógica utilizada de acordo com o retorno da notificação      |
| Data do Envio do Protesto     | Data               | Data do envio do protesto ao cartório                        |
| Data Recebimento do Protesto  | Data               | Data do recebimento do protesto do cartório                  |
| Petição Inicial               | Validação de Dados | Identificador das opções cadastradas                         |
| Envio das Custas Iniciais     | Data               | Data do envio para pagamento                                 |
| Recebimento Comprovante       | Data               | Data de recebimento do pagamento                             |
| Fórum                         | Texto              | Identificador do Fórum do processo                           |
| Envio Petição ao Fórum        | Data               | Data do envio da petição inicial ao Fórum                    |
| Data Distribuição             | Data               | Data em que o processo foi distribuído                       |
| Processo                      | Texto              | Número de processo judicial referente ao contrato            |
| Liminar                       | Validação de Dados | Decisão do Juiz                                              |
| Última Atualização Processual | Texto              | Desmembramentos do processo                                  |
| Observações                   | Texto              | Para registrar ocorrências relacionadas ao contrato/processo |

## **8 – Modelo de Dados**

O modelo de dados da solução foi estruturado de forma relacional utilizando o Microsoft Excel, tendo o CPF/CNPJ e o Número do Contrato como os principais elementos de integração entre as abas.

A arquitetura de dados divide-se nas seguintes entidades:

- Chave Primária: CPF/CNPJ
- Chave Composta: Número do Contrato.
- Cadastro: Registra os dados do devedor e da garantia.
- Movimentação (Tabela Principal): Registra o ciclo de vida do contrato, desde a entrada na base até o processo judicial.
- Painel (Interface de Visualização Amigável): Aba dedicada a trazer informações da aba Movimentação em tempo real para exibição ao usuário (Assistente ou Advogado).

## **9 – Roadmap da Solução**

## **Versão 1.0 (Planejada)**

Cadastro

Movimentação

Dados de apoio

Painel Gerencial

## **10 – Resultados Obtidos**

A implementação da solução proporcionou mudanças significativas.

### **Antes:**

- Dificuldade para identificar disponibilidade real de informações sobre os contratos.
- Não havia controle de andamento dos contratos e dos processos.
- Informações descentralizadas e desatualizadas.
- Ausência de histórico consolidado.

### **Depois:**

- Redução do tempo de consulta de disponibilidade dos contratos.
- Centralização das informações dos contratos.
- Maior confiabilidade das movimentações registradas.
- Apoio à tomada de decisão e preparação de relatórios gerenciais.
