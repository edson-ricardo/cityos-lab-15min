## Como Executar o Projeto

### Pré-requisitos
* Python 3.10 ou superior  
* Uma chave de API válida do Google Gemini (`GEMINI_API_KEY`) gerada no Google AI Studio  

### 1. Clonar o repositório
git clone https://github.com/SEU_USUARIO/SEU_REPOSITORIO.git  
cd SEU_REPOSITORIO

### 2. Configurar a variável de ambiente
Crie um arquivo `.env` na raiz do projeto (na mesma pasta do `cityos_lab.py`) e adicione a sua chave de API:  
GEMINI_API_KEY=sua_chave_api_aqui  
(Opcional: caso não crie o arquivo `.env`, também é possível inserir a chave diretamente no campo da barra lateral da interface web ao iniciar o aplicativo.)  

### 3. Instalar as dependências
No Linux / macOS / GitHub Codespaces:  
pip install -U google-genai streamlit python-dotenv  
No Windows (recomendado caso políticas locais bloqueiem o `pip.exe`):  
python -m pip install -U google-genai streamlit python-dotenv  

### 4. Iniciar a aplicação
No Linux / macOS / GitHub Codespaces:  
streamlit run cityos_lab.py  
No Windows (evita problemas com `PATH` ou bloqueio de scripts `.exe`):  
python -m streamlit run cityos_lab.py  
Após executar o comando, a interface será aberta automaticamente no navegador (ou ficará acessível em `http://localhost:8501`).
