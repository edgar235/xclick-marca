# Marca XClick

Arquivos da marca da holding **XClick**, hospedados aqui para uso em assinatura de e-mail,
onde o cliente precisa buscar a imagem por um endereco publico.

- `xclick-lockup.png` — lockup para fundo claro, 400x104, fundo transparente
- `xclick-lockup.svg` — o mesmo lockup em vetor

Cor da holding: **Rubi `#CF1021`**. Tinta escura: `#12100E`.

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
