# Peregrino Sync Studio — canal de atualizações

Este repositório existe para hospedar **um arquivo**: `update.json`.

O Peregrino Sync Studio consulta esse arquivo quando o cliente clica em
*Ajuda ▸ Verificar atualizações…*. É a única coisa que o programa baixa da
internet por conta própria.

## Por que um repositório público serve

O conteúdo é assinado com a chave privada do fornecedor (Ed25519). O programa
confere a assinatura antes de acreditar em qualquer coisa que leia aqui.

Ou seja: **este servidor não precisa ser confiável.** Quem tiver acesso de
escrita a este repositório, ou ao caminho entre ele e o cliente, não consegue
anunciar uma versão falsa — a assinatura não fecha e o programa recusa o aviso
com "O manifesto de atualização não possui assinatura válida".

O que este repositório precisa ser é **estável**. Se ele sair do ar, o cliente
vê uma falha de conexão e continua trabalhando normalmente; nada quebra.

Não há segredo nenhum aqui: só um número de versão, um endereço de download e
um hash. A chave privada nunca sai da Central de Licenças.

## O formato

```json
{
  "manifest": {
    "version": "3.7.6",
    "download_url": "https://github.com/<usuário>/peregrino-atualizacoes/releases/download/v3.7.6/PeregrinoSyncStudio_3.7.6_Instalador.exe",
    "sha256": "..."
  },
  "signature": "assinatura Ed25519 em base64url"
}
```

A assinatura cobre `b"gsync-update/v1/" + json_canônico(manifest)`.

## Como publicar uma versão nova

Não edite `update.json` à mão. A assinatura só fecha se o JSON for gerado pela
ferramenta, que também recusa assinar com a chave errada e confere o próprio
resultado antes de terminar:

```
"<versão>\standalone\app\runtime\python\python.exe" -B ^
    "<versão>\FERRAMENTAS_PROPRIETARIO\publicar_atualizacao.py" ^
    --version 3.7.7 ^
    --instalador "<versão>\PeregrinoSyncStudio_3.7.7_Instalador.exe" ^
    --download-url "https://github.com/<usuário>/peregrino-atualizacoes/releases/download/v3.7.7/PeregrinoSyncStudio_3.7.7_Instalador.exe" ^
    --private-key "<Central de Licenças>\...PRIVATE_KEY....pem" ^
    --saida "update.json"
```

Depois:

1. Suba o instalador como **Release** (`v3.7.7`). Arquivo de repositório tem
   limite de 100 MB; anexo de release aceita até 2 GB, e o instalador passa
   bem dos 100 MB.
2. Faça commit do `update.json` novo na branch `main`.

O endereço que o programa consulta é sempre o mesmo:

```
https://raw.githubusercontent.com/<usuário>/peregrino-atualizacoes/main/update.json
```

## Não mude o nome deste repositório

O endereço acima fica **gravado dentro de cada cópia instalada**, em
`gsync/security/public_key.py`. Renomear o repositório, trocar de conta ou
mudar a branch padrão deixa toda instalação já entregue consultando um endereço
que não existe mais — e não há como corrigir remotamente, porque a única coisa
que o programa sabe buscar é justamente este endereço.
