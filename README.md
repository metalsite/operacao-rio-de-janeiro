# HELL DE JANEIRO - SIMULATOR

FPS de ação e sobrevivência urbana jogável no navegador, ambientado numa versão estilizada e comprimida do Rio de Janeiro: Leblon, Ipanema, Copacabana, Botafogo, Flamengo/Aterro, Glória, Catete, Urca, Laranjeiras, Tijuca, Centro e Lapa, com Cristo Redentor, Pão de Açúcar com bondinho, Arcos da Lapa, Escadaria Selarón, Maracanã, Lagoa, túnel, trânsito, pedestres e ciclo de dia/noite.

A missão central é proteger seus pertences — celular, carteira, mochila e dinheiro — de uma facção fictícia. Se um item for roubado, persiga o ladrão e recupere-o antes que ele escape.

## Como jogar

Abra o jogo publicado no GitHub Pages ou sirva esta pasta com qualquer servidor estático e abra `index.html`. Não há instalação nem build: é um único arquivo HTML autocontido (Three.js incorporado).

## Controles

- **WASD** — movimentação; **mouse** — câmera (clique para capturar)
- **Shift** — correr; **Espaço** — pular; **C / Ctrl** — agachar
- **Botão esquerdo** — atacar/atirar; **R** — recarregar
- **1–8 ou roda do mouse** — trocar de arma (faca, bastão, taco, pistola, revólver, espingarda, submetralhadora)
- **F** — lançar a Carteira de Trabalho e Previdência Social (CTPS) explosiva, como uma granada: lançada para longe, não afeta o jogador
- **E** — interagir/recuperar pertence; **M** — mapa; **P / Esc** — pausa
- **Celular:** joystick virtual, arrastar para olhar e botões de fogo, livreto, pulo e interação

## Sistemas

- Inimigos em cinco alturas (1,30 m a 1,85 m), corpos e roupas variados, camisas de times cariocas; cerca de 10% carregam caixa de som oval com batida de funk original sintetizada e áudio posicional
- IA com patrulha, perseguição, cerco, ataque coordenado, fuga e reforços, em grupos de 1 a 15
- 10 missões, do calçadão de Copacabana ao arrastão final no Centro, com 3 dificuldades
- HUD com vida, fôlego, munição, pertences, radar (inimigos em vermelho, policiais em azul, ladrão piscando, objetivo e distância), bússola, objetivo, pontuação e estatísticas
- Policiais ocasionais patrulham a cidade e ajudam contra ladrões; pertences roubados caem no chão onde o ladrão cai e retornam ao passar por cima
- Áudio sintetizado via Web Audio API (sem músicas comerciais): ambiente urbano, praia, trânsito, armas, explosões e caixas de som

## Qualidade gráfica

Na tela inicial dá para escolher **BAIXA** (leve e fluida) ou **NORMAL** (gráficos melhores, sem exigir placa de vídeo dedicada) e ajustar a sensibilidade do mouse. O clima muda durante a partida (sol, neblina, chuva com poças e trovões) junto com o ciclo de dia/noite. Texturas e áudio são procedurais/sintetizados, sem arquivos comerciais; a música de introdução é original e começa no primeiro toque/clique.

## Modo voo, Bolsonaro e aplicativo

O voo é uma recompensa: libera depois de 10 abates somando os do jogador e os do personagem Bolsonaro (**V** alterna o voo; **Espaço** sobe, **Ctrl/C** desce), com contador no HUD; durante o voo inimigos não acertam nem roubam pertences. Um personagem Bolsonaro de terno e faixa presidencial patrulha a cidade atirando nos vilões, e frases conhecidas dele aparecem aleatoriamente em texto. As armas recarregam sozinhas e rápido ao esvaziar o pente.

O jogo é um PWA instalável: no celular, use o botão **INSTALAR APP** na tela inicial (ou "Adicionar à Tela de Início") para jogar em tela cheia e offline. Também há versão APK Android com o jogo embutido.

Textura de pedra do Cristo Redentor recortada de foto de Nico Kaiser (Wikimedia Commons, CC BY 2.0).

## Publicação

Publicado via GitHub Pages a partir da branch `main` (pasta raiz). A geografia é inspirada e comprimida para jogabilidade — não é um mapa real do Google Maps/OpenStreetMap.
