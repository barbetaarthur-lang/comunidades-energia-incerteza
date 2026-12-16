# Custo de operação de comunidades de energia sob incerteza

Códigos do trabalho de mestrado de **Arthur Barbeta de Freitas** no Programa de Pós-Graduação em Engenharia Elétrica (PPEE) da Universidade Federal de Juiz de Fora (UFJF).

O trabalho minimiza o custo de operação de várias comunidades de energia com o **fluxo de potência AC dentro da otimização**, primeiro sem incerteza (Etapa 1) e depois com a geração fotovoltaica e a carga incertas, num mercado conjunto de energia e reserva em dois estágios (Etapa 2).

## Conteúdo

| Pasta | Notebook | O que faz |
| --- | --- | --- |
| `etapa1/` | `etapa1_3barras_fpo_ac_comunidades.ipynb` | Despacho determinístico de 24 h de três comunidades num anel de 3 barras, com fluxo AC na forma polar; preços nodais lidos como duais do balanço; validação com pandapower; caso sem limite de linha. |
| `etapa2/` | `etapa2_3barras_estocastico_energia_reserva.ipynb` | Mesmo sistema com energia e reserva em dois estágios; 1.000 dias sorteados com erro AR(1), reduzidos a 10 cenários por k-means; cálculo de RP, EV, EEV e WS, VSS e EVPI. |

Os dois notebooks estão salvos já executados, com todas as saídas: dá para ler os resultados direto no GitHub, sem rodar nada.

## Principais resultados

Valores em unidades monetárias (UM).

| Etapa | Resultado |
| --- | --- |
| 1 | Custo do dia de 74.453 UM; o limite da linha L12 custa 163,70 UM por dia, mas eleva o preço nodal da Comunidade 2 às 22 h de 463 para 703 UM/MWh. |
| 2 | Custo esperado de 76.745 UM; VSS de 1.099 UM (1,4%) e EVPI de 1.815 UM (2,4%); a rede define quais recursos oferecem reserva útil. |

## Como rodar

1. Python 3.10 ou mais novo. Baixe o repositório:
   ```bash
   git clone https://github.com/barbetaarthur-lang/comunidades-energia-incerteza.git
   cd comunidades-energia-incerteza
   ```
   (ou use o botão **Code → Download ZIP** na página do repositório)
2. Instale as dependências:
   ```bash
   pip install -r requirements.txt
   ```
3. Instale o solver IPOPT. O caminho mais simples, inclusive no Windows:
   ```bash
   pip install idaes-pse
   idaes get-extensions
   ```
   Os notebooks procuram o `ipopt` no PATH e nas pastas do IDAES; também rodam no Google Colab.
4. Abra os notebooks com `jupyter notebook` e execute na ordem.

A Etapa 1 resolve em menos de um segundo. A Etapa 2 resolve vários problemas AC (um por cenário e por método) e leva alguns minutos.

## Observações

- Os dados do sistema de 3 barras (custos, tarifa, cargas e FV) são ilustrativos.
- O desenvolvimento do código contou com apoio do Claude (Anthropic), assistente de IA generativa; o problema, as hipóteses e a conferência dos resultados são do autor.
