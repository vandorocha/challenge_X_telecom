# Evasão de clientes (churn) — Telecom X

Análise exploratória da evasão de clientes de uma operadora de telecomunicações fictícia: extração de dados em JSON aninhado, tratamento com pandas e análise com gráficos, para identificar quais perfis de cliente mais cancelam e propor ações de retenção.

Projeto feito no **Challenge Telecom X (parte 1)** do programa ONE — Oracle Next Education, com a Alura.

![Clientes que cancelaram, por tipo de contrato](imagens/churn_por_contrato.png)

## Problema

Uma em cada quatro pessoas cancela o serviço (26,5%). A empresa precisa saber quais perfis de cliente concentram os cancelamentos para direcionar as ações de retenção.

## O que foi feito

1. **Extração:** leitura do arquivo JSON, com os dados de cada cliente em blocos aninhados (cliente, telefone, internet, conta).
2. **Transformação:** conversão para tabela com `json_normalize`, nomes de colunas simplificados, `TotalCharges` convertido para número (vazios preenchidos com a mediana) e retirada de 224 registros sem a informação de churn.
3. **Análise:** taxa de churn por perfil, contrato, forma de pagamento, tipo de internet, mensalidade e tempo de permanência, com 9 gráficos e correlações.
4. **Relatório:** conclusões e recomendações ao fim do notebook.

## Resultados

Base analisada: 7.043 clientes.

| Grupo | Taxa de churn |
|---|---:|
| Todos os clientes | 26,5% |
| Contrato mês a mês | 42,7% |
| Contrato de 1 ano | 11,3% |
| Contrato de 2 anos | 2,8% |
| Pagamento por Electronic check | 45,3% |
| Internet por fibra óptica | 41,9% |
| Clientes idosos | 41,7% |

- Os contratos mês a mês respondem por **88,6% de todos os cancelamentos**.
- Quem cancela paga, em média, 74,44 por mês, contra 61,27 de quem fica, e cancela com 18 meses de contrato, em média (quem fica tem 38).
- O tempo de permanência é a variável numérica com maior relação com o churn (correlação de −0,35: quanto mais tempo de contrato, menos cancelamento).

![Clientes que cancelaram, por forma de pagamento](imagens/churn_por_pagamento.png)

### Recomendações

1. Campanhas de migração para contratos anuais ou de dois anos.
2. Incentivo ao pagamento automático (cartão ou débito em conta).
3. Acompanhamento ativo nos primeiros meses de contrato.
4. Atendimento dedicado a clientes idosos.
5. Investigar a experiência dos clientes de fibra óptica.

## Tecnologias

Python · pandas · Matplotlib · Seaborn · Jupyter

## Como rodar

```bash
git clone https://github.com/vandorocha/challenge_X_telecom.git
cd challenge_X_telecom
pip install pandas matplotlib seaborn jupyter
jupyter notebook TelecomX_BR.ipynb
```

O notebook lê `TelecomX_Data.json` na mesma pasta e grava a base tratada em `dados_telecom_transformados.csv`.

## Arquivos

```
TelecomX_BR.ipynb          notebook com extração, transformação, análise e relatório
TelecomX_Data.json         base de dados do desafio
TelecomX_dicionario.md     descrição de cada coluna
imagens/                   gráficos usados neste README
```

## Sobre os dados

Base fictícia, fornecida pela Alura para o desafio. Não contém dados de clientes reais.
