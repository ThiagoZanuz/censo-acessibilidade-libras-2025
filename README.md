# 📊 Análise da Acessibilidade Surda e Oferta de Libras no Brasil (Censo Escolar 2025)

Análise de dados e auditoria da infraestrutura física, recursos pedagógicos e oferta de profissionais de Libras nas escolas brasileiras de Educação Básica, cruzando os **Microdados do Censo Escolar 2025 (INEP)** com a **Sinopse Estatística da Educação Básica 2025**.

---

# 🎯 Objetivo do Projeto

Avaliar o alinhamento entre a **demanda real** (matrículas de estudantes com surdez, deficiência auditiva e surdocegueira) e a **capacidade instalada** nas escolas brasileiras (intérpretes de Libras, materiais bilíngues, salas de atendimento educacional especializado e sinalização acessível), investigando disparidades regionais e lacunas entre infraestrutura física e suporte pedagógico.

---

# 🗂️ Estrutura do Repositório

```text
censo-acessibilidade-libras-2025/
├── data/                                                  # Dados do INEP (ignorados pelo .gitignore)
│   ├── microdados_censo_escolar_2025_v2/                  # Microdados brutos do Censo Escolar 2025
│   └── Sinopse_Estatistica_da_Educacao_Basica_2025_V2/    # Planilha da Sinopse Estatística 2025
│   └── processed/                                         # Diretório das tabelas processadas
├── docs/                                                  # Documentação técnica do projeto
│   └── dicionario_dados.md                                # Mapeamento e definição das variáveis analisadas
├── notebooks/                                             # Pipelines de extração, limpeza e análise
│   └── main.ipynb                                         # Notebook principal de leitura e tratamento (ETL)
├── presentation/                                          # Diretório de apresentações
│   └── acessibilidade_libras_apresentacao_2025.ipynb      # Apresentação do PowerBI
├── .gitignore                                             # Regras de exclusão de arquivos pesados e .venv
├── .python-version                                        # Versão do Python utilizada no projeto
├── pyproject.toml                                         # Dependências e metadados gerenciados pelo uv
└── uv.lock                                                # Trava de versões exatas das dependências
```

---

# 🛠️ Tecnologias Utilizadas

* **Linguagem:** Python 3.12+
* **Gerenciador de Pacotes/Ambiente:** uv
* **Manipulação e ETL:** pandas, openpyxl
* **Visualização de Dados:** Power BI
