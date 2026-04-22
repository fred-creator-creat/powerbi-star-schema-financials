# 📊 Desafio de Projeto: Modelagem Dimensional - Star Schema (Cenário Financial)

Este repositório contém o projeto de **Modelagem Dimensional** baseado no cenário financeiro (Financial Sample). O objetivo principal foi transformar uma base de dados "flat" (tabela única) em um **Star Schema** (Esquema em Estrela) otimizado, utilizando o **Microsoft Power BI**.

---

## 🏛️ Contexto e Parcerias

* **Plataforma de Ensino**: [DIO (Digital Innovation One)](https://www.dio.me/)
* **Empresa Patrocinadora**: [Klabin](https://www.klabin.com.br/)
* **Formação**: Power BI Analyst
* **Desenvolvedor**: [Fred Cavalheiro]

---

## 🛠️ Tecnologias Utilizadas

* **[Microsoft Power BI Desktop](https://powerbi.microsoft.com/)**: Utilizado para a criação das tabelas, definição de tipos de dados e estruturação do modelo dimensional.
* **DAX (Data Analysis Expressions)**: Utilizado para a criação da tabela de calendário personalizada.
* **Modelagem Dimensional**: Aplicação de conceitos de Fatos, Dimensões, Cardinalidade 1:N e integridade referencial.

---

## ⚠️ Justificativa Técnica e Adaptações de Ambiente

Este projeto reflete um processo de **resiliência e adaptação técnica**:

* **Hardware e Performance**: Desenvolvido em máquina com hardware limitado, enfrentando lentidão e travamentos. Para otimizar o processo, utilizei técnicas de limpeza no Power Query (como a remoção de duplicatas) para garantir que o modelo não sobrecarregasse a memória.
* **Explicação da Tabela `financials_origem`**: No modelo, você encontrará a tabela `financials_origem`. Ela funciona como nossa camada de **Staging** (origem bruta). Para garantir a performance e as boas práticas de BI, a carga desta tabela foi **desabilitada** (ela não carrega para o relatório), servindo apenas como base de consulta para a criação das tabelas Fato e Dimensão.
* **Foco na Estrutura**: O foco total foi converter a tabela única em uma estrutura de estrela, garantindo que cada dimensão filtre a fato de forma eficiente.

---

## 📂 Entregáveis do Projeto

Abaixo, os links para os arquivos e evidências do projeto:

* [📥 **Baixar Arquivo Power BI (.pbix)**](Desafio_Modelagem_Star_Schema.pbix)
* [📊 **Baixar Base de Dados Original (Excel)**](Financial_Sample.xlsx)
* [🖼️ **Ver Diagrama do Star Schema (Modelo Final)**](01_modelo_star_schema.png)

---

## 🚀 Estrutura da Modelagem (Star Schema)

O modelo foi organizado para que as dimensões filtrem a tabela fato central, permitindo análises por produto, tempo e faixas de desconto:

### 1. Tabela Fato (`F_Vendas`)
* Contém os dados transacionais, métricas de vendas, lucros e as chaves para ligação com as dimensões.

### 2. Tabelas Dimensão
* **`D_Produtos`**: Agrupamento de informações de produtos, incluindo médias e valores mínimos/máximos de venda.
* **`D_Descontos`**: Detalhes sobre as faixas de desconto aplicadas.
* **`D_Detalhes`**: Informações detalhadas de manufatura e unidades vendidas (limpa de duplicatas).
* **`dCalendario`**: Criada via DAX para permitir análises temporais (Ano, Mês, Dia).

---

## ⚙️ Evidências Técnicas (Processo de ETL)

O projeto conta com uma documentação detalhada das etapas de transformação:

1. **Estrutura de Relacionamentos:** ![Diagrama Star Schema](./01_modelo_star_schema.png)

2. **Tratamento da Tabela Fato:** ![Fato Vendas P1](./02_fato_vendas_p1.png)  
   ![Fato Vendas P2](./03_fato_vendas_p2.png)

3. **Configuração das Dimensões:**
   - [Dimensão Produtos](./04_dim_produtos.png)
   - [Dimensão Descontos](./05_dim_descontos.png)
   - [Dimensão Detalhes](./06_dim_detalhes.png)
   - [Tabela Calendário (DAX)](./07_dim_calendario.png)

---

## 📞 Contato e Conexão
**Fred Cavalheiro**
* 🔄 **Transição de Carreira:** De Segurança Patrimonial (Vigilante) para Tecnologia/Dados.
* 🎓 **Técnico em Desenvolvimento de Sistemas** (Senac).
* 📚 **Estudante de:** Machine Learning e Análise de Dados (Python, Neo4j, Power BI e Excel).
* 🔗 **[Meu Perfil no LinkedIn](https://www.linkedin.com/in/fred-cavalheiro/)**

---
**Projeto desenvolvido para demonstrar competência em Arquitetura de Dados e Modelagem Star Schema sob restrições de hardware.**
