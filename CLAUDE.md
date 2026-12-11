# CLAUDE.md

Repositório do README de perfil do GitHub de Douglas Trevizan (`Dougtrevizan/dougtrevizan`). É público: tudo o que entra aqui aparece no perfil.

## Conteúdo
- `README.md`: página do perfil (HTML + Markdown renderizado pelo GitHub).
- `.github/workflows/cobrinha.yml`: gera a animação da cobrinha (`Platane/snk`) a cada 12 horas e publica o SVG no branch `output`.

Não há app, dependências, build nem testes. Para validar uma mudança no README, confira a pré-visualização do GitHub.

## Regras
- Escreva textos, commits e PRs em português (pt-BR).
- Não edite o branch `output` à mão: ele é gerado pelo workflow e sobrescrito a cada execução.
- Não coloque segredos, tokens ou dados pessoais no repositório. O workflow usa apenas o `GITHUB_TOKEN` automático.
- Mantenha o bloco `permissions` do workflow com o mínimo necessário (`contents: write`).
- Faça mudanças por PR, para o Douglas revisar antes do merge.
