# azure-datafactory-redundancia-arquivos
Projeto prático desenvolvido com foco em integração de dados, redundância de arquivos e movimentação de dados utilizando Microsoft Azure e Azure Data Factory.
Objetivo do Projeto

O objetivo deste projeto é construir um fluxo completo de movimentação e redundância de dados utilizando serviços do Microsoft Azure.

A solução implementa:

Integração entre ambiente on-premises e Azure;
Conexão com banco SQL Server;
Transferência de dados para Azure Data Lake Storage;
Criação de pipelines no Azure Data Factory;
Organização de arquivos em camadas de dados (Raw/Bronze);
Conversão dos dados para arquivos .TXT;
Monitoramento e validação da execução.
☁️ Tecnologias Utilizadas
Microsoft Azure
Azure Data Factory
Azure SQL Database
SQL Server On-Premises
Azure Data Lake Storage Gen2
Integration Runtime
Blob Storage
Azure Monitor

## Arquitetura da Solução

O fluxo do projeto segue a seguinte estrutura:

SQL Server On-Premises
        ↓
Integration Runtime
        ↓
Azure Data Factory
        ↓
Azure Data Lake Storage
        ↓
Arquivos TXT (RAW/BRONZE)

## Etapas Desenvolvidas
## Criação dos Recursos no Azure

Foram criados os seguintes recursos:

Recurso	Finalidade
Resource Group	Organização dos recursos
Azure Data Factory	Orquestração dos pipelines
Storage Account	Armazenamento dos arquivos
Azure Data Lake Gen2	Camada de dados
Azure SQL Database	Testes adicionais

## Configuração do Integration Runtime

O Integration Runtime foi instalado em ambiente local para permitir comunicação segura entre:

SQL Server local;
Azure Data Factory.
Objetivo:

Permitir integração híbrida entre ambiente on-premises e nuvem.

## Criação do Banco SQL Local

Foi criada uma tabela SQL contendo dados simulados.

Exemplo:
CREATE TABLE Clientes (
    ID INT,
    Nome VARCHAR(100),
    Cidade VARCHAR(100),
    DataCadastro DATE
);

## Inserção de Dados
INSERT INTO Clientes
VALUES
(1, 'Maria', 'São Paulo', '2025-01-10'),
(2, 'João', 'Rio de Janeiro', '2025-01-15');

## Criação dos Linked Services

Foram configurados os seguintes linked services:

Linked Service	Tipo
SQLServer_OnPremises	SQL Server
AzureDataLake	Azure Data Lake Storage
AzureBlobStorage	Blob Storage

## Criação dos Datasets

Datasets criados:

Dataset SQL Server;
Dataset TXT;
Dataset Data Lake.
Estrutura de saída:
/raw/clientes/
/bronze/clientes/

## Criação do Pipeline

O pipeline foi criado para:

Ler os dados do SQL Server local
Copiar os dados
Converter para .TXT
Salvar no Data Lake

## Fluxo do Pipeline
Copy Data Activity
   ↓
SQL Server Source
   ↓
TXT Sink (Data Lake)

## Organização das Camadas
Camada RAW

Armazena os dados originais sem transformação.

/raw/clientes/clientes_2026.txt
Camada BRONZE

Armazena dados tratados ou organizados.

/bronze/clientes/clientes_tratado.txt

## Monitoramento

Foi utilizado o painel de monitoramento do Azure Data Factory para acompanhar:

Execuções;
Tempo de processamento;
Erros;
Performance do pipeline.

## Validação

Validações realizadas:

Arquivo TXT gerado corretamente;
Dados íntegros após transferência;
Comunicação entre ambiente local e Azure funcionando;
Pipeline executando com sucesso.

## Boas Práticas Aplicadas
Padronização de nomenclatura;
Organização em camadas (RAW/BRONZE);
Separação de datasets;
Uso de linked services reutilizáveis;
Monitoramento contínuo;
Uso de Integration Runtime seguro.

## Capturas de Tela

Adicionar imagens na pasta /images:

Arquitetura da solução;
Linked Services;
Datasets;
Pipeline;
Execução do monitoramento.

## Aprendizados

Durante o desenvolvimento deste projeto foi possível aprender:

Integração híbrida entre ambientes;
Configuração do Azure Data Factory;
Uso do Integration Runtime;
Criação de pipelines ETL;
Organização de Data Lake;
Monitoramento de execução;
Exportação de dados em TXT.

## Comandos Úteis
Criar Resource Group
az group create \
--name RG-DIO-DATAFACTORY \
--location brazilsouth
Criar Storage Account
az storage account create \
--name stgdioprojeto \
--resource-group RG-DIO-DATAFACTORY \
--location brazilsouth \
--sku Standard_LRS

## Conceitos Trabalhados
ETL/ELT
Data Lake
Data Pipeline
Big Data
Integração de Dados
Azure Cloud
Data Engineering

## Conclusão

O projeto permitiu implementar um fluxo completo de redundância e movimentação de dados utilizando Azure Data Factory, integrando ambientes locais e nuvem de forma segura e organizada.

Além da criação dos pipelines, foi possível aplicar conceitos importantes de engenharia de dados, organização em camadas e monitoramento de processos.
