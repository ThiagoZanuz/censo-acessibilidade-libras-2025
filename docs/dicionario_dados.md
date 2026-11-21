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

*Notas:*

- 1 - O mesmo aluno pode ter mais de uma matrícula
- 2 - Não inclui matrículas em turmas de Atividade Complementar e Atendimento Educacional Especializado (AEE).
- 3 - Educação Especial compreende matrículas de alunos com deficiência, transtorno do espectro autista (TEA), altas habilidades ou superdotação, realizadas em classes comuns ou classes exclusivas.
- 4 - O mesmo aluno pode ter mais de um tipo de deficiência, transtorno do espectro autista (TEA), altas habilidades ou superdotação.


***Dados sentinelas terão como valor padrão: 88888.***
