# Seed de demonstração (do zero)

Popula a API com dados mock (usuários, motoristas, veículos, passageiros, transfers, OS e pontos de coleta) pela própria API.

## Pré-requisitos

- API no ar: local com `docker compose up -d postgres app front` (`http://localhost:9090`) ou a EC2 já provisionada.
- `bash`, `curl` e `jq` no PATH (no Windows, use o Git Bash).

## Rodar

```bash
AJT_URL=http://localhost:9090 AJT_PASS=admin123 bash scripts/seed-demo.sh
```

Na EC2, rode do seu computador:

```bash
AJT_URL=http://<IP da EC2> AJT_PASS=<senha do admin> bash scripts/seed-demo.sh
```

- `AJT_PASS` é a senha do `admin`. Padrão do seed: `admin123`.
- Usuários criados: `gerente.marina`, `atendente.ana`, `atendente.bruno`, `motorista.carlos`, `motorista.paulo` e `motorista.rafael`.
- Senha dos usuários de demo: `AJT_DEMO_PASS` (padrão `demo123456`). Num servidor aberto na internet, defina outra, porque o padrão está no repositório.
- Ao final, o script mostra as linhas `[FAIL]` para cada chamada recusada.

## Atenção

- **Não apaga nada.** Rodar duas vezes no mesmo banco gera `[FAIL]` (username, CNH, placa e documento duplicados).
- No ambiente local, para começar do zero, apague o volume do banco e suba de novo:

```bash
docker compose down -v
docker compose up -d postgres app front
```

Depois rode o seed uma vez.

## Usuário sem dados

O seed não cria um usuário "vazio". Para testar com uma conta sem nada ligado a ela, crie um `ATENDENTE` pela tela Usuários (a API exige `nome` e `role`).
