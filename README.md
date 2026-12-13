# tcc-lightning-network

Versao tcc-v7: corresponde ao material descrito nos apendices do TCC revisado (14 datas de referencia, de 31/03/2021 a 31/08/2025, em que TODOS os indicadores possuem registro). A janela comeca em 31/03/2021 porque e a primeira data em que todas as fontes tem registro (o TVL da DeFiLlama so existe a partir de marco de 2021). As cinco datas trimestrais dentro da janela em que a mempool.space nao tem registro ficam fora da base (`data/datas_excluidas.csv`). A tag `tcc-v6` e a versao intermediaria, com 19 datas. Os dados brutos anteriores a 2021 continuam em `data/raw/`, mas nao entram na base nem nas figuras. A versao anterior (31 datas, desde 31/03/2018) e a tag `tcc-v5`.

Material suplementar (Apendices A e B) do Trabalho de Conclusao de Curso de Ciencias Economicas de Guilherme Guidotti de Souza (Fundacao Herminio Ometto - FHO), sobre a Lightning Network como infraestrutura de pagamentos em Bitcoin (infraestrutura da rede e custo on-chain que ela se propoe a evitar).

## Conteudo
- `data/raw/` - arquivos baixados exatamente como vieram das APIs, com `registro_coleta.csv` (data da consulta, URL, status HTTP e SHA-256 de cada arquivo).
- `data/base_tcc.csv` - base tratada, em formato longo (uma linha por indicador e data de referencia).
- `data/cobertura.csv` - quantas das 14 datas de referencia possuem registro em cada indicador (todas, pelo filtro de datas comuns).
- `data/datas_excluidas.csv` - datas trimestrais da janela excluidas por faltar registro em algum indicador.
- `scripts/` - codigo em Python: `coletar_dados.py`, `construir_base.py` e `figuras.py`.
- `figuras/` - figuras geradas a partir da base: `fig1_capacidade.png`, `fig2_tvl.png`, `fig3_canais.png`, `fig4_nos.png` e `fig5_custo_onchain.png`.
- `.github/workflows/coletar-dados.yml` - executa os tres scripts nos servidores do GitHub (acionamento manual em Actions).

## Fontes
- mempool.space - capacidade, canais e nos da Lightning Network (`/api/v1/lightning/statistics/all`).
- DeFiLlama - valor total bloqueado (TVL) (`/protocol/lightning-network`).
- Blockchain.com - total diario de taxas em USD (`/charts/transaction-fees-usd`) e numero diario de transacoes confirmadas (`/charts/n-transactions`), usados para calcular o custo medio on-chain por transacao (taxas / transacoes; exclui o subsidio de bloco).

Dados consultados em 03 e 04/11/2026 (a base final usa os arquivos de 04/11/2026). Os valores devem ser conferidos nas fontes: as APIs podem ser revisadas e o endpoint `all` da mempool.space nao consta da lista de intervalos da documentacao consultada.

## Regras de tratamento
- 14 datas de referencia: ultimo dia de cada trimestre de 31/03/2021 a 30/06/2025, mais 31/08/2025 (19 candidatas), mantidas apenas aquelas em que todos os indicadores possuem registro. O inicio em 31/03/2021 e a primeira data com registro em todas as fontes (limitado pelo TVL); as series da mempool.space e da Blockchain.com comecam antes, mas nao sao usadas.
- Para cada data usa-se a observacao real mais proxima anterior ou igual a ela (tratamento T3); a data efetiva fica em `data_observacao`.
- Se a observacao anterior estiver a mais de 45 dias da data de referencia, a data fica sem registro. Nada e interpolado ou estimado.
- Conversoes de unidade (T1): satoshis para BTC; USD para milhoes de USD.
- Razao calculada (T5): custo medio on-chain = taxas totais do dia em USD / transacoes confirmadas no dia.
- Sem registro (T6): data de referencia sem observacao a menos de 45 dias.

## Lacunas conhecidas
- Excluidas por falta de registro na mempool.space: 31/12/2021, 31/12/2023, 31/03/2024, 30/06/2024 e 30/09/2024. TVL e custo on-chain tinham registro nelas, mas nao entram na base.
- O TVL (DeFiLlama) possui registro nas 14 datas da base.
- O custo on-chain (Blockchain.com) e a mempool.space possuem registro nas 14 datas da base.

## Limitacoes
- Os indicadores descrevem a infraestrutura observavel da rede. Nao medem volume de pagamentos, numero de usuarios ou comerciantes, nem custo de uma transferencia.
- A mempool.space informa os nos em quatro categorias (Tor, clearnet, nao anunciados e clearnet+Tor), sem total. Elas sao mantidas separadas e nao devem ser somadas sem confirmar a definicao na documentacao da fonte.
- O custo on-chain refere-se a um unico dia (a data de referencia) e nao representa a media do trimestre. Nao existe nesta base nenhuma medida do custo de um pagamento na Lightning Network, nem de TPS.
- Os maximos e minimos calculados a partir da base referem-se as datas de referencia, nao aos extremos da serie diaria.

## Como reproduzir
```
pip install requests pandas matplotlib
python scripts/coletar_dados.py
python scripts/construir_base.py
python scripts/figuras.py
```
Tambem e possivel executar pela aba Actions do GitHub (workflow "Coletar dados e gerar figuras"). Cada execucao baixa os dados novamente; os resultados podem diferir dos de 04/11/2026 se as fontes tiverem sido revisadas.
