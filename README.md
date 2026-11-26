# The Last Kingdom

<img width="2644" height="1323" alt="image" src="https://github.com/user-attachments/assets/e2c6d3ba-fe7e-4e18-a874-f7d31195c97f" />


Jogo de blocos medieval em mundo aberto. Explora um reino gerado a partir de uma seed, sobrevive aos salteadores da floresta, enfrenta os soldados do rei e conquista os fortes dele, um a um.

Feito de raiz em **C++17 e OpenGL 3.3**, sem motor de jogo: renderizador, geração do mundo, física, combate, interface e gravação são código próprio.

> Este repositório é a montra do projeto. O código-fonte não está público.

---

## O mundo

<img width="2697" height="1265" alt="image" src="https://github.com/user-attachments/assets/9a108fab-a59a-4684-8d43-6b49ef5cab83" />

- **Mundo infinito** gerado por chunks à medida que se anda, a partir de uma seed de texto. A mesma seed dá sempre o mesmo mundo.
- **Biomas** de planície, floresta, pinhal, montanha, pântano e rios.
- **Cavernas** com variantes próprias: musgosas, de cristal e de estalactites.
- **Árvores variadas**: carvalho, pinheiro, castanheiro, ácer, cipreste, mangue, salgueiro e outras, cada uma com a sua madeira.

<!-- PRINT: interior de uma caverna de cristal ou musgosa -->
![Cavernas](prints/cavernas.png)
<img width="2533" height="1266" alt="image" src="https://github.com/user-attachments/assets/1e578398-8122-428d-a6f3-00389a690007" />

## Luz e céu

<img width="2426" height="1293" alt="image" src="https://github.com/user-attachments/assets/8ed40f9a-bf18-45ff-b629-40d3bea70714" />

- **Ciclo dia e noite** completo: o sol atravessa o céu, depois vem a lua e as estrelas, com tons quentes ao amanhecer e ao entardecer.
- **Sombras em tempo real** do sol e da lua, que se alongam ao fim do dia.
- **Raios de sol volumétricos**: o ar iluminado brilha e formam-se feixes entre as árvores e pelas janelas.
- **Nuvens**, tochas, braseiros e fogueiras com luz própria e fogo animado.



## Estruturas do reino

Espalhadas pelo mundo, colocadas pela seed só onde o terreno serve:

- **Acampamentos de salteadores**: tendas à volta de uma fogueira, um baú de saque e o estandarte preto. Limpa o acampamento e os salteadores não voltam.
- **Torres de vigia** nos cumes, com três andares, seteiras e um sino no terraço, guardadas por um escudeiro e um besteiro.
- **Fortes** de pedra lavrada com muralha, ameias, grade de ferro movida por alavanca, caserna e a sala do capitão.
- **Vilas** com rua principal, mercado, igreja e casas de vários estilos, ajustadas ao relevo do terreno.


<img width="2447" height="1280" alt="image" src="https://github.com/user-attachments/assets/7f04305a-eef5-4bfd-acbf-0bb78c743a4c" />


<img width="2434" height="1274" alt="image" src="https://github.com/user-attachments/assets/3f0922f8-e3c2-485a-844a-da4bb1925a82" />

## Combate

<img width="2591" height="1277" alt="image" src="https://github.com/user-attachments/assets/e2d9231e-29d6-4f3c-9d06-e77f2846d489" />

- **Escudos** de madeira, cobre, bronze e ferro, com uma barra de resistência. Levantar o escudo mesmo antes do golpe é um **bloqueio perfeito**, que atordoa o inimigo.
- **Arco e besta** com projéteis com gravidade: o arco carrega, a besta arma-se e dispara mais forte.
- **Mão secundária**: espada numa mão, escudo ou tocha na outra.
- **Inimigos por escalões**, cada um com o seu padrão:
  - **Salteadores** que caçam à noite, com aviso antes de cada ataque e janela de contra-ataque.
  - **Escudeiros**, que só se abrem quando atacam, e **besteiros**, que mantêm a distância.
  - **Cavaleiros a pé** com um golpe pesado que nenhum escudo apara: é preciso sair do caminho.
  - **Cavaleiros montados** que carregam de lança. Derruba-os e o cavalo de guerra fica para ti.
  - **O capitão**, mini-chefe de cada forte, que chama reforços a meio da luta.


<img width="2508" height="1263" alt="image" src="https://github.com/user-attachments/assets/f5654a96-8f21-422e-af74-9a02f0829c69" />

### Conquista

Mata o capitão e o forte passa a ser teu: o estandarte do rei dá lugar ao teu, a guarnição deixa de nascer e o forte torna-se ponto de renascer. Entre fortes do rei circulam **patrulhas a cavalo**.

## Sobrevivência


<img width="2491" height="1280" alt="image" src="https://github.com/user-attachments/assets/f301424b-2488-4eab-92b2-ed9a6486ad9f" />

- **Vida, fome e sede**. Comida crua, cozinhada, fruta, leite e sopas, cada uma com o seu valor.
- **Crafting por estações**: bancada, fogueira, forno de lenha, forja, tear, mesa de pedreiro e caldeirão, cada uma com as suas receitas.
- **Armaduras e ferramentas** de fibra, couro, cobre, bronze e ferro, com durabilidade.
- **Diário de objetivos** com fases de progressão, para guiar o jogador do primeiro pau até ao ferro.
- **Animais**: cavalos e burros que se montam, com sela e barda, a trote ou a galope.
- **Construção** com mobília 3D em várias madeiras, portas, escadas, lajes, baús que abrem e telhados.
- Modo **criativo** para construir à vontade, com voo e catálogo completo.


<img width="2345" height="1274" alt="image" src="https://github.com/user-attachments/assets/8c0c5ec3-59ef-4aa3-8f3a-b9544d9ef2c5" />


<img width="2372" height="1278" alt="image" src="https://github.com/user-attachments/assets/cc378d81-421b-4de2-ab75-52d988433c1d" />

## Por dentro

O que há debaixo do capô, sem motor de jogo:

- **Renderizador próprio em OpenGL 3.3**: sombras do sol e da lua, luz volumétrica, água, céu, e modelos 3D guardados na GPU por chunk. Numa vila, esta última mudança levou o jogo de cerca de 20 para cerca de 190 FPS.
- **Geração em várias threads**: terreno e malhas geram-se fora da thread principal, para andar sem soluços.
- **Texturas geradas por código**: blocos, mobília, armas, personagens e animais saem de geradores próprios, com uma direção de arte coerente.
- **Gravação robusta**: autosave, escrita atómica, backups automáticos, deteção de corrupção com CRC32 e migração de mundos antigos.
- **Testes automáticos**: 29 suites cobrem física, combate, inimigos, estruturas, crafting, gravação, luz, texturas e mais.
- **Ferramentas de diagnóstico** integradas: modo de benchmark com tempos de CPU e GPU por passe e capturas de ecrã automáticas.


## Controlos

| Tecla / Rato | Ação |
|---|---|
| W A S D | Mover |
| Rato | Olhar |
| Espaço | Saltar |
| Ctrl | Correr (a cavalo: galopar) |
| Shift | Agachar (a cavalo: desmontar) |
| Botão esquerdo | Atacar, partir bloco |
| Botão direito | Usar, colocar, levantar escudo, carregar arco |
| 1 a 0 ou roda do rato | Hotbar |
| F | Trocar com a mão secundária |
| E | Inventário |
| J | Diário |
| F5 ou V | Câmara 1ª / 3ª pessoa |
| Esc | Pausa |

## Estado

Em desenvolvimento ativo. Próximos passos: aldeões nas vilas, mais conteúdo para o reino e afinação do desempenho.

---

© 2026 MartimRibeir0. Todos os direitos reservados.
