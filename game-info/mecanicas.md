# Mecânicas de Hyrule Sonoro

## Conceito
Aventura tranquila e infantil de exploração livre. Não existem inimigos, mini-chefes, chefes ou masmorras. O objetivo é passear por Hyrule, entrar em locais, conversar, descobrir segredos, visitar lojas e aproveitar o ambiente.

## Exploração e mundo
- Regiões planejadas: Vila Kokiri, Rancho Lon Lon, Floresta e Lago Hylia.
- O jogador pode explorar os cantos e entrar nos locais disponíveis.
- A passagem entre regiões acontece por uma canção de teleporte.
- O mundo tem ciclo de horário: manhã, tarde, noite e madrugada, com anúncios acessíveis discretos.
- Baús, rupias, corações, itens e arbustos fazem parte da exploração, sem combate obrigatório.

## Epona
- Na região do Rancho Lon Lon, tocar a Canção de Epona chama a égua.
- A chegada de Epona é anunciada; Link monta automaticamente após a chamada.
- Enquanto montado, o som de galope acompanha o movimento. Esse áudio deve ser separado da melodia da ocarina e nunca substituir a música.
- Três toques simultâneos/repetidos com dois dedos (ou tecla C) dão uma chibatada e aceleram Epona.
- O medidor de cenouras limita os impulsos e recarrega com o tempo. Ao encher, toca um efeito próprio.
- Quatro toques com quatro dedos (ou tecla V) fazem Link desmontar, com dois efeitos distintos: desmontagem de Epona e aterrissagem de Link.
- Link termina em pé no chão.

## Lojas
- É possível entrar em lojas e comprar itens usando rupias.
- A loja deve anunciar os itens, preços, saldo e resultado da compra.

## Controles e acessibilidade
- Setas ou W/A/S/D: andar.
- Shift: correr a pé.
- E: interagir/entrar/comprar.
- O: tocar uma melodia da ocarina.
- P: tocar a Canção de Epona.
- T: tocar a canção de teleporte.
- C: chibatar Epona quando montado.
- V: desmontar.
- R: alternar o modo de som/contagem das rupias.
- H: ajuda falada.
- Gestos touch pretendidos: deslizar para movimentar; três toques com dois dedos para chibatar; quatro toques com quatro dedos para desmontar.

## Áudio
- Passos: único som contínuo em loop enquanto Link anda a pé.
- Galope: loop separado enquanto Epona se move.
- Canção de Epona: melodia independente; o galope pode continuar audível por cima dela.
- Chibata, recarga de cenoura, montar e desmontar: efeitos pontuais, sem loop.
- Sons de lojas, baús, itens, ambiente e personagens devem tocar uma vez por evento.
- Os arquivos de áudio reais precisam ser fornecidos e colocados nas pastas de assets. Nomes de arquivos citados no código são caminhos esperados, não prova de que os sons já estejam presentes.

## Estado de implementação
O código contém uma primeira estrutura experimental para regiões, teleporte, horário, loja e Epona. Ainda não equivale ao jogo completo: faltam mapas e locais reais, diálogos/personagens, exploração detalhada, inventário completo, integração final dos gestos e os arquivos de áudio. A inicialização no Android também precisa ser testada e o erro SDL 0 precisa ser diagnosticado antes de considerar o APK utilizável.
