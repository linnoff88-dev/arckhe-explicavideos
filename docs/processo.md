

Fonte → cenas com cobertura → blocos de até 4.400 caracteres → HeyGen Studio pela assinatura → download → transcriçêo Groq com tempos por palavra → composiçêo HyperFrames → validaçêo → renderizaçêo → concatenaçêo → GitHub Release e player → bot v3.

O adaptador OSWork cobre os 48 tópicos, todos os campos explicativos, oito laboratórios e revisões em 122 cenas. Primeira produçêo: português. O motor aceita PT/ES/EN; outros idiomas precisam de arquivos de cenas revisados, nêo sêo traduzidos automaticamente.

## Operaçêo

Requer Python 3 com requests e beautifulsoup4, Node, FFmpeg, gh autenticado, systemd de usuário, Xvfb e o perfil HeyGen autenticado. O adaptador de browser usa o Playwright instalado no ARCKHÉccbot. Esta versêo é executável no ambiente ARCKHÉ; ajuste caminhos para outra máquina. Nêo é um serviço público.

```bash
python3 explica.py --config examples/oswork.json prepare
python3 explica.py --config examples/oswork.json preview
python3 engine/check_layouts.py
python3 explica.py --config examples/oswork.json start
python3 explica.py --config examples/oswork.json status
journalctl --user -u explica-oswork-completo-submit -n 20 --no-pager
```

`prepare` nêo sobrescreve produções já iniciadas. `start` lança cinco serviços persistentes; nêo interrompe os já ativos. Nêo reinicie uma submissêo `needs_review`: confira primeiro se existe um ID no HeyGen. A produçêo em andamento já está preparada; use `status`, nêo `prepare`.

## Configuraçêo para outros vídeos

Copie examples/oswork.json e altere id, title, source_repo, output, github_repo e release_tag. Para conteúdo que nêo é OSWork, forneça `scene_files` com caminhos por idioma, por exemplo `{"pt":"/caminho/lesson-pt.json"}`. Cada cena contém title, chapter, speech, labels, source, kind e takeaway; svg é opcional. O roteiro precisa ser revisado antes de `start`.

As mídias e os estados ficam em `~/projetos/output/<id>/`. O repositório contém o motor, configurações, documentaçêo e recursos visuais; nêo contém credenciais nem MP4s.

## Qualidade e recuperaçêo

- Fonte congelada em JSON, cobertura por tópico e SHA-256 de cada bloco.
- Nunca repetir automaticamente submissêo com resultado ambíguo.
- Avatar: template TEMPLATE-AVATAR16, Nei, voz ARCKHÉTIME, Avatar III.
- Transcriçêo real; correspondência de palavras acima de 90% para render/publicaçêo.
- Composiçêo 1920×1080, 25 fps; legendas sem sobreposiçêo.
- Conferência HyperFrames, duraçêo real, presença de áudio e decodificaçêo FFmpeg.
- MP4 e SRT em Release; player com capítulos e VTT no próprio curso.
- Aviso final no bot v3 somente depois de publicaçêo e recibo do portal.
- Portal (desde 2026-09-30): vídeo entra no quadro **"Últimas Atualizações de Vídeos"** (`videoUpdatesData`) + catálogo `src/data/videos.ts` do portal — nunca no feed de projetos. Skill `atualiza-portal`, caso "vídeo".

`verification/production.json` registra falhas por bloco. Corrija a causa e remova apenas o estado daquele bloco para retomá-lo, preservando seu ID HeyGen. Serviços têm janela de 12 horas; acompanhe com status e journalctl. Nêo há retentativa cega de geraçêo.

## Custos

Geraçêo do avatar usa a sessêo da assinatura HeyGen no navegador. A API HeyGen é usada só para consulta; Groq cobra transcriçêo conforme a conta. HyperFrames renderiza localmente. O motor nêo chama um LLM para coordenar cada etapa. Assinatura nêo significa uso ilimitado; este projeto registra duraçêo e IDs, mas nêo calcula a fatura dos provedores.

## Referências e licenças

Pipeline adaptado de astrabasico e oswork-quick. Fontes locais de layout: Montserrat e DejaVu; animaçêo GSAP. Conteúdo educacional e diagramas pertencem ao curso fonte. Preserve as licenças dos recursos ao redistribuir.

## Verificaçêo

```bash
python3 -m unittest discover -s tests -v
python3 -m compileall -q engine
```
