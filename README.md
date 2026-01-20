# Santander2025_Ciencia_de_dados
Projeto de ETL para o programa Ciência de Dados com Python Santander 2025

Objetivo
Automatizar a geração de conteúdos personalizados para uma base de clientes, transformando dados brutos de uma planilha CSV em comunicações estratégicas e persuasivas de até 100 caracteres.

🚀 Tecnologias Utilizadas
Python 3.x: Linguagem principal.

Pandas: Manipulação e análise de dados.

OpenAI API (GPT-4): Processamento de linguagem natural para geração de mensagens.

Google Colab/Jupyter: Ambiente de desenvolvimento.

⚙️ Arquitetura ETL
1. Extract (Extração)
Os dados são lidos de um arquivo dados.csv que contém:

ID: Identificador único do cliente.

Nome: Nome completo do cliente.

Conta: Número da conta bancária.

Cartão: Número mascarado do cartão.

2. Transform (Transformação)
Utilizamos a biblioteca openai para conectar ao modelo GPT-4.

Role Playing: A IA assume o papel de um especialista em marketing bancário.

Prompt Dinâmico: O nome de cada cliente é inserido no prompt para gerar uma mensagem personalizada e humanizada.

3. Load (Carga)
Os dados transformados (enriquecidos com a nova mensagem) são salvos em um novo arquivo chamado relatorio_final.csv.

Codificação: utf-8-sig para garantir compatibilidade de acentos com o Microsoft Excel.

💻 Como Executar
Clone o repositório:

Bash
git clone https://github.com/seu-usuario/seu-repositorio.git
Instale as dependências:

Bash
pip install pandas openai
Configure sua API Key: Substitua 'SUA_CHAVE_AQUI' no código pela sua chave gerada no painel da OpenAI.

Prepare o CSV: Certifique-se de que o arquivo dados.csv está na mesma pasta do script.

Execute o script: Rode as células do notebook ou o arquivo .py.

🔒 Segurança
[!IMPORTANT] Nunca compartilhe sua API_KEY publicamente em repositórios do GitHub. Utilize variáveis de ambiente ou arquivos .env para proteger suas credenciais. Se você expôs sua chave acidentalmente, revogue-a imediatamente no painel da OpenAI.

📝 Licença
Este projeto foi desenvolvido para fins educacionais. Sinta-se à vontade para clonar e adaptar!
