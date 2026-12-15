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
