# Análise exploratória de repositórios Python no GitHub

Projeto desenvolvido para a disciplina Introdução à Ciência de Dados da especialização em Ciência de Dados do IFSP, com base nas Aulas 4.1 e 4.2.

## Objetivo
A proposta é coletar informações de repositórios públicos do GitHub utilizando Python e analisar a relação entre estrelas e forks. Foram selecionados 20 repositórios classificados pelo GitHub com Python como linguagem principal, ordenados por estrelas.

## Tecnologias utilizadas
- Python e Jupyter Notebook
- Requests para consumo da API REST do GitHub
- Pandas para tratamento e análise dos dados
- Matplotlib para geração dos gráficos

## Como executar
Na pasta principal do projeto, instale as dependências no ambiente Python utilizado pelo Jupyter:

```bash
python -m pip install requests pandas matplotlib notebook
```

Abra `Projeto_GitHub.ipynb` no VS Code ou Jupyter e execute todas as células em ordem. A configuração `REUTILIZAR_CACHE = True` utiliza o JSON da coleta original, preservando os resultados apresentados. Uma nova coleta pode ser realizada com `False`, mas os resultados poderão ser diferentes e a interpretação deverá ser revisada. Caso seja necessário utilizar um token, configure a variável de ambiente `GITHUB_TOKEN`. Não publique credenciais.

## Resultados
Foram coletados 20 registros válidos, com 12 colunas no dataset final. A correlação de Pearson entre estrelas e forks foi de aproximadamente 0,727, indicando uma associação linear positiva relativamente forte na amostra. Esse resultado não comprova causalidade e não representa todos os repositórios Python do GitHub.

A coleta foi realizada em 07/12/2026, às 23h12 (horário de Brasília).

![Repositórios com mais estrelas](projeto_github_dados/grafico_estrelas.png)

![Relação entre estrelas e forks](projeto_github_dados/grafico_correlacao.png)

## Estrutura do projeto
- [Notebook](Projeto_GitHub.ipynb): código, metodologia e análise.
- [Dados brutos](projeto_github_dados/dados_brutos.json): campos selecionados da resposta da API e parâmetros da coleta.
- [Dataset final](projeto_github_dados/dataset_final.csv): dados tratados.
- [Documentação](projeto_github_dados/documentacao.md): metodologia, resultados, limitações e aprendizados.
- `grafico_estrelas.png` e `grafico_correlacao.png`: visualizações.

## Autor
Thiago Nunes Costa dos Santos
