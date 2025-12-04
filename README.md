# 📊 Sales Report RPA (Automação de Relatório de Vendas)

Este projeto consiste em um script de **Robotic Process Automation (RPA)** desenvolvido em Python (Jupyter), projetado para automatizar o ciclo diário de report de vendas. A solução integra navegação web, manipulação de arquivos e análise de dados para eliminar tarefas repetitivas manuais. Este projeto foi desenvolvido com auxílio do professor João Paulo Lira do curso de Python Impressionador da plataforma Hashtag Programação.

## 🎯 Objetivos do Projeto

* **Extração Automática:** Acessar automaticamente o Google Drive corporativo e realizar o download da base de dados mais recente.
* **Processamento de Dados:** Ler arquivos Excel (`.xlsx`), processar as informações e calcular KPIs fundamentais (Faturamento Total e Volume de Vendas).
* **Comunicação:** Automatizar o envio de e-mails via Gmail, entregando o relatório formatado diretamente aos stakeholders.

## 🛠️ Tecnologias Utilizadas

* **Python 3:** Kernel
* **PyAutoGUI:** Para controle de mouse/teclado e navegação em interfaces gráficas.
* **Pandas:** Para leitura, manipulação e análise de dados tabulares.
* **OpenPyXL:** Engine para leitura de arquivos Excel.
* **Pyperclip:** Para manipulação da área de transferência (clipboard) e inserção de textos com caracteres especiais.

## ⚙️ Pré-requisitos e Configuração

Para executar este projeto em sua máquina local, siga as etapas abaixo:

### 1. Instalação das Dependências

Execute o comando abaixo no terminal para instalar as bibliotecas necessárias:

bash
```pip install pandas openpyxl pyautogui pyperclip```

### 2. Ajustes de Ambiente (Importante)

Como este script utiliza o pyautogui para interagir com a interface gráfica (GUI), ele é dependente da resolução do monitor e da posição dos elementos na tela. Para rodar em outra máquina:

- Mapeamento de Coordenadas: Utilize pyautogui.position() para recalibrar as variáveis x e y nos comandos de clique (pyautogui.click), garantindo que correspondam aos botões do Google Drive e Gmail na sua tela.

- Caminhos de Arquivo: Atualize a variável caminho no script para refletir o local onde o arquivo Vendas - Dez.xlsx é salvo no seu computador.

- Credenciais: Certifique-se de que o navegador Chrome já esteja logado nas contas Google (Drive e Gmail) necessárias.

## 🚀 Como Executar

1. Clone este repositório.

2. Abra o arquivo do script (ou Jupyter Notebook).

3. Execute as células sequencialmente.

Nota: Mantenha as mãos longe do mouse e teclado durante a execução para evitar interferência na automação do pyautogui.

## ⚠️ Limitações Conhecidas

- Resolução de Tela: O script contém coordenadas hardcoded. Requer recalibração se executado em monitores com resoluções diferentes da original. Para reaclibrar, leia as instruções contidas na ETAPA 2: NAVEGAÇÃO E DOWNLOAD DO ARQUIVO do script.

- Dependência de Interface: Mudanças no layout do Google Drive ou Gmail ou tipode sistema operacional podem exigir ajustes nas coordenadas de clique.
