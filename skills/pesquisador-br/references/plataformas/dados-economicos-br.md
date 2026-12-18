# Bases de dados econômicos e orçamentários do Brasil

> Onde buscar dados para pesquisa em Economia Aplicada, com ênfase em finanças públicas e orçamento federal (inclusive universidades federais).

⚠️ URLs, APIs e nomes de sistemas mudam com frequência. Confira a página oficial antes de descrever a fonte na metodologia, e registre **data de extração** e **filtros usados** (exigência de reprodutibilidade).

> 🔎 **Suposições desta versão**: itens marcados com `(conferir)` foram escritos de memória e ainda não checados na fonte.

---

## Estatísticas gerais

### IBGE / SIDRA
- **O que tem**: PIB (nacional, estadual, municipal), IPCA e INPC, PNAD Contínua, Censo, POF, PIA, estimativas de população.
- **Acesso**: https://sidra.ibge.gov.br · API: https://apisidra.ibge.gov.br
- **Pacotes**: R `sidrar`; Python `sidrapy` (conferir)
- **Uso típico**: deflacionar séries pelo IPCA; PIB municipal para controles regionais.

### Ipeadata (IPEA)
- **O que tem**: milhares de séries macro, regionais e sociais, já harmonizadas.
- **Acesso**: http://www.ipeadata.gov.br
- **Pacotes**: R `ipeadatar`; Python `ipeadatapy`

### Banco Central — SGS
- **O que tem**: Selic, câmbio, crédito, expectativas (Focus), resultado fiscal.
- **Acesso**: https://www3.bcb.gov.br/sgspub · API de dados abertos do BCB
- **Pacotes**: R `rbcb`; Python `python-bcb`

### Base dos Dados
- **O que tem**: várias bases públicas já limpas e padronizadas (RAIS, Censo Escolar, Siconfi, etc.) num data lake.
- **Acesso**: https://basedosdados.org (consulta via BigQuery; exige conta Google Cloud)
- **Pacotes**: R e Python `basedosdados`

---

## Mercado de trabalho

### RAIS e Novo CAGED (MTE / PDET)
- **RAIS**: estoque anual de vínculos formais, por estabelecimento e trabalhador.
- **Novo CAGED**: admissões e desligamentos mensais (desde 2020).
- **Acesso**: Programa de Disseminação das Estatísticas do Trabalho (PDET); microdados identificados só com termo de compromisso. Alternativa prática: Base dos Dados.

---

## Finanças públicas e orçamento federal

### SIOP — Sistema Integrado de Planejamento e Orçamento
- **O que tem**: dotação (PLOA, LOA, créditos), empenho, liquidação e pagamento por órgão, unidade orçamentária, programa, ação, natureza de despesa e fonte.
- **Acesso público**: Painel do Orçamento Federal e dados abertos em https://orcamento.dados.gov.br (com dicionário de dados por exercício)
- **Uso típico**: comparar universidades federais (cada uma é uma unidade orçamentária do MEC) ao longo do tempo.

### Tesouro Transparente
- **O que tem**: resultado do Tesouro, dívida, transferências, Siconfi, boletins e o **Tesouro Gerencial** em versão aberta de relatórios.
- **Acesso**: https://www.tesourotransparente.gov.br
- **Siconfi**: contas de estados e municípios (RREO, RGF, DCA). API: https://apidatalake.tesouro.gov.br (conferir)

### Tesouro Gerencial / SIAFI
- **O que tem**: execução orçamentária e financeira detalhada por UG, UGR, nota de empenho, favorecido.
- **Acesso**: **restrito** a servidores com perfil SIAFI. Relatórios extraídos por servidores (ex.: execução por UGR e descentralizações internas) são fonte primária válida, mas a dissertação deve descrever como foram extraídos e, se possível, disponibilizar a versão agregada.
- **Uso típico em universidade multicampi**: Unidade Gestora Responsável (UGR) por campus, créditos descentralizados, disponibilidade orçamentária por exercício.

### Portal da Transparência (CGU)
- **O que tem**: despesas por órgão e favorecido, servidores e remunerações, convênios, cartão de pagamento.
- **Acesso**: https://portaldatransparencia.gov.br · API com cadastro de chave.

### LOA, PLOA e relatórios bimestrais
- Leis e anexos em https://www.gov.br/planejamento (Orçamentos Anuais) e no Congresso (Consultoria de Orçamento da Câmara e do Senado).

---

## Ensino superior (para temas de orçamento universitário)

### INEP — Censo da Educação Superior
- **O que tem**: matrículas, ingressantes, concluintes, docentes, por IES, curso e município.
- **Acesso**: microdados em https://www.gov.br/inep (Dados Abertos)

### Plataforma Nilo Peçanha
- Para Institutos Federais (rede EPCT). Não cobre universidades. Útil só como comparação.

### CAPES — Dados Abertos
- Programas de pós-graduação, discentes, docentes, produção. https://dadosabertos.capes.gov.br

### Matriz OCC (Orçamento de Outros Custeios e Capital)
- Modelo de distribuição de recursos discricionários entre universidades federais, baseado em **aluno equivalente** e indicadores de qualidade, pactuado entre MEC e Andifes.
- Base legal: **Decreto nº 7.233/2010** (autonomia orçamentária das universidades) e portaria do MEC que institui a matriz (conferir número e ano).
- Universidades costumam reproduzir uma **matriz interna** para distribuir recursos entre campi e unidades. Os documentos internos (ex.: Plano de Gestão Orçamentária) são fonte primária para esse tipo de estudo.

---

## Dados regionais (Pará / Amazônia)

- **FAPESPA** — estatísticas e anuários do Pará (conferir URL vigente)
- **IBGE Cidades** — indicadores municipais
- **Atlas do Desenvolvimento Humano (PNUD/IPEA/FJP)** — IDHM por município

---

## Boas práticas de citação da fonte de dados

ABNT NBR 6023 para base de dados online, exemplo:

> BRASIL. Ministério do Planejamento e Orçamento. **Sistema Integrado de Planejamento e Orçamento (SIOP)**: painel do orçamento federal. Brasília, DF, [20--]. Disponível em: https://www1.siop.planejamento.gov.br. Acesso em: 18 dez. 2026.

(conferir URL do painel no momento da extração)

Na seção de metodologia, informe: sistema, data de extração, filtros (exercício, órgão, UO, UGR, natureza de despesa, fonte), estágio da despesa e deflator.
