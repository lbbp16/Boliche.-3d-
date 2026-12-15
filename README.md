# 🎳 Boliche 3D

Jogo de boliche 3D no navegador, com modo **Solo** e **PvP online** por sala com código (PeerJS).

## Como jogar

- **Mirar:** arraste o dedo na tela para os lados. O pontilhado preto mostra o caminho da bola.
- **Mover a bola:** arraste na parte de baixo da tela. A bola começa em um lugar diferente a cada jogada.
- **Força:** use a barra vertical no canto direito.
- **Lançar:** toque em **LANÇAR**.
- São 10 rodadas, com strikes e spares valendo bônus, como no boliche de verdade.

## Modo PvP

1. Um jogador toca em **Criar sala** e recebe um código de 5 letras.
2. O amigo abre o mesmo link, digita o código e toca em **Entrar na sala**.
3. Os dois jogam alternados e vence quem tiver mais pontos no fim.

O multiplayer usa o servidor público do PeerJS (`0.peerjs.com`), gratuito e às vezes instável. Se não conectar, tente de novo ou troque de rede (alguns Wi-Fi bloqueiam conexões P2P).

## Como publicar no GitHub Pages

1. Crie um repositório no GitHub (ex.: `boliche-3d`).
2. Envie `index.html` e `README.md` (**Add file → Upload files**).
3. Vá em **Settings → Pages**.
4. Escolha **Deploy from a branch**, branch `main`, pasta `/ (root)`, e salve.
5. Em 1 a 2 minutos o jogo fica em `https://SEU-USUARIO.github.io/boliche-3d/`.
