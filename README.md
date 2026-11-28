# johncoelho.github.io

Raiz do domínio GitHub Pages: guarda o `app-ads.txt` do AdMob (o Google exige o arquivo na raiz do domínio do site do desenvolvedor) e redireciona para o site do jogo em `/naval-battle/`.

## Links do jogo (`.well-known/`)

Verificação dos links de desafio da partida por turnos (`https://johncoelho.github.io/naval-battle/j/?c=CODIGO`, #140 do
repo `naval-battle`). O Android e a Apple só leem `/.well-known/` na raiz do domínio, por isso os arquivos moram aqui e
não no site do jogo:

- `.nojekyll`: sem ele o Jekyll do Pages ignora pastas que começam com ponto e `/.well-known/` dá 404.
- `.well-known/assetlinks.json`: App Links do Android para `aigamesfactory.navalbattleclassic`, com a SHA-256 da chave
  de assinatura do app da Play e a da chave de depuração do repositório (APK `-PqaSign` do QA).
- `.well-known/apple-app-site-association` (sem extensão): Universal Links para `G25AHMZJ7Y.br.com.navalbattle`, só o
  caminho `/naval-battle/j/*`.

Nunca pôr domínio próprio (CNAME) aqui sem migrar os links: o redirecionamento quebra a verificação dos dois sistemas.
