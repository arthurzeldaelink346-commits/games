# Hyrule Sonoro

Protótipo de jogo de aventura sonora desenvolvido com NVGT (Nonvisual Gaming Toolkit).

> Estado atual: estrutura inicial de desenvolvimento. Ainda não é o jogo completo e o primeiro APK será considerado válido somente depois de uma compilação bem-sucedida e teste no Android.

## Estrutura

- `game-info/`: história, personagens e mecânicas.
- `src/`: código-fonte NVGT.
- `assets/music/`: músicas licenciadas ou originais.
- `assets/sfx/`: efeitos sonoros.
- `assets/voices/`: falas e diálogos.
- `assets/ocarina/`: sons e melodias da ocarina.
- `docs/`: notas técnicas.
- `.github/workflows/`: automação de compilação.

## Compilar

A automação Android está em fase experimental. Ela prepara as ferramentas Android, constrói o suporte Android do NVGT e tenta gerar o APK. Consulte a aba **Actions** para ver o log real.

## Android 16

Android 16 corresponde à API 36. O fluxo tenta instalar essa plataforma do SDK, mas a compatibilidade final depende da versão do NVGT, do Gradle e das dependências Android usadas na compilação.

## Áudio e direitos

Use somente músicas e efeitos originais, licenciados ou fornecidos com autorização. Nenhuma trilha protegida de Zelda está incluída neste repositório.

## Sobre o NVGT

NVGT significa Nonvisual Gaming Toolkit. É uma engine/toolkit para jogos acessíveis, com scripts em AngelScript e suporte a plataformas como Android. Veja https://www.nvgt.dev/docs/.


## Compilação automática
O workflow `Compilar Hyrule Sonoro para Android` é acionado por alterações no código e pode ser iniciado manualmente na aba Actions.
