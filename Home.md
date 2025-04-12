# Evidências do Projeto
### 1. Execução do Notebook e Coleta de Dados
Descrição:
Foram implementadas classes em Python (utilizando PySpark) para realizar a coleta dos dados dos pluviômetros por meio da API, efetuar as transformações (conversão de datas e tipos, filtragem de sensores irrelevantes) e persistir os dados de forma incremental no Lakehouse utilizando Delta Lake. Nesta etapa, também foram registradas informações dos dispositivos e a operação de merge incremental foi verificada, garantindo que os dados sejam atualizados sem sobrescrever o histórico.

![image](https://github.com/user-attachments/assets/10502e76-1fc5-456e-9357-ba3fa8e1fdeb)


### 2. Persistência dos Dados no Lakehouse
Descrição:
A evidência demonstra que os dados coletados estão sendo salvos corretamente no Lakehouse. Utilizando operações do Delta Lake, os dados dos sensores (físicos e virtuais) são carregados de forma incremental, mantendo a integridade e a performance do armazenamento. Esta etapa valida a persistência correta e o mecanismo de merge implementado.

Insira a captura de tela abaixo:
![image](https://github.com/user-attachments/assets/f2e77743-6645-40a1-9121-45be8ee0f467)
![Captura de tela 2025-04-11 202040](https://github.com/user-attachments/assets/8b46a1e0-1461-4c9a-9b26-1d562bb63ed7)

### 3. Dashboard no Power BI
Descrição:
Foi desenvolvido um dashboard interativo no Power BI que consome os dados armazenados no Lakehouse. No dashboard, é possível visualizar a localização dos pluviômetros em um mapa de satélite, gráficos mostrando a precipitação e alertas (dados de gatilhos diário e semanal), além de uma tabela detalhada dos dispositivos com informações como status, último upload, bateria e dias sem resposta. Essa visualização facilita a interpretação dos dados e o monitoramento em tempo real.

![Captura de tela 2025-04-11 202647](https://github.com/user-attachments/assets/2a81edbd-8091-4a98-8a6e-1b099fd14700)
![image](https://github.com/user-attachments/assets/4ef9b661-b261-45c7-9797-001c648a0ee7)

