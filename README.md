# Processo Seletivo Automatizado com n8n

Automação desenvolvida com n8n para gerenciamento de candidatos em processos seletivos.

## Funcionalidades

* Leitura automática de candidatos via Google Sheets
* Validação de critérios de aprovação
* Envio automático de emails para aprovados
* Geração consolidada de candidatos reprovados
* Delay entre envios para evitar bloqueios do Gmail

## Tecnologias utilizadas

* n8n
* Google Sheets API
* Gmail API

## Fluxo da automação

1. Disparo automático mensal
2. Leitura da planilha de candidatos
3. Validação de experiência e escolaridade
4. Separação entre aprovados e reprovados
5. Envio automatizado de emails

## Estrutura do Workflow

* Schedule Trigger
* Google Sheets
* IF Condition
* Split In Batches
* Aggregate
* Gmail
* Wait

## Objetivo

Demonstrar conhecimentos em:

* automação de processos
* integração entre APIs
* workflows no n8n
* manipulação de dados
* automação de emails

## Segurança

Este projeto foi anonimizado para fins de demonstração e portfólio.

Nenhuma credencial, webhook ou dado sensível foi incluído.

## Preview

Adicione uma captura de tela do workflow na pasta `/assets`.

Exemplo:

![Workflow Preview](assets/workflow-preview.png)

## Como importar no n8n

1. Abra o n8n
2. Clique em “Import workflow”
3. Selecione o arquivo `workflow.json`
4. Configure suas credenciais Google
5. Execute o fluxo

## Autor

Desenvolvido por Vausnicler.
