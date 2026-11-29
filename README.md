# OriumsKits

Plugin de kits profissional para **Paper 1.21+** (Java 21) — by **oiVoid**. Cor principal: azul claro `#4FC3F7`.

## Download
O jar é compilado automaticamente pelo GitHub Actions: aba **Actions** → último build → **Artifacts** → `OriumsKits`.
Ao criar uma tag `v1.0.0`, o jar vai direto para **Releases**.

## Compilar manualmente
```
mvn clean package
```
Saída: `target/OriumsKits.jar` → coloque em `/plugins`.

## Comandos
`/kit` (menu), `/kit <nome>`, `/kit ver <nome>`, `/kit lista`
Staff: `criar`, `atualizar`, `deletar`, `icone`, `nome`, `cooldown`, `permissao`, `dar`, `setar`, `tirar`, `resetar`, `reload`

## Permissões
`oriumskits.use` (todos) · `oriumskits.admin` · `oriumskits.bypass` · `oriumskits.kit.*` · `oriumskits.kit.<nome>`

`/kit setar <jogador> <kit> [tempo]` libera o kit sem permissão; `/kit tirar` remove.
