# Análise exploratória de repositórios Python no GitHub
Autor: Thiago Nunes Costa dos Santos
Disciplina: Introdução à Ciência de Dados

## 1. Objetivo
Analisar estrelas e forks de até 20 repositórios públicos populares cuja linguagem principal seja Python.

## 2. Fontes de dados
API: https://api.github.com/search/repositories
Parâmetros: {'q': 'language:Python stars:>1000 fork:false archived:false is:public', 'sort': 'stars', 'order': 'desc', 'per_page': 20, 'page': 1}

## 3. Metodologia
Requisição GET com timeout, preservação dos campos brutos selecionados em JSON, conversão para DataFrame, limpeza de tipos, nulos e duplicatas. Licenças ausentes são rotuladas e datas desconhecidas preservadas. Razão de forks por 100 estrelas calculada.
Registros coletados: 20. Removidos: 0.
Ausentes finais: {'id': 0, 'repositorio': 0, 'url': 0, 'linguagem': 0, 'estrelas': 0, 'forks': 0, 'itens_abertos': 0, 'licenca': 0, 'criado_em': 0, 'ultimo_push': 0, 'forks_por_100_estrelas': 0, 'coletado_em_utc': 0}

## 4. Dataset final
- Total de registros: 20
- Total de colunas: 12
- Período da coleta (UTC): 2026-12-08T02:12:11.326940+00:00
- Tamanho do CSV (KB): 4.14

| Coluna | Tipo | Descrição |
|---|---|---|
| id | int64 | Identificador |
| repositorio | string | Nome completo |
| url | string | URL pública |
| linguagem | string | Linguagem principal |
| estrelas | int64 | Total de estrelas |
| forks | int64 | Total de forks |
| itens_abertos | int64 | Issues e PRs abertos |
| licenca | object | SPDX ou ausência |
| criado_em | datetime64[ns, UTC] | Criação UTC |
| ultimo_push | datetime64[ns, UTC] | Último push UTC |
| forks_por_100_estrelas | float64 | Razão percentual |
| coletado_em_utc | datetime64[ns, UTC] | Instante da coleta UTC |

## 5. Análise exploratória
```
        estrelas     forks  itens_abertos  forks_por_100_estrelas
count      20.00     20.00          20.00                   20.00
mean   234617.75  32715.40        3834.10                   13.90
std     99585.08  18268.32       11995.25                    5.71
min    150493.00  10506.00          23.00                    6.69
25%    162101.25  16486.00         253.75                    8.96
50%    196970.50  27452.00        1077.50                   12.20
75%    274575.25  47204.75        1766.00                   17.26
max    503555.00  67472.00       54639.00                   24.33
```

![Estrelas](grafico_estrelas.png)

![Correlação](grafico_correlacao.png)

## 6. Insights e conclusão
Analisando os dados coletados, podemos observar que o repositório public-apis/public-apis apresentou a maior quantidade de estrelas (503.555), enquanto o EbookFoundation/free-programming-books apresentou a maior quantidade de forks (67.472).

Ao comparar as duas variáveis, encontramos uma correlação de Pearson de aproximadamente 0,727. Isso indica uma associação linear positiva relativamente forte entre estrelas e forks na amostra analisada. Porém, não podemos afirmar que o aumento de uma dessas variáveis seja a causa do aumento da outra.

Outro ponto que chamou a atenção foi a quantidade de itens abertos no repositório NousResearch/hermes-agent, que representa aproximadamente 71,25% do total da amostra. Considero importante investigar esse valor antes de decidir se é necessário algum tratamento adicional. Uma quantidade elevada de itens abertos não significa necessariamente que o projeto tenha mais problemas.

Dos 20 repositórios, seis não tiveram uma licença identificada de forma conclusiva pela API. O tratamento permitiu manter esses registros no dataset sem atribuir uma licença que não foi confirmada.

Com base nos resultados, considero que o objetivo do projeto foi atendido. Porém, como foram selecionados apenas 20 repositórios populares, não podemos considerar esses resultados representativos de todos os repositórios Python do GitHub.

### Aprendizados e dificuldades
Durante o desenvolvimento do projeto, foi possível aplicar os conceitos de requisições HTTP, manipulação de dados no formato JSON, criação de DataFrames e análise exploratória com Pandas. Também foi possível compreender a importância de preservar os dados coletados antes de realizar qualquer tratamento.

Um dos pontos que exigiu atenção foi o tratamento das informações sobre licenças, pois a ausência dessa informação não permite concluir que o repositório não possui uma licença. Outro ponto foi a interpretação da correlação, que indica uma associação entre as variáveis, mas não comprova uma relação de causa e efeito.

Na execução final do notebook não foram registrados erros. Para reproduzir os resultados, é importante utilizar os dados da coleta original, pois as informações disponíveis no GitHub podem mudar.

## 7. Limitações
A amostra foi selecionada por quantidade de estrelas e não de forma aleatória. Os dados representam apenas o momento da coleta. Estrelas, forks e itens abertos não são medidas diretas de qualidade, segurança ou utilização efetiva. A linguagem principal informada pelo GitHub não garante que todo o conteúdo do repositório seja código Python.

## 8. Próximos passos
Ampliar a quantidade de registros, incluir diferentes faixas de popularidade e realizar coletas em períodos distintos para acompanhar a evolução das métricas.

## 9. Código

Notebook: [Projeto_GitHub.ipynb](../Projeto_GitHub.ipynb).

Instalar requests, pandas e matplotlib no Jupyter e executar todas as células em ordem. Token opcional via GITHUB_TOKEN. Para reproduzir dados salvos, usar REUTILIZAR_CACHE = True.

**Repositório do projeto:**
https://github.com/thnunesrjbr/analise-repositorios-github

## 10. Referências
- Aulas 4.1 e 4.2, Danilo Pereira; modelo Moodle.
- https://docs.github.com/en/rest/search/search#search-repositories
- https://pandas.pydata.org/docs/
- https://matplotlib.org/stable/
