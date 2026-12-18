# Métodos de Economia Aplicada

> Guia de escolha de método para dissertações e artigos de Economia Aplicada. Complementa `tipos-pesquisa.md` (que é mais voltado a Ciências Humanas e Sociais).

⚠️ A skill **não** escolhe o método pelo(a) pesquisador(a). Ela ajuda a casar pergunta, dado e hipótese de identificação, e aponta fragilidades.

---

## 1. Comece pela pergunta

| Tipo de pergunta | Exemplo | Família de métodos |
|---|---|---|
| **Descritiva** | Como evoluiu o orçamento discricionário da universidade entre 2020 e 2025? | Estatística descritiva, números-índice, deflacionamento, decomposição |
| **Associação** | Campi com mais alunos recebem mais custeio por aluno? | Regressão (MQO, painel) sem interpretação causal |
| **Causal** | A EC 95/2016 reduziu o investimento das universidades federais? | DiD, controle sintético, RDD, VI, séries temporais interrompidas |
| **Eficiência** | Quais campi transformam recursos em formados com menos custo? | DEA, fronteira estocástica (SFA), índice de Malmquist |
| **Distributiva** | A matriz de distribuição interna é equitativa entre campi? | Gini, Theil, índices de concentração, shift-share |
| **Previsão** | Quanto será o custeio em 2027? | ARIMA, VAR, modelos de espaço de estado |

---

## 2. Métodos e quando usar

### Regressão linear (MQO)
- **Use quando**: quer medir associação controlando por covariáveis.
- **Cuidado**: viés de variável omitida, heterocedasticidade (use erros robustos), multicolinearidade.

### Dados em painel
- **Efeitos fixos (FE)**: controla características fixas não observadas da unidade (campus, universidade, município).
- **Efeitos aleatórios (RE)**: só se o efeito não observado for não correlacionado com os regressores. Teste de Hausman para escolher.
- **Erros-padrão**: agrupe (cluster) no nível da unidade. Com poucos clusters (< 30-50), use wild cluster bootstrap.
- **Painel curto (T pequeno) e N pequeno** é comum em dados de uma única universidade: deixe claro o limite de inferência.

### Diferenças em diferenças (DiD)
- **Use quando**: um grupo é exposto a uma política e outro não, e há dados antes e depois.
- **Hipótese central**: tendências paralelas. Mostre gráfico de event study.
- **Tratamento escalonado** (unidades tratadas em anos diferentes): o TWFE tradicional pode ser viesado. Use Callaway & Sant'Anna (2021), Sun & Abraham (2021) ou de Chaisemartin & D'Haultfœuille (2020).

### Controle sintético
- **Use quando**: há uma (ou poucas) unidade tratada e muitas não tratadas, com série longa antes do tratamento.
- Inferência por testes placebo.

### Regressão descontínua (RDD)
- **Use quando**: a política é atribuída por um corte numa variável contínua (nota, população, renda).

### Variáveis instrumentais (VI / 2SLS)
- **Use quando**: o regressor de interesse é endógeno e há um instrumento relevante e exógeno. Reporte o F do primeiro estágio.

### Pareamento (PSM) e ponderação
- **Use quando**: seleção em observáveis é plausível. Mostre balanceamento antes e depois.

### Séries temporais
- **Estacionariedade**: ADF, KPSS, Phillips-Perron.
- **Cointegração**: Engle-Granger, Johansen; modelo VEC.
- **VAR** e funções impulso-resposta para choques fiscais.
- **Séries interrompidas (ITS)**: quebra estrutural em data conhecida (ex.: teto de gastos, pandemia). Teste de Chow / Bai-Perron.

### Eficiência: DEA e SFA
- **DEA** (Análise Envoltória de Dados): não paramétrico, múltiplos insumos e produtos. Escolha CRS vs VRS e orientação (insumo ou produto). Muito usado em eficiência de universidades e campi.
- **SFA** (Fronteira Estocástica): paramétrico, separa ineficiência de ruído.
- **Malmquist**: variação de produtividade no tempo.
- Cuidado com poucas DMUs (regra prática: DMUs ≥ 3 × (insumos + produtos)).

### Medidas de distribuição
- Gini, Theil (decomponível entre e dentro de grupos), razão de Palma, curva de Lorenz.
- **Shift-share** para decompor variação em componente geral, estrutural e diferencial.

---

## 3. Tratamento de dados monetários (obrigatório)

- **Deflacione** valores nominais. Para orçamento público, use IPCA (IBGE) ou deflator implícito do PIB, e diga qual e o ano-base.
- Diferencie **dotação, empenho, liquidação e pagamento**, e **restos a pagar**. Misturar estágios da despesa é erro comum.
- Separe **despesa obrigatória** (pessoal, benefícios) de **discricionária** (custeio e investimento), e **fonte do Tesouro** de **receita própria**.
- Normalize por escala quando comparar unidades (por aluno, por aluno equivalente, por docente).

---

## 4. Software

| Ferramenta | Pacotes úteis |
|---|---|
| **R** | `fixest` (painel, DiD, event study), `did` (Callaway & Sant'Anna), `Synth`/`tidysynth`, `rdrobust`, `plm`, `vars`, `urca`, `Benchmarking` (DEA/SFA), `sidrar`, `ipeadatar`, `rbcb`, `basedosdados` |
| **Stata** | `reghdfe`, `csdid`, `synth`, `rdrobust`, `xtabond2`, `dea`, `frontier` |
| **Python** | `statsmodels`, `linearmodels`, `pyfixest`, `differences`, `rdrobust`, `pydea`/`pyDEA` (conferir manutenção), `python-bcb`, `ipeadatapy`, `basedosdados` |

---

## 5. Referências de método (conferir edição antes de citar)

- WOOLDRIDGE, J. M. **Introdução à econometria: uma abordagem moderna**. São Paulo: Cengage. (edição brasileira; conferir ano)
- WOOLDRIDGE, J. M. **Econometric analysis of cross section and panel data**. 2. ed. Cambridge: MIT Press, 2010.
- ANGRIST, J. D.; PISCHKE, J.-S. **Mostly harmless econometrics**. Princeton: Princeton University Press, 2009.
- CUNNINGHAM, S. **Causal inference: the mixtape**. New Haven: Yale University Press, 2021.
- GUJARATI, D. N.; PORTER, D. C. **Econometria básica**. Porto Alegre: AMGH. (conferir edição)
- BUENO, R. L. S. **Econometria de séries temporais**. São Paulo: Cengage. (conferir edição)
- CALLAWAY, B.; SANT'ANNA, P. H. C. Difference-in-differences with multiple time periods. **Journal of Econometrics**, v. 225, n. 2, p. 200-230, 2021.
- ABADIE, A. Using synthetic controls: feasibility, data requirements, and methodological aspects. **Journal of Economic Literature**, v. 59, n. 2, p. 391-425, 2021.
- COOPER, W. W.; SEIFORD, L. M.; TONE, K. **Data envelopment analysis**. 2. ed. New York: Springer, 2007.
- MENEZES-FILHO, N. (org.). **Avaliação econômica de projetos sociais**. São Paulo: Fundação Itaú Social. (conferir ano e edição)

> Regra do integrity gate: antes de citar qualquer item acima no texto final, confirme ano, edição e páginas na obra ou via DOI.

---

## 6. Checklist do revisor (Economia)

- [ ] A pergunta é descritiva, associativa ou causal? O texto usa linguagem causal só quando a identificação sustenta?
- [ ] A hipótese de identificação está escrita explicitamente?
- [ ] Os valores monetários estão deflacionados, com índice e ano-base?
- [ ] Os erros-padrão estão agrupados no nível certo?
- [ ] Há testes de robustez (especificações alternativas, placebo, janela diferente)?
- [ ] Os dados e o código são reprodutíveis?
- [ ] Os códigos JEL estão no resumo?
