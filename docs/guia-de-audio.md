# Guia de áudio — Hyrule Sonoro

## Como o projeto inclui os sons
O código NVGT usa `#pragma asset assets`, que inclui recursivamente a pasta `assets/` no pacote de distribuição. Mantenha os nomes dos arquivos e as subpastas abaixo.

- `assets/sfx/`: efeitos do mundo, itens, baús e interface.
- `assets/voices/`: vocalizações e reações de Link.
- `assets/ocarina/`: notas e sequências tocadas na ocarina.
- `assets/music/`: trilhas de fundo originais ou devidamente licenciadas.

O código verifica se cada WAV existe antes de tocar. Assim, a ausência de um arquivo não impede o jogo de iniciar.

## Mapeamento inicial de eventos

| Evento do jogo | Arquivo esperado |
|---|---|
| Link atacar | `assets/voices/OOT_YoungLink_Attack1.wav` |
| Abrir baú grande | `assets/sfx/world/OOT_Chest_Big.wav` |
| Encontrar segredo / recompensa | `assets/sfx/world/OOT_Secret.wav` |
| Passo de exploração (temporário) | `assets/sfx/steps/OOT_Steps_Grass1.wav` |
| Nota D curta | `assets/ocarina/OOT_Notes_Ocarina_D_short.wav` |
| Nota F curta | `assets/ocarina/OOT_Notes_Ocarina_F_short.wav` |
| Nota A curta | `assets/ocarina/OOT_Notes_Ocarina_A_short.wav` |
| Nota B curta | `assets/ocarina/OOT_Notes_Ocarina_B_short.wav` |
| Nota D2 curta | `assets/ocarina/OOT_Notes_Ocarina_D2_short.wav` |

## Coleções catalogadas na biblioteca Zelda Sounds

A página de Ocarina of Time disponibiliza coleções separadas para Link criança, Link adulto, sons diversos de Link, armas e itens, fanfarras, passos, instrumentos/notas, vozes, sons da natureza e outros efeitos. A lista de instrumentos contém 110 WAVs; as notas de ocarina são organizadas em durações curta, média, longa e loopável.

Página de referência: https://noproblo.dayjo.org/zeldasounds/oot/

## Organização sugerida para catalogar os ZIPs

- `OOT_YoungLink.zip` → `assets/voices/` (vocalizações de Link criança; separar efeitos vocais de ações quando catalogar).
- `OOT_AdultLink.zip` → `assets/voices/adult/`.
- `OOT_MiscLink.zip` → `assets/sfx/link/`.
- `OOT_WeaponsItems.zip` e `OOT_Fanfare.zip` → `assets/sfx/items/`.
- `OOT_Steps.zip` → `assets/sfx/steps/`.
- `OOT_Notes.zip` → `assets/ocarina/`.
- `OOT_Voices.zip` → `assets/voices/npcs/`.
- `OOT_NatureSounds.zip` e `OOT_OtherSounds.zip` → `assets/sfx/world/`.

**Atenção aos direitos:** a própria FAQ da biblioteca descreve o uso como uma área legal cinzenta. O responsável diz que incentiva projetos criativos e não comerciais de fãs, mas pede que não se republique a coleção no próprio site sem contato prévio. Por isso, não vou copiar automaticamente os ZIPs para este repositório público nem incluí-los no APK distribuível sem autorização. Podemos manter o código pronto e testar com arquivos que você tenha autorização para usar. Veja a [FAQ da biblioteca](https://noproblo.dayjo.org/zeldasounds/zsfaq/).

## Próxima etapa
Adicionar os arquivos autorizados às pastas acima, conferir os nomes reais dentro dos ZIPs e ampliar o mapa de eventos. O primeiro protótipo já tenta tocar os arquivos listados na tabela, mas a pasta de áudio ainda precisa ser preenchida e testada no aparelho.


## Eventos adicionais pedidos para a jogabilidade

Os nomes abaixo são os identificadores publicados pela biblioteca; os arquivos WAV correspondentes devem ser colocados em `assets/` mantendo esses nomes.

| Situação | Arquivo de áudio |
|---|---|
| Cortar grama / arbusto | `OOT_Bush_Cut.wav` |
| Pegar rupia normalmente | `OOT_Get_Rupee.wav` |
| Contagem de rupias na carteira (som repetido rapidamente durante a contagem) | `OOT_Get_Rupee_Change.wav` |
| Finalizar a contagem de rupias | `OOT_Get_Rupee_ChangeDone.wav` |
| Pegar coração | `OOT_Get_Heart.wav` |
| Pegar item pequeno no mundo | `OOT_Get_SmallItem1.wav` |
| Pegar item pequeno que veio de um baú | `OOT_Get_SmallItem2.wav` |
| Abrir baú pequeno | `OOT_Chest_Small.wav` |
| Abrir baú grande | `OOT_Chest_Big.wav` |

### Configuração do som de rupias

Adicionar às configurações do jogo uma preferência com duas opções:
- **Som normal:** reproduz `OOT_Get_Rupee.wav` uma vez ao receber rupias.
- **Som de contagem:** reproduz `OOT_Get_Rupee_Change.wav` durante a atualização rápida da carteira e `OOT_Get_Rupee_ChangeDone.wav` ao terminar a contagem.

O gesto solicitado é deslizar um dedo para cima para alternar essa preferência. O gesto deve alterar a opção selecionada, anunciar qual modo ficou ativo e não mover Link nem acionar outros comandos. A opção escolhida deve permanecer salva entre sessões.

### Regras para recompensas

- Cortar grama e encontrar uma rupia: usar o som de rupia conforme a preferência selecionada.
- Encontrar um coração: tocar o som específico de coração, nunca o de rupia.
- Item pequeno encontrado no cenário: usar `OOT_Get_SmallItem1.wav`.
- Item pequeno recebido ao abrir um baú: usar `OOT_Get_SmallItem2.wav`.
- O som de abertura do baú é independente do som do item que aparece dentro dele.
- Uma recompensa em rupias dentro de um baú deve atualizar a carteira e respeitar a preferência de som de rupias.

**Referência dos nomes e descrições:** https://noproblo.dayjo.org/zeldasounds/oot/
