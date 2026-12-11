# Calma, Calabreso — pet para o Hermes Agent

Mascote animado para o [Hermes Agent](https://hermes-agent.nousresearch.com) (formato Petdex: spritesheet 1536×1872, frames de 192×208).
Sprites geradas por IA (Gemini). Projeto de fã, sem vínculo com pessoas, marcas ou programas citados.

![preview](preview.png)

## Instalar

```sh
mkdir -p ~/.hermes/pets/calma-calabreso && cd ~/.hermes/pets/calma-calabreso
curl -fsSLO https://raw.githubusercontent.com/lfcanhete/hermes-pet-calma-calabreso/main/calma-calabreso/pet.json
curl -fsSLO https://raw.githubusercontent.com/lfcanhete/hermes-pet-calma-calabreso/main/calma-calabreso/spritesheet.webp
hermes pets select calma-calabreso
```

Depois, recarregue o app desktop (Ctrl+R) para o pet aparecer na lista.
Remover: `hermes pets remove calma-calabreso`.

## Estados

`idle`, `running-right`, `running-left`, `waving` (balão CALMA!), `jumping`, `failed`, `waiting`, `running`, `review`.
Os estados `failed`, `waiting`, `running` e `review` reaproveitam frames de outras linhas.

## Licença

Sprites: CC BY 4.0 — use, modifique e redistribua citando a fonte.
