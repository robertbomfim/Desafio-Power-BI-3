# Relatório de Caracterização da Base de Dados – Company (Teste)

## 📌 Descrição do Projeto

Este projeto foi desenvolvido a partir da integração entre uma base de dados **MySQL** e o **Power BI**, com o objetivo de realizar uma análise e caracterização inicial da base de dados *Company*, composta por dados de teste.  
A análise tem como foco a compreensão da estrutura e da organização dos dados, além de verificar sua consistência e qualidade. O projeto foi concebido para servir como base para a criação de relatórios e dashboards analíticos e exploratórios no **Power BI**.

## 🎯 Objetivo da Análise

O objetivo da análise é fornecer uma visão geral sobre os principais elementos da base de dados, de modo a auxiliar no entendimento dos dados e permitir a construção de insights futuros. Para tanto, a análise se concentra em:

- **Compreender a estrutura**: Entender como os dados estão organizados e identificar as tabelas presentes na base.
- **Identificar tipos de dados e quantidades de registros**: Verificar a diversidade e volume de dados contidos nas tabelas.
- **Examinar as relações entre as tabelas**: Mapear os relacionamentos existentes, como chaves primárias e estrangeiras.
- **Verificar a qualidade dos dados**: Identificar inconsistências, valores ausentes ou duplicados.
- **Fornecer uma visão inicial para futuros relatórios**: Preparar os dados para criação de relatórios analíticos e dashboards interativos no Power BI.

## 🗄️ Tecnologias Utilizadas

- **MySQL**: Sistema de gerenciamento de banco de dados utilizado para armazenar e gerenciar os dados da base *Company*.
- **Power BI**: Ferramenta de Business Intelligence utilizada para conexão, transformação, modelagem e visualização dos dados. É através do Power BI que a base de dados será analisada e apresentada em relatórios interativos.
- **Power Query**: Ferramenta dentro do Power BI usada para transformar, limpar e modelar os dados antes de serem usados na criação de relatórios.

## 📂 Estrutura da Base de Dados

A base de dados *Company* é composta por dados de teste, criados exclusivamente para fins de demonstração e estudo. A base contém informações fictícias, como registros de empregados, departamentos, cargos, locais e projetos. Algumas das tabelas presentes na base incluem:

- **employees**: Contém dados sobre os empregados, como nome, cargo, data de contratação, salário, entre outros.
- **departments**: Registra os departamentos dentro da organização.
- **jobs**: Detalha os cargos disponíveis na empresa.
- **locations**: Contém informações sobre os locais de trabalho, como cidade e país.
- **salaries**: Armazena os dados relacionados aos salários dos empregados.
- **projects**: Detalha os projetos em andamento na empresa, incluindo informações como orçamento e prazos.

Cada tabela contém um conjunto limitado de registros, que são usados para simulações e práticas de integração com ferramentas de BI.

## 🛠️ Objetivo da Caracterização dos Dados

O objetivo da caracterização dos dados é proporcionar uma compreensão inicial sobre a **estrutura**, a **organização** e a **consistência** dos dados presentes na base. Esta análise permitirá:

- **Estrutura**: Identificar o tipo de dados presentes em cada tabela (ex: texto, numérico, data) e compreender as relações entre as tabelas, por meio de chaves primárias e estrangeiras.
- **Organização**: Observar como os dados estão distribuídos nas tabelas, avaliando se existe normalização ou se as tabelas contêm informações redundantes.
- **Consistência**: Verificar se os dados estão completos e coerentes, identificando valores nulos, duplicados ou inconsistentes.

Essa caracterização é crucial para que possamos identificar potenciais problemas na base de dados antes de utilizar essas informações para a geração de relatórios e dashboards analíticos.

## 📊 Utilização das Informações para Relatórios Analíticos e Exploratórios

As informações obtidas durante a caracterização serão usadas para criar relatórios analíticos e dashboards interativos no **Power BI**. A partir da análise, será possível:

- **Visualizar tendências**: Criar gráficos de tendências, como evolução de salários ao longo do tempo, distribuição de empregados por departamento, etc.
- **Análise comparativa**: Comparar diferentes departamentos ou cargos em relação ao desempenho, salário e localização.
- **Insights exploratórios**: Explorar a base de dados de forma interativa, permitindo que os usuários façam suas próprias descobertas e analisem diferentes perspectivas dos dados.

Através da integração entre **MySQL** e **Power BI**, é possível transformar dados brutos em informações valiosas, permitindo decisões mais informadas e uma melhor compreensão da empresa.

---

## ⚙️ Como Reproduzir o Projeto

1. **Obtenha a Base de Dados MySQL**: Conecte-se à base de dados *Company* usando um servidor MySQL.
2. **Conecte o Power BI**: Utilize o Power BI para se conectar à base de dados MySQL através da opção "Obter Dados → Banco de Dados MySQL".
3. **Realize as Transformações no Power Query**: No Power BI, use o Power Query para limpar, transformar e modelar os dados.
4. **Construa os Relacionamentos**: Estabeleça as relações entre as tabelas (chaves primárias e estrangeiras) no Power BI.
5. **Crie Visualizações**: Utilize os recursos de visualização do Power BI para gerar gráficos, tabelas e dashboards interativos.
6. **Publicação**: Opcionalmente, publique os relatórios no Power BI Service para compartilhamento e colaboração online.

---

## 👤 Autoria

Relatório desenvolvido por: **[Robert Bomfim]**  
Projeto para estudo e demonstração da integração entre MySQL e Power BI, com foco em análise de dados.

