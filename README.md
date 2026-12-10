# Oppus Licenses

Repositório **público** do Oppus ERP, lido pelos Oppus instalados sem login:

- **Releases**: o instalador de cada versão (`OppusERP-<versão>-instalador.exe`) e o `atualizacao.json` assinado.
  O Oppus procura `releases/latest/download/atualizacao.json` ao entrar e a cada 6 horas.
- **`licencas/`**: a licença de cada instalação, assinada. O nome do arquivo é um resumo do código da instalação e o
  CNPJ vai resumido: nada aqui identifica um cliente.

Tudo é assinado com a chave privada do Oppus (Ed25519), que **nunca** fica aqui: alterar um arquivo invalida a
assinatura, e o Oppus ignora. As licenças são emitidas com `publicar_atualizacao renovar-licencas` (repositório do
Oppus ERP) e publicadas com um commit neste repositório.
