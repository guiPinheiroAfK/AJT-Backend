# Documentação do AJT-Backend

Esta pasta é o registro permanente das decisões de arquitetura, código e infraestrutura
do projeto. A ideia é simples: quando alguém (você daqui a 6 meses, ou outra pessoa do
time) olhar pra um trecho de código e perguntar "por que isso foi feito assim?", a
resposta está aqui — não precisa adivinhar, nem perguntar, nem quebrar a decisão sem
saber que ela existia.

## Onde estamos

Esta é a branch `documentacao`, uma **branch eterna**: ela nunca é apagada e não segue
o ciclo normal de feature branch (criar → revisar → mergear → apagar). O trabalho de
documentar acontece direto aqui. Periodicamente — hoje o combinado é sempre por volta
do dia 20 de cada mês — o conteúdo acumulado aqui é mergeado na `main`, e a branch
`documentacao` continua viva pra receber as próximas ADRs.

**Situação em 2026-12-01:** as ADRs vão até a 0024. A 0023 registra o deploy da entrega final: a aplicação
inteira numa EC2, montada pelo `deploy/provisionar-ec2.sh` (back-end no systemd, Angular no nginx com fallback
de rotas, Postgres só em localhost e segredos gerados na própria máquina), e o `IpDoCliente`, que lê o IP real
atrás do nginx para o bloqueio de login. A 0024 registra o cadastro público ("Criar conta"): a conta nasce
inativa e só entra depois que um admin libera. O banco está na migration V12, a suíte tem 965 execuções e o
[mapa do código](mapa-do-codigo.md) e o [catálogo de testes](catalogo-de-testes.md) foram conferidos contra o código.

## Como funciona (resumo — o processo completo está na [ADR-0000](adr/0000-processo-de-adr.md))

- Cada decisão relevante vira um arquivo em `docs/adr/`, numerado sequencialmente:
  `0001-titulo-curto.md`, `0002-titulo-curto.md`, e assim por diante.
- A numeração é **imutável**: um número usado nunca é reaproveitado, nunca é
  reordenado. Se uma decisão muda de ideia depois, a ADR antiga não é editada pra
  "sumir" — ela é marcada como **substituída** e uma ADR nova é criada. É o mesmo
  princípio de uma migration do Flyway: uma vez aplicada, não se edita o passado.
- ADRs antigas **não são reescritas**: quando algo posterior as estende, ganham uma seção
  "Atualizações posteriores" (só acrescenta, nunca altera a decisão original).
- Todo ADR segue o mesmo template (contexto, decisão, alternativas consideradas,
  consequências, onde encontrar no código) — ver [ADR-0000](adr/0000-processo-de-adr.md).

## Comece por aqui

- **[Mapa do código](mapa-do-codigo.md):** onde está cada coisa, o que faz cada classe e o checklist para
  adicionar recursos, campos e regras. É o guia para quem vai *trabalhar* no projeto.
- **[Catálogo de testes](catalogo-de-testes.md):** o que cada classe de teste cobre, ligado aos requisitos e aos status HTTP.
- **[Seed de demonstração](seed-demo.md):** como popular o sistema com dados de exemplo, local ou na EC2.
- **ADRs (abaixo):** o *porquê* de cada decisão, com alternativas descartadas e onde o código está.

## Índice de decisões

| ADR | Título | Status |
|---|---|---|
| [0000](adr/0000-processo-de-adr.md) | Processo de ADR desta branch | Aceito |
| [0001](adr/0001-enums-em-vez-de-strings-livres.md) | Enums em vez de strings livres para status e perfil | Aceito |
| [0002](adr/0002-matriz-de-permissoes-por-perfil.md) | Matriz de permissões por perfil (RBAC via Spring Security) | Aceito |
| [0003](adr/0003-criptografia-documento-passageiro.md) | Criptografia do documento do passageiro (AES-256-GCM) | Aceito |
| [0004](adr/0004-seguranca-de-login-e-sessao.md) | Bloqueio de login, invalidação de token e troca de senha obrigatória | Aceito |
| [0005](adr/0005-paginacao-padrao-nas-listagens.md) | Paginação padrão em todas as listagens | Aceito |
| [0006](adr/0006-cache-e-timeout-da-cotacao-de-cambio.md) | Cache e isolamento transacional da cotação de câmbio | Aceito |
| [0007](adr/0007-correcao-do-n-mais-1-nas-paradas.md) | Correção do N+1 nas paradas de OS | Aceito |
| [0008](adr/0008-testcontainers-singleton-e-versao-fixada.md) | Testcontainers: container singleton e versão fixada (deploy/CI) | Aceito |
| [0009](adr/0009-infra-perfis-container-e-rede.md) | Infra: perfis dev/prod, container sem root, Postgres restrito (deploy) | Aceito |
| [0010](adr/0010-passageiros-no-transfer-e-os-como-relacionamento.md) | Passageiros no transfer (N:N) e OS como relacionamento (N:1) | Aceito |
| [0011](adr/0011-auditoria-de-escritas.md) | Auditoria das operações de escrita (transfers e OS) | Aceito |
| [0012](adr/0012-documentacao-da-api-com-openapi.md) | Documentação da API com OpenAPI / Swagger anotado | Aceito |
| [0013](adr/0013-organizacao-do-codigo-e-tamanho-das-classes.md) | Organização em camadas e regras de tamanho de classe | Aceito |
| [0014](adr/0014-estrategia-de-testes-e-demonstracao.md) | Estratégia de testes em três níveis e artefatos de demonstração | Aceito |
| [0015](adr/0015-csrf-desligado-em-api-stateless.md) | CSRF desligado na API stateless com token Bearer | Aceito |
| [0016](adr/0016-controle-de-concorrencia-otimista.md) | Controle de concorrência otimista nos cadastros (versão e 409) | Aceito |
| [0017](adr/0017-filtros-de-busca-com-specifications.md) | Filtros das listagens com Specifications e `%`/`_` tratados como texto | Aceito |
| [0018](adr/0018-acesso-do-motorista-as-proprias-os.md) | Motorista vê só as próprias OS (vínculo usuário-motorista e `/minhas`) | Aceito |
| [0019](adr/0019-painel-de-resumo-e-visibilidade-do-faturamento.md) | Painel de resumo do dia e faturamento visível só para quem gerencia | Aceito |
| [0020](adr/0020-relatorio-pdf-da-ordem-de-servico.md) | Relatório em PDF da ordem de serviço | Aceito |
| [0021](adr/0021-estrategia-de-testes-v2-slices-e-bdd.md) | Estratégia de testes v2: slice por camada, nomes `deve…_quando…` e given/when/then | Aceito |
| [0022](adr/0022-scripts-de-verificacao-em-scripts.md) | Scripts de verificação da API organizados em `scripts/` | Aceito |
| [0023](adr/0023-deploy-na-ec2-sem-docker.md) | Deploy na AWS EC2 sem Docker, com script de provisionamento | Aceito |
| [0024](adr/0024-cadastro-publico-com-liberacao-pelo-admin.md) | Cadastro público de usuários com liberação pelo administrador | Aceito |

## Para quem está estudando o projeto agora

Ordem de leitura sugerida:

1. **[Mapa do código](mapa-do-codigo.md)** — visão geral, fluxo de uma requisição e "onde está X?".
2. [ADR-0013](adr/0013-organizacao-do-codigo-e-tamanho-das-classes.md) — como o código é organizado e por quê.
3. [ADR-0001](adr/0001-enums-em-vez-de-strings-livres.md), [ADR-0010](adr/0010-passageiros-no-transfer-e-os-como-relacionamento.md)
   e [ADR-0002](adr/0002-matriz-de-permissoes-por-perfil.md) — modelo de dados e quem pode fazer o quê.
4. [ADR-0004](adr/0004-seguranca-de-login-e-sessao.md), [ADR-0015](adr/0015-csrf-desligado-em-api-stateless.md)
   e [ADR-0003](adr/0003-criptografia-documento-passageiro.md) — login, sessão, tokens, CSRF e o campo cifrado.
   Depois a [ADR-0024](adr/0024-cadastro-publico-com-liberacao-pelo-admin.md), sobre o cadastro público.
5. [ADR-0005](adr/0005-paginacao-padrao-nas-listagens.md), [ADR-0006](adr/0006-cache-e-timeout-da-cotacao-de-cambio.md)
   e [ADR-0007](adr/0007-correcao-do-n-mais-1-nas-paradas.md) — decisões de performance.
6. [ADR-0011](adr/0011-auditoria-de-escritas.md) e [ADR-0012](adr/0012-documentacao-da-api-com-openapi.md)
   — rastreabilidade e documentação da API.
7. [ADR-0016](adr/0016-controle-de-concorrencia-otimista.md), [ADR-0017](adr/0017-filtros-de-busca-com-specifications.md),
   [ADR-0018](adr/0018-acesso-do-motorista-as-proprias-os.md), [ADR-0019](adr/0019-painel-de-resumo-e-visibilidade-do-faturamento.md)
   e [ADR-0020](adr/0020-relatorio-pdf-da-ordem-de-servico.md) — edição simultânea, filtros, HU07, painel e PDF.
8. [ADR-0014](adr/0014-estrategia-de-testes-e-demonstracao.md), [ADR-0021](adr/0021-estrategia-de-testes-v2-slices-e-bdd.md),
   [ADR-0022](adr/0022-scripts-de-verificacao-em-scripts.md), [ADR-0008](adr/0008-testcontainers-singleton-e-versao-fixada.md)
   e [ADR-0009](adr/0009-infra-perfis-container-e-rede.md) — como o projeto é testado e demonstrado.
9. [ADR-0023](adr/0023-deploy-na-ec2-sem-docker.md) — como a aplicação vai para a AWS (script, systemd, nginx e
   Security Group).

Cada ADR tem uma seção **"Onde encontrar no código"** com os arquivos exatos — não é só teoria, é o mapa de
onde cavar.
