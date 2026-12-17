# Marca XClick

Arquivos da marca da holding **XClick**, hospedados aqui para uso em assinatura de e-mail,
onde o cliente precisa buscar a imagem por um endereco publico.

- `xclick-lockup.png` — lockup para fundo claro, 400x104, fundo transparente
- `xclick-lockup.svg` — o mesmo lockup em vetor

Cor da holding: **Grafite `#12100E`** (martelo do Edgard em 17/12/2026, depois do Rubi).
O Rubi `#CF1021` foi martelo mais cedo no mesmo dia e esta **revogado** para a holding.

O laranja `#F86002` e do **XClick Ads**, nao da holding.

## Correcao de 17/12/2026 — o X dobrado

O primeiro lockup trazia o simbolo X e, ao lado, a palavra **XCLICK** por extenso. Lia-se
"X XCLICK", com o X duas vezes. Corrigido: **o simbolo passou a ser a letra X da palavra**,
e ao lado vem escrito apenas **CLICK**.

Use sempre os arquivos `-v2`:

- `xclick-lockup-v2.png` / `.svg` — fundo claro
- `xclick-lockup-escuro-v2.png` / `.svg` — fundo escuro

Os arquivos sem `-v2` ficam so como historico, e **nao devem ser usados**.

## Ajuste de 17/12/2026 — o peso do simbolo

O Edgard notou que o X parecia maior que as letras. A medicao em pixel mostrou que a
**altura ja estava certa** (X com 74 px contra 76 das maiusculas), mas a **largura nao**:
o simbolo tinha 80 px e a letra mais larga, o K, 72. Era a forma mais larga do conjunto,
e um X diagonal e cheio ainda pesa mais no olho que letra de haste reta.

Ajustado: o simbolo foi **escalado para 90%**, mantendo a proporcao.

| | antes | agora |
|---|---|---|
| simbolo | 80 x 74 | **72 x 68** |
| letra mais larga (K) | 72 | 72 |
| vao ate o C | 7 px | **6 px**, igual ao das letras |
| centro vertical | — | alinhado com as maiusculas, 0 px de diferenca |

Use sempre os arquivos **`-v3`**. Os `-v2` e os sem sufixo ficam como historico.

## Martelo de 17/12/2026, no fim do dia — grafite, e o X maior

Duas mudancas de uma vez, e as duas sao martelo do Edgard.

**1. A cor.** A holding deixa de ter cor propria e passa a ser **neutra, grafite `#12100E`**.
O motivo e de estrutura, nao de gosto: a XClick e holding, e embaixo dela vem a XClickAds
(laranja `#F86002`) e ainda virao ID, Pay e Tracking, cada uma com a sua cor. Mae colorida
disputa com filha colorida. Mae neutra emoldura todas. De quebra, imprime em uma tinta so e
funciona em carimbo, bordado e serigrafia.

**2. A proporcao, invertida.** Antes o simbolo era mais baixo que as letras. Agora ele manda.

| | v3 | **v4** |
|---|---|---|
| simbolo | 72 x 68 | **102 x 92** |
| maiusculas | 66-68 | 66-68 |
| razao simbolo / maiuscula | 0,97x | **1,35x** |
| centro vertical | alinhado | alinhado, 49,5 px nos seis blocos |

Use sempre os arquivos **`-v4`**:

- `xclick-lockup-v4.png` / `.svg` — fundo claro, grafite `#12100E`
- `xclick-lockup-escuro-v4.png` / `.svg` — fundo escuro, `#F7F2EC`

Os `-v3`, `-v2` e os sem sufixo ficam como historico e **nao devem ser usados**.
