# ***Dicionário e Referência de Dados — Projeto Acessibilidade e Libras (Censo Escolar 2025)***

1. **Tabela_Escola_2025_V2.csv (Microdados - Base Principal, Geografia e Infraestrutura)
   Serve como a tabela central do projeto, contendo as chaves de ligação, os filtros administrativos e os indicadores físicos e pedagógicos da instituição de ensino.**

*Chaves e Localização Geográfica:*

CO_ENTIDADE: Código único da escola no INEP (chave primária para unir todas as tabelas dos microdados).

CO_MUNICIPIO: Código IBGE do município (chave territorial para cruzar com a Sinopse Estatística).

NO_REGIAO: Grande Região Geográfica (Norte, Nordeste, Sudeste, Sul, Centro-Oeste).

SG_UF: Sigla da Unidade da Federação (Estado).

NO_REGIAO_GEOG_INTERM: Nome da Região Geográfica Intermediária (polos regionais dentro de cada estado).

CO_REGIAO_GEOG_INTERM: Código da Região Geográfica Intermediária (polos regionais dentro de cada estado).

*Filtros Administrativos:*

TP_SITUACAO_FUNCIONAMENTO: Situação da escola (usado para filtrar apenas 1 - Em Atividade).

TP_DEPENDENCIA: Dependência Administrativa (1 - Federal, 2 - Estadual, 3 - Municipal, 4 - Privada).

*Adoção de Libras e Materiais:*

QT_PROF_TRAD_LIBRAS: Quantidade de tradutores/intérpretes de Libras na escola.

IN_MATERIAL_PED_BIL_SURDOS: Uso de materiais pedagógicos específicos para a educação bilíngue de surdos (0 - Não, 1 - Sim).

*Acessibilidade Física, Visual e Tecnológica:*

IN_ACESSIBILIDADE_SINALIZACAO: Presença de sinalização ou alarme luminoso (0 - Não, 1 - Sim).

IN_ACESSIBILIDADE_SINAL_VISUAL: Presença de sinalização visual no piso ou paredes (0 - Não, 1 - Sim).

IN_SALA_ATENDIMENTO_ESPECIAL: Presença de Sala de Recursos Multifuncionais para Atendimento Educacional Especializado - AEE (0 - Não, 1 - Sim).

QT_EQUIP_LOUSA_DIGITAL: Quantidade de lousas digitais disponíveis na escola (recurso visual de apoio).

2. **Tabela_Docente_2025_V2.csv (Microdados - Apoio em Sala e Capacitação)
   Mede a atuação de profissionais especializados atuando diretamente com os alunos e o nível de formação continuada do mesmo.**

CO_ENTIDADE: Código único da escola (chave para merge com a Tabela de Escola).

QT_DOC_BAS: Número total de docentes da Educação Básica na escola (denominador para taxas percentuais).

QT_DOC_BAS_TRADUTOR_LIBRAS: Quantidade de profissionais exercendo a função de Tradutor/Intérprete de Libras em sala de aula (complementa o indicador da Tabela de Escola).

QT_DOC_BAS_GUIA_INTERPRETE: Quantidade de guia-intérpretes atuantes (atendimento a alunos com surdocegueira).

QT_DOC_BAS_DISC_LIBRAS: Docentes que ministram a disciplina ou componente curricular de Libras.

QT_DOC_BAS_LIBRAS: Docentes atuando diretamente em classes bilíngues de surdos.

QT_DOC_BAS_ESPEC_BIL_SURDOS: Docentes com formação continuada (mínimo 80h) específica em Educação Bilíngue de Surdos.

QT_DOC_BAS_ESPEC_EDUC_TIC: Docentes com formação continuada em Tecnologias de Informação e Comunicação - TIC (para cruzamento com acessibilidade digital).

3. **Tabela_Matricula_2025_V2.csv (Microdados - Modalidade de Ensino por Escola)
   Apresenta o volume de matrículas da Educação Especial e do ensino bilíngue dentro de cada unidade escolar.**

CO_ENTIDADE: Código único da escola (chave para merge com a Tabela de Escola).

QT_MAT_BAS_LIBRAS: Número de matrículas em classe bilíngue de surdos (onde a Libras é a primeira língua de instrução e o Português escrito é a segunda língua).

QT_MAT_ESP: Total geral de matrículas da Educação Especial na escola.

QT_MAT_ESP_CC: Matrículas da Educação Especial em Classes Comuns (turmas regulares inclusivas).

QT_MAT_ESP_CE: Matrículas da Educação Especial em Classes Exclusivas (turmas ou escolas especializadas).

4. **Tabela_Turma_2025_V2.csv (Microdados - Organização das Turmas)
   Identifica a estruturação formal de turmas bilíngues e a presença da Libras na grade curricular.**

CO_ENTIDADE: Código único da escola (chave para merge com a Tabela de Escola).

QT_TUR_BAS: Número total de turmas da Educação Básica na escola (denominador).

QT_TUR_BAS_LIBRAS: Quantidade de turmas bilíngues de surdos na escola.

QT_TUR_BAS_DISC_LIBRAS: Quantidade de turmas que possuem Libras como disciplina na grade curricular.

5. **Tabela_Gestor_Escolar_2025_V2.csv (Microdados - Capacitação da Gestão)
   Avalia o preparo da liderança escolar para gerir políticas de inclusão e educação bilíngue.**

CO_ENTIDADE: Código único da escola (chave para merge com a Tabela de Escola).

QT_GEST_BAS: Número total de gestores escolares da Educação Básica na escola (denominador).

QT_GEST_BAS_ESPEC_BIL_SURDOS: Gestores escolares com formação continuada específica em Educação Bilíngue de Surdos.

6. **Sinopse_Estatistica_da_Educacao_Basica_2025_V2.xlsx (Sinopse - Demanda Real por Tipo de Deficiência)
   Como os microdados anonimizam o tipo específico de deficiência por causa da LGPD, a Sinopse Estatística fornece a demanda real de estudantes com condição auditiva agregada por Município (CO_MUNICIPIO) e Estado (UF).**

Aba 1.58 (df_sinopse_matriculas_totais): Total geral de matrículas da Educação Especial (Classes Comuns + Exclusivas) discriminadas por tipo de deficiência (Surdez, Deficiência Auditiva e Surdocegueira) por município e estado.

Aba 1.65 (df_sinopse_matriculas_comuns): Matrículas de alunos com Surdez, Deficiência Auditiva e Surdocegueira incluídos em Classes Comuns (base legal para auditar o déficit de Tradutores/Intérpretes de Libras em sala de aula).

Aba 1.72 (df_sinopse_matriculas_exclusivas): Matrículas de alunos com Surdez, Deficiência Auditiva e Surdocegueira atendidos em Classes Exclusivas / Escolas Especializada

1. **Identificação e Filtros Base (Presentes em todas as tabelas)**
   **Essas colunas servem para mergear os arquivos e criar os gráficos no Power BI:**

CO_ENTIDADE / NO_ENTIDADE: Código único e nome da escola (chave para juntar as tabelas).

NO_REGIAO, SG_UF, NO_MUNICIPIO: Localização geográfica.

TP_DEPENDENCIA: Dependência Administrativa (1 - Federal, 2 - Estadual, 3 - Municipal, 4 - Privada).

CO_REDE: Rede de Ensino (1 - Pública, 2 - Privada).

TP_LOCALIZACAO: Zona (1 - Urbana, 2 - Rural).

TP_SITUACAO_FUNCIONAMENTO (na Tabela de Escola): Para filtrar apenas escolas 1 - Em Atividade na etapa de limpeza.

2. **Tabela de Escola - Infraestrutura, Libras e Acesso Digital**

IN_PROF_TRAD_LIBRAS: Indica se a escola possui Tradutor e Intérprete de Libras para ambientes fora da sala de aula (0 - Não, 1 - Sim).

QT_PROF_TRAD_LIBRAS: Quantidade de tradutores/intérpretes de Libras na escola (Obs: o valor 88888 marca outliers definidos pelo INEP).

IN_MATERIAL_PED_BIL_SURDOS: Uso de materiais pedagógicos específicos para a educação bilíngue de surdos (0 - Não, 1 - Sim).

*Acessibilidade Física / Visual (Sinalização):*

IN_ACESSIBILIDADE_SINALIZACAO: Sinalização ou alarme luminoso (0 - Não, 1 - Sim).

IN_ACESSIBILIDADE_SINAL_VISUAL: Sinalização visual no piso/paredes (0 - Não, 1 - Sim).

IN_SALA_ATENDIMENTO_ESPECIAL: Presença de Sala de Recursos Multifuncionais para AEE (0 - Não, 1 - Sim).

TP_AEE: Oferta de Atendimento Educacional Especializado (0 - Não oferece, 1 - Não exclusivamente, 2 - Exclusivamente).

*Acessibilidade Digital e Tecnologia (Crucial para o seu tema):*

IN_EQUIP_LOUSA_DIGITAL / QT_EQUIP_LOUSA_DIGITAL: Presença e quantidade de lousas digitais (recurso visual importante para alunos surdos).

3. **Tabela de Matrícula - Demanda de Alunos**

QT_MAT_BAS_LIBRAS: Número de matrículas em Classe bilíngue de surdos (onde a Libras é a língua de instrução e o português escrito é a segunda língua).

QT_MAT_ESP: Total de matrículas da Educação Especial na escola.

QT_MAT_ESP_CC vs. QT_MAT_ESP_CE: Matrículas da Educação Especial em Classes Comuns (inclusivas) versus Classes Exclusivas.

4. **Tabela de Docente - Capacitação e Apoio em Sala**

QT_DOC_BAS_TRADUTOR_LIBRAS: Quantidade de profissionais exercendo a função de tradutor/intérprete de Libras em sala de aula (complementa o da Tabela de Escola, que mede fora da sala).

QT_DOC_BAS_GUIA_INTERPRETE: Quantidade de guia-intérpretes (para surdocegueira).

QT_DOC_BAS_DISC_LIBRAS: Docentes que ministram a disciplina de Libras.

QT_DOC_BAS_ESPEC_BIL_SURDOS: Docentes com formação continuada (mínimo 80h) específica em Educação bilíngue de surdos.

QT_DOC_BAS_ESPEC_EDUC_TIC: Docentes com formação continuada em Tecnologia de Informação e Comunicação (TIC) (para cruzar com acessibilidade digital).

QT_DOC_BAS_LIBRAS: Docentes atuando em classes bilíngues de surdos.

QT_DOC_BAS: Número de Docentes da Educação Básica.

5. **Tabela de Turma e Tabela de Gestor — Complementos**

*Tabela de Turma:*

QT_TUR_BAS_LIBRAS: Quantidade de turmas bilíngues de surdos na escola.

QT_TUR_BAS_DISC_LIBRAS: Turmas que possuem Libras na grade curricular.

*Tabela de Gestor:*

QT_GEST_BAS_ESPEC_BIL_SURDOS: Gestores escolares com formação continuada em educação bilíngue de surdos.

QT_TUR_BAS: Número de Turmas da Educação Básica

QT_GEST_BAS: Número de Gestores Escolares da Educação Básica.
