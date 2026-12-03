# Zed — fork do Alan

Versão pessoal do Zed, para uso próprio. Desenvolvemos features sem pressão e
trazemos atualizações do oficial quando fizer sentido. Não é para PR no upstream
(se algo ficar bom, a gente reavalia — o CONTRIBUTING exige discussion antes).

## Branches

| Branch | Papel |
| --- | --- |
| `alan` | Nosso tronco. Baseado numa versão **estável** oficial + nossas features. É o que se usa no dia a dia. |
| `feat/<nome>` | Uma feature em andamento. Sai de `alan`, volta para `alan` por merge quando estiver usável. |
| `main` | Espelho do `upstream/main`. Nunca recebe commit nosso. |

Remotes: `origin` = github.com/ahpqmiranda/zed, `upstream` = zed-industries/zed.

## Rotina

```sh
# Iterar numa feature (build debug, abre uma janela nova do Zed)
# Use script/alan/cargo no lugar de cargo: ele define CC=clang CXX=clang++
# (o GCC 11 do Pop 22.04 não compila o webrtc-sys)
script/alan/cargo run

# Só checar se compila (bem mais rápido que build completo)
script/alan/cargo check -p <crate>

# Instalar a versão do fork para usar no dia a dia, ao lado do oficial
script/alan/install        # -> comando `zed-alan`, menu "Zed (Alan)"

# Ver/atualizar para uma estável nova do oficial
script/alan/sync-upstream
script/alan/sync-upstream v1.31.0
```

O Zed oficial (`zed`) continua instalado como rede de segurança: se a nossa
versão quebrar, o trabalho não para. As configurações são compartilhadas
(`~/.config/zed/settings.json`); o banco de estado (abas, histórico) é separado.

## Features em andamento / planejadas

- [ ] **Painel Services** (estilo JetBrains): Docker Compose → containers/imagens/redes/volumes,
      com Dashboard, Console (logs ao vivo) e Restart/Stop/Down. Depois: remotes
      (PRs/MRs e CI do GitHub/GitLab) e Kubernetes.
      - Toda feature nova entra atrás de uma configuração (`"enabled": true`) para
        poder desligar sem recompilar.

      - Requisito de uso real (lazydocker, 12-03): logs legíveis. JSON formatado/recolhível,
        cores ANSI renderizadas, quebra de linha liga/desliga, filtro por texto, e
        contêineres sem compose (ex.: MCPs) agrupados à parte com o nome da imagem.
- [ ] **Painel Remotes**: listar/adicionar/renomear/remover remotes do repo, com GitHub e
      GitLab (MRs/PRs e pipelines). Base existente: `create_remote`/`remove_remote` em
      `crates/git/src/repository.rs`; só a criação tem interface (`git_ui/src/branch_picker.rs`).
- [ ] **MCP que controla a interface**: o Zed expor um servidor MCP (há a base em
      `crates/context_server/src/listener.rs`) com ferramentas que acionam os painéis
      (abrir, listar, reiniciar serviço...). Ações destrutivas pedem confirmação.
      Regra de projeto: cada ação de painel nasce como uma `Action` do GPUI, para o
      botão e o MCP usarem o mesmo caminho.

## Aprendendo Rust por este código

O Alan está usando o fork também para aprender Rust num projeto grande. Ao
trabalhar aqui (inclusive agentes): explicar o porquê das construções da
linguagem quando aparecerem pela primeira vez, preferir passos pequenos que
compilam, e deixar partes pequenas para o Alan escrever.

Mapa para começar a ler:

- `crates/zed/src/main.rs` — ponto de entrada (chama o `init` de cada crate).
- `crates/zed/src/zed.rs` — onde os painéis são carregados no workspace (`OutlinePanel::load`, `GitPanel::load`...).
- `crates/gpui` — o framework de UI próprio do Zed (elementos, `Entity`, `Context`, `cx.notify()`).
- `crates/workspace/src/dock.rs` — o trait `Panel`: o contrato que todo painel lateral implementa.
- `TestPanel` no fim de `crates/workspace/src/dock.rs` — o menor `impl Panel` possível; ler primeiro.
- `crates/debugger_ui/src/debugger_panel.rs` (~2k linhas) — o painel real mais enxuto; o `git_panel` tem ~19k.
- `crates/dev_container/src/docker.rs` — como o Zed já chama o Docker/Podman.
- `crates/terminal_view` — terminal embutível (para o Console dos serviços).

Conceitos de Rust que aparecem logo de cara: ownership e borrowing (`&`, `&mut`),
`Result`/`?` e `anyhow`, traits (`impl Panel for ...`), `async`/`.await` com tasks
do GPUI, e o sistema de crates/workspace do Cargo (`Cargo.toml` na raiz).
