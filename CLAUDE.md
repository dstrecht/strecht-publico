# strecht-publico

Repositório público com as páginas `index.html`, `privacidade.html` e `termos.html` do GitHub Pages
(https://dstrecht.github.io/strecht-publico/) e a pasta `ig/` com a mídia temporária dos posts do Instagram
@strecht.simulados. Substitui o antigo `strecht-midia` (decisão de 07/12/2026: o histórico dele guardava Reels e
capas com selo de certificadora). Nenhum conteúdo dos simulados fica aqui.

## Como é alimentado

- O robô do Instagram do `StrechtSimulados` (`engajamento_udemy/redes/instagram.py`) copia a mídia para
  `D:\Projetos\strecht-publico\ig` (`INSTAGRAM_MIDIA_PASTA` no `.env` de lá), faz commit "mídia: <arquivo>" e push.
  Mantém só os 30 arquivos mais recentes na pasta.
- O Instagram baixa a mídia pela URL raw `https://raw.githubusercontent.com/dstrecht/strecht-publico/main/ig/<arquivo>`
  (`INSTAGRAM_MIDIA_BASE_URL`), então o arquivo precisa estar na `main` do GitHub antes da publicação.
- `privacidade.html` e `termos.html` são as URLs de privacidade e termos cadastradas nos apps da Meta e do TikTok.

## Cuidados

- **Regra de marcas:** nada com selo, logo ou badge de certificadora (nem nas páginas, nem em `ig/`). O robô só deve
  publicar mídia sem selo.
- **Não renomear o repositório nem mudar a branch `main`**: quebra a URL raw usada pelo robô e as URLs do Pages
  cadastradas nos apps (o Pages não redireciona).
- Não apagar arquivo de `ig/` que esteja sendo publicado (o Instagram baixa pela URL na hora de publicar).
- Antes de commit manual, `git pull`: o robô empurra direto na `main`.
- Público: nada privado aqui. Sem build, dependências ou testes.

## Verificação

Depois de mexer nas páginas (as 3 existem e todo link local resolve; rc=0 = ok):

```bash
python -I -c "import re,pathlib,sys;b=pathlib.Path('.');ruins=[(p,u) for p in ('index.html','privacidade.html','termos.html') for u in re.findall(r'(?:href|src)=\"([^\"#?]+)',(b/p).read_text(encoding='utf-8')) if not re.match(r'(https?:|mailto:|tel:|data:|//)',u) and not (b/u.lstrip('/')).exists()];print('ok' if not ruins else ruins);sys.exit(bool(ruins))"
```

Regra de marcas (sem selo de certificadora) não tem checagem automática: conferir a imagem antes de publicar.
