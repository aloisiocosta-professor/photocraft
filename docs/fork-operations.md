# Operação do fork PhotoCraft

Repositório: https://github.com/aloisiocosta-professor/photocraft
Project: https://github.com/users/aloisiocosta-professor/projects/8
Upstream: https://github.com/storytold/photocraft

## Fluxo

Branches de trabalho abrem PRs para develop. Mudanças revisadas seguem em PR de develop para main.
O Project recebe issues e PRs automaticamente, inclui sub-issues e mantém os estados de conclusão.
Execuções de Actions, deployments e releases são links nas issues, pois não são itens nativos do Project.
Não sincronize upstream com force push: use uma branch de sincronização e revise o diff.

## Workflows herdados

| Workflows | Situação no fork |
| --- | --- |
| CI, Documentation, Packaging lint | Runners públicos no fork; mantêm testes e validações herdados. PRs para develop são verificados; push direto mantém o gatilho original de main. |
| ast-grep, House rules, Nix, FreeBSD, Windows ARM64 | Disponíveis; dependem dos workflows reutilizáveis públicos de craft-common-actions. |
| Windows Gate | Reutilizável, chamado pelo CI; não é execução avulsa. |
| Nightly macOS build, Perf (nightly), Cache prune | Disponíveis; benchmarks dependem da classe de máquina e caches têm retenção própria. |
| Docker web image | Preservado para upstream: exige DOCKERHUB_USERNAME e DOCKERHUB_TOKEN para dhi.io. |
| SonarCloud | Desligado no fork até configurar conta/token próprios e FORK_SONARCLOUD_ENABLED=true. |
| Release, nightly, nightly-dispatch, nightly-sign, Notify Services | Restringidos ao upstream; certificados, branch de assinatura e serviços oficiais não são herdados. |

Os 19 arquivos originais permanecem. Não há alegação de que todos executaram com sucesso.

## Workflows do fork

- **Fork native build**: execução manual, compila desktop e CLI em Linux, Windows e macOS; artefatos sem assinatura de distribuição.
- **Fork web and Docker**: execução manual, compila e empacota WebAssembly com o script oficial, testa HTTP num contêiner sem privilégios, com filesystem somente leitura e sem autenticação Docker. Preserva o Dockerfile oficial. O teste HTTP não valida interações do editor no navegador.
- **Fork pipeline reports**: ao terminar um pipeline, gera resumo; falhas são comentadas na issue #6, já acompanhada pelo Project. Não executa código nem lê artefatos do produtor.

As novas chamadas reutilizáveis estão fixadas em 8c4fa4d6e66ce3f9871fd8d7cc89ca0ce692deb5. Revise atualizações em PRs.
A imagem nginxinc/nginx-unprivileged:stable-alpine usa tag móvel; registre o digest resolvido no log do build antes de promover uma imagem.

## Pages e releases

Pages exige fonte GitHub Actions nas configurações. O build e o teste Docker estão preparados, mas o job de publicação permanece pendente na issue #3: a política de trust closure herdada proíbe vincular diretamente um ambiente de implantação em workflows deste repositório. A implantação precisa de uma solução revisada compatível com essa política; nenhum teste foi removido ou enfraquecido.
Até a primeira implantação, não existe URL de aplicação validada.

Fork native build disponibiliza binários como artefatos de Actions, não como release publicada nem instalador assinado.
Uma release do fork deve usar versão própria (por exemplo, sufixo -fork.1), conter checksums e referência do commit, preservar licenças e ser revisada antes da publicação. A publicação versionada permanece na issue #4.

## Evidências

- Actions, jobs e logs: https://github.com/aloisiocosta-professor/photocraft/actions
- Releases: https://github.com/aloisiocosta-professor/photocraft/releases
- Falhas de pipeline: https://github.com/aloisiocosta-professor/photocraft/issues/6
- Infraestrutura: https://github.com/aloisiocosta-professor/photocraft/issues/1

Logs de Actions seguem a retenção configurada no repositório; logs Docker duram 7 dias. Não inclua secrets nos logs.
Os checks exigidos nas proteções devem ser selecionados após a primeira execução real, pelos nomes que o GitHub registrar.
