
# 📊 Commercial AI Analyst

**Agente Inteligente de Análise Comercial**

Desenvolvido por Gabriel de Aguiar Cavalcante

## 📌 Sobre o projeto

O Commercial AI Analyst é um agente de inteligência artificial
desenvolvido em Python para auxiliar na análise de dados
comerciais e na tomada de decisões empresariais.

A aplicação permite que o usuário realize perguntas em
linguagem natural sobre uma base de dados de vendas e estoque,
transformando essas perguntas em consultas SQL e apresentando
os resultados por meio de textos, tabelas e gráficos interativos.

O objetivo do projeto é integrar Inteligência Artificial
Generativa, programação, análise de dados e Business
Intelligence em uma única aplicação.

## 🚀 Tecnologias utilizadas

- Python
- Pandas
- Streamlit
- Google Gemini API
- SQLite
- SQL
- Plotly
- Openpyxl
- Python-dotenv
- Git e GitHub

## 💻 Funcionalidades

- Interface de chat interativa.
- Interpretação de perguntas em linguagem natural.
- Geração automática de consultas SQL.
- Análise de dados de vendas e estoque.
- Cálculo de indicadores financeiros.
- Geração de gráficos interativos.
- Elaboração de relatórios executivos.
- Recomendações estratégicas fundamentadas nos dados.
- Histórico de conversas.
- Exibição das consultas SQL executadas.
- Medição do tempo de resposta.
- Tratamento de erros e novas tentativas.
- Proteção contra comandos SQL de escrita.

## 🧠 Arquitetura da aplicação

```mermaid
flowchart TD
    A[Usuário] --> B[Streamlit]
    B --> C[Agente de IA - Python]
    C --> D[Gemini API]
    D --> E[Geração de SQL]
    E --> F[SQLite]
    G[Excel] --> H[Pandas]
    H --> F
    F --> I[Resultados analíticos]
    I --> J[Interpretação dos resultados]
    J --> K[Textos, tabelas e gráficos]
```

## 📁 Base de dados

A aplicação utiliza uma base de dados fictícia de uma
empresa de comércio de produtos eletrônicos.

| Informação | Quantidade |
|---|---:|
| Registros de vendas | 1.270 |
| Registros de estoque | 720 |
| Produtos | 12 |
| Vendedores | 6 |
| Cidades | 5 |
| Canais de venda | 3 |

Período analisado: janeiro a dezembro de 2025.

## 💬 Exemplos de perguntas

- Qual foi o faturamento total da empresa?
- Qual foi o produto mais vendido?
- Quem foi o melhor vendedor?
- Qual cidade apresentou a maior margem de lucro?
- Gere um gráfico do faturamento mensal.
- Quais produtos estão abaixo do estoque mínimo em dezembro?
- Qual canal possui a maior taxa de devolução?
- Elabore um relatório executivo sobre o desempenho da empresa
  em 2025, com recomendações estratégicas para 2026.

## 📷 Demonstração

### Interface principal

![Interface](images/interface.png)

### Análise comercial

![Análise comercial](images/analise_comercial.png)

### Geração de gráficos

![Gráfico](images/grafico.png)

### Relatório executivo

![Relatório executivo](images/relatorio_executivo.png)

## ⚙️ Como executar

Clone o repositório:

```bash
git clone https://github.com/Gabriel-dac/commercial-ai-analyst.git
cd commercial-ai-analyst
```

Instale as dependências:

```bash
python -m pip install -r requirements.txt
```

Crie um arquivo .env a partir do .env.example e configure
sua chave da API do Gemini.

A chave pode ser obtida em:

https://aistudio.google.com/apikey

Execute a aplicação:

```bash
python -m streamlit run app.py
```

Acesse:

http://localhost:8501

## 🔒 Segurança

- Chave da API armazenada em variável de ambiente.
- Consultas SQL restritas à leitura.
- Banco de dados temporário em memória.
- Limitação do volume de resultados das consultas.
- Tratamento de respostas inválidas da IA.

## ⚠️ Limitações

- A base de dados utilizada é fictícia.
- A geração de respostas depende da disponibilidade da API.
- As consultas geradas pela IA podem exigir validação.
- O relatório executivo utiliza consultas predefinidas.

## 📈 Melhorias futuras

- Upload de diferentes arquivos Excel e CSV.
- Integração com PostgreSQL.
- Orquestração de agentes com LangGraph.
- Exportação de relatórios em PDF.
- Testes automatizados com Pytest.
- Integração com n8n.
- Publicação da aplicação na nuvem.

## 👨‍💻 Autor

Gabriel de Aguiar Cavalcante

Estudante de Engenharia de Telecomunicações
na Universidade Federal do Ceará (UFC).

Áreas de interesse: Data Analytics, Business Intelligence,
Engenharia de Dados, Inteligência Artificial e Automação.

GitHub: https://github.com/Gabriel-dac

LinkedIn: https://www.linkedin.com/in/gabriel-cavalcante-385232367/
