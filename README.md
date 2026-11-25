# Explicavideos

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="48" />
  <p><strong>Arckhé AI</strong></p>
</div>


**ê°Å¸â¡Â§ê°Å¸â¡Â· [PortuguêÂªs](README.md) êÂ· ê°Å¸â¡Âºê°Å¸â¡Â¸ [English](README.en.md) êÂ· ê°Å¸â¡Âªê°Å¸â¡Â¸ [EspaêÂ±ol](README.es.md)**

Processo reproduzêÂ­vel para vêÂ­deos explicativos com avatar e voz do Nei, ilustraêÂ§êÂµes, capêÂ­tulos e legendas. Derivado das produêÂ§êÂµes concluêÂ­das do Astra BêÂ¡sico e OSWork Quick.

[Guia de uso](https://linnoff88-dev.github.io/ êÂ· [Fonte OSWork](https://linnoff88-dev.github.io/

## Fluxo real

Fonte ê¢â â cenas com cobertura ê¢â â blocos de atêÂ© 4.400 caracteres ê¢â â HeyGen Studio pela assinatura ê¢â â download ê¢â â transcriêÂ§êÂ£o Groq com tempos por palavra ê¢â â composiêÂ§êÂ£o HyperFrames ê¢â â validaêÂ§êÂ£o ê¢â â renderizaêÂ§êÂ£o ê¢â â concatenaêÂ§êÂ£o ê¢â â GitHub Release e player ê¢â â bot v3.

O adaptador OSWork cobre os 48 têÂ³picos, todos os campos explicativos, oito laboratêÂ³rios e revisêÂµes em 122 cenas. Primeira produêÂ§êÂ£o: portuguêÂªs. O motor aceita PT/ES/EN; outros idiomas precisam de arquivos de cenas revisados, nêÂ£o sêÂ£o traduzidos automaticamente.

## O processo, do inêÂ­cio ao fim

Pelo bot (2.21.11, 22/10/2026): o Nei manda `/explicavideo <assunto, formato, canal>` no ARCKHêccbot e nêÂ£o aprova nada no meio. O comando vale como OK do avatar e da publicaêÂ§êÂ£o daquele pedido (`| portao` faz parar para aprovar depois da ficha e do visual). Ajuda: [HELP.md](HELP.md).

| # | Passo | Comando | Quem |
|---|---|---|---|
| B1 | Entende o pedido (formato, canal, estilo), pesquisa, escreve a **chamada** (`chamada.json`: dor/desejo, nêÂºcleo, mêÂ©todo, gatilho) e o roteiro de 1 bloco, gera as configs e prepara o bloco | fase `ficha`: [prompts/bot-ficha.md](prompts/bot-ficha.md) ê¢â â `engine/v2/checar_chamada.py` ê¢â â `bot/configs.py` ê¢â â `explica.py prepare` | ê°Å¸Â¤â `claude -p` |
| B2 | PortêÂ£o da chamada (reprova abertura sem dor/desejo, mêÂ©todo sem nome, têÂ­tulo de inventêÂ¡rio, CTA "comenta PALAVRA"/"me pede o link") e crêÂ­tico da atenêÂ§êÂ£o `critico_chamada.py` (nota < 7 BARRA, 2.27.11; escape `CRITICO_SEGUE=1`); envia o bloco ao estêÂºdio HeyGen, baixa pela API de leitura, roda o v1 (render + transcriêÂ§êÂ£o) no `explica.slice` | fase `avatar`: `bot/avatar.sh <pasta>` | ê¢Å¡â¢ê¯Â¸Â script |
| B3 | Imagens pelo Codex, visual v2 no tempo da fala, `build_block --strict` | fase `visual`: [prompts/bot-visual.md](prompts/bot-visual.md) + `bot/imagens.py` | ê°Å¸Â¤â `claude -p` |
| B4 | Render de cada formato, som, `qa_viral` (reprova tela vazia, parada e, no 16:9, êÂ¡rea lisa em mais de 40% do vêÂ­deo e tremida de cêÂ¢mera, 2.28.11), publica no(s) canal(is) com o yt-pubx, link no ARCKHêytbot, arquivo no v3, `BOT-FIM.md` no chat | fase `entrega`: `bot/entrega.sh <pasta>` | ê¢Å¡â¢ê¯Â¸Â script |

A pasta do pedido fica em `textos/EV<n>/` (fora do git); a produêÂ§êÂ£o, em `~/projetos/output/<id>/`. VêÂ­deo longo (mais de 1 bloco), EN/ES, portal e têÂ³pico no Telegram continuam pela sessêÂ£o, como abaixo.

Pela sessêÂ£o: fonte ê¢â â roteiro (`examples/<id>.json` + cenas) ê¢â â `explica.py prepare` ê°Å¸Â§Â  ê¢â â envio do avatar no estêÂºdio com o OK do Nei (`APROVADO_HEYGEN`) ê°Å¸Â§Â  ê¢â â download, v1 render e montagem ê¢Å¡â¢ê¯Â¸Â ê¢â â visual v2 e `build_block --strict` ê°Å¸Â§Â  ê¢â â `run_lane.sh` + `assemble_languages.py` ê¢Å¡â¢ê¯Â¸Â ê¢â â som e QA ê¢Å¡â¢ê¯Â¸Â ê¢â â publicaêÂ§êÂ£o ê°Å¸Â§Â . Espera longa do HeyGen: vigia `continua` (`~/projetos/wifi/continua`).

## OperaêÂ§êÂ£o

Requer Python 3 com requests e beautifulsoup4, Node, FFmpeg, gh autenticado, systemd de usuêÂ¡rio, Xvfb e o perfil HeyGen autenticado. O adaptador de browser usa o Playwright instalado no ARCKHêccbot. Esta versêÂ£o êÂ© executêÂ¡vel no ambiente ARCKHê; ajuste caminhos para outra mêÂ¡quina. NêÂ£o êÂ© um serviêÂ§o pêÂºblico.

```bash
python3 explica.py --config examples/oswork.json prepare
python3 explica.py --config examples/oswork.json preview
python3 engine/check_layouts.py
python3 explica.py --config examples/oswork.json start
python3 explica.py --config examples/oswork.json status
journalctl --user -u explica-oswork-completo-submit -n 20 --no-pager
```

`prepare` nêÂ£o sobrescreve produêÂ§êÂµes jêÂ¡ iniciadas. `start` lanêÂ§a cinco serviêÂ§os persistentes; nêÂ£o interrompe os jêÂ¡ ativos. NêÂ£o reinicie uma submissêÂ£o `needs_review`: confira primeiro se existe um ID no HeyGen. A produêÂ§êÂ£o em andamento jêÂ¡ estêÂ¡ preparada; use `status`, nêÂ£o `prepare`.

## Formato v2: animaêÂ§êÂ£o explicativa (2.0.0)

> 2.31.12: **pêÂºblico do crêÂ­tico por canal** (D29, Nei 18/11/2026). `critico_chamada.py` usa `publico` do `pedido.json`; sem ele, a tabela `PUBLICO_CANAL`, com os canais de pêÂºblico êÂºnico do mapa aprovado (lives2, lives4, lives7, lives8, lives11 e lives24); nos outros, a persona padrêÂ£o.
>
> 2.30.11: **crêÂ­tico pergunta `entrega`** (Nei 17/11/2026 sobre o fim-universidade-v2 no ar: "o que falou no vêÂ­deo êÂ© o êÂ³bvioê¢â¬Â¦ voltando atrêÂ¡s, como era feito antes, prova oral"). `paga` sêÂ³ via se o fecho responde ao têÂ­tulo; agora o corpo tem de cumprir a promessa da isca com algo novo, nêÂ£o com o êÂ³bvio nem volta ao mêÂ©todo antigo. Calibrado: o v2 (prova oral/portfêÂ³lio) barra em `entrega` (nota 7), o v3 (6 mudanêÂ§as com tecnologia + a conta) passa com 8, 3/3.

> 2.29.11: **crêÂ­tico da chamada revisto** (D23, Nei 17/11/2026: "pode ser ele o problema"; "isca faz parte do jogo"). Lia a abertura cortada em 45 palavras (no meio da frase) e decidia com 1 leitura (24 de 40 crêÂ­ticas deram exatamente 7). Agora: abertura atêÂ© o fim da frase; 3 leituras em paralelo (`CRITICO_VOTOS`), maioria por pergunta e nota mediana; persona do `publico` do `pedido.json`; perguntas novas `escada` (uma linha que sobe, nêÂ£o sumêÂ¡rio) e `paga` (o fecho responde a provocaêÂ§êÂ£o); a isca nêÂ£o baixa a nota. Calibrado em 3 casos conhecidos: abertura do lives11 (sumêÂ¡rio) e escrita-e-engenharia barradas, a escada do Nei passa com 8.

> 2.28.11: **cêÂ¢mera parada** (Nei 16/11/2026, "zoom in e out rêÂ¡pido parece a tela tremida, na mesma imagem"): no perfil viral a foto fica com escala fixa (ê¢â°Â¤ 1,06) e os `pontos` nêÂ£o mexem mais na cêÂ¢mera; diagrama sem cêÂ¢mera; saêÂ­da de bloco sem pulo de escala; URL do fim sem pulsar. `engine/v2/tremida.py` mede aproximar/afastar rêÂ¡pido (serve para qualquer motor) e o `qa_viral` reprova acima de 4; teto da êÂ¡rea lisa 50% ê¢â â 40%.

> 2.27.11: **portêÂµes que barram** (Nei 13/11/2026, "aplica"; PADRAO-VIRAL, RetenêÂ§êÂ£o item 4). `critico_chamada.py` com nota < 7 sai com erro ("chamada fraca: reescreva com outro gatilho"): a fase ficha para depois de 2 rodadas e `bot/avatar.sh` roda o mesmo crêÂ­tico antes do envio ao estêÂºdio (escape consciente: `CRITICO_SEGUE=1`). `qa_viral` soma o tempo dos quadros com mais de 60% de êÂ¡rea lisa, fora de rosto, mapa e vêÂ­deo cheio (relatêÂ³rio do build, que agora vai pelo `entrega.sh` ou êÂ© achado sozinho): mais de 50% do vêÂ­deo reprova o 16:9 ("êÂ¡rea lisa em X% do vêÂ­deo"); no 9:16 sêÂ³ avisa. Calibragem: ia-no-bolso 39% passa, swarm-ficha 52% reprova.

> 2.25.11: **chamada antes do roteiro** (D20, Nei 12/11/2026: "nêÂ£o adianta estar claro e correto se nêÂ£o chama atenêÂ§êÂ£o, nêÂ£o mexe na dor ou desejo"). A ficha grava `chamada.json` e `engine/v2/checar_chamada.py` reprova, antes do avatar, abertura sem dor/desejo em "vocêÂª" nos primeiros segundos, mêÂ©todo sem nome dito cedo e no fecho, têÂ­tulo com contagem de inventêÂ¡rio ("8 frases") e CTA que pede palavra ou link. Regra êÂºnica: `~/projetos/ARCKHê-design/regras/chamada.md`.

> 2.24.11: `"av"` no shot do perfil viral 16:9 move e redimensiona o avatar a partir daquele shot (`dir`, `mini`, `alto-dir`, `grande`, `meia` e as versêÂµes `-esq`), com a legenda acompanhando. O conteêÂºdo viral fica êÂ  esquerda e no centro, entêÂ£o use as poses da direita (`dir`, `mini`, `alto-dir`) em shot com texto, nêÂºmero ou grêÂ¡fico; `grande`/`meia`/`-esq` sêÂ³ em shot sem texto. Primeiro uso: "2027: o ano da transformaêÂ§êÂ£o" (27/10/2026).
> 2.23.11: `"sem_avatar": true` na config v2 (perfil viral) gera a versêÂ£o sem avatar com a mesma voz: a imagem do avatar some e a legenda ocupa a largura toda; com `"pip_cena": 1` a cena usa o quadro inteiro desde o inêÂ­cio. O build reprova shot `rosto` nessa versêÂ£o. `bot/entrega.sh` lêÂª `variante` do pedido para a legenda do v3. Primeiro uso: Kimi K3.1 9:16 com e sem avatar (23/10/2026).

> 2.11.9: `qa_viral` sêÂ³ reprova tela de uma cor sêÂ³ (> 90% lisa) ou parada; êÂ¡rea lisa de 40% vira aviso com a folha dos momentos marcados (`sheet-marcados-*.jpg`) e grava `<video>.qa.json`, que o bot usa para mandar o vêÂ­deo com ê°Å¸âÂ´ REPROVADO e o motivo. No 9:16, o painel do `ranking` acompanha o nêÂºmero de linhas (15/10/2026).

> 2.10.9: perfil viral ganha a peêÂ§a `colunas` (sêÂ©rie no tempo com destaques), o carimbo ao lado (`x`) para nêÂ£o cobrir grêÂ¡ficos e a base de mapa `brasil-uf` (27 estados). Primeiro uso: queimadas e Itaipu refeitos com avatar reaproveitado (15/10/2026).

> 2.9.9: **formatos** ê¢â¬â 16:9 viral (`"profile_visual": "viral"`), 16:9 aula (padrêÂ£o v2), 9:16 simples (`"aspect": "9:16"`) e 9:16 reel (`"reel_profile"`), com quadros de exemplo e quando usar cada um: [guia, seêÂ§êÂ£o Formatos](https://linnoff88-dev.github.io/


> 2.7.7: shot `media` com `calm: true` (troca por dissolve, ilustraêÂ§êÂ£o inteira na moldura, aproximaêÂ§êÂ£o lenta) e `cont`+`from` (a cêÂ¢mera desliza na mesma imagem em vez de cortar). Opcional; vêÂ­deos antigos nêÂ£o mudam.

> 2.6.7: `submit.py` espera o perfil do HeyGen ficar livre (SingletonLock de outra produêÂ§êÂ£o) antes de abrir o navegador, em vez de deixar o bloco em `needs_review`.

> 2.6.6: 16:9 tambêÂ©m precisa de gancho ê¢â¬â `build_block --strict` reprova o bloco 1 que nêÂ£o abre com shot `hook` em `"@start"` (o 1êÂº shot em 0 s ainda entra animado e o frame 0 sai vazio); `"cold_open": true` na config quando a abertura com thumb + imagem + frase de impacto êÂ© montada depois (receita em `engine/v2/AUTHORING.md`), `"allow_cold_start": true` sêÂ³ de propêÂ³sito.

> 2.5.6: reel ê¢â¬â topo nunca vazio (1êÂº shot ê¢â°Â¤ 0,5 s da 2êÂª cena em diante), palavras interpoladas rastreêÂ¡veis no relatêÂ³rio (`interpolated`) com equivalêÂªncias do ASR (IA ê¢â â inteligêÂªncia artificial, ARCKHê AI ê¢â â ARCKHê ponto clubê¢â¬Â¦), avatar copiado no pacote, bullets em coluna ~1,6êâ maiores e margem de 6%, e `publish_finished.py` exigindo `APROVADO_REEL` com o sha do MP4 montado.
>
> 2.4.6: correêÂ§êÂµes da auditoria Astra (01/10): marcador `@start` sêÂ³ no `hook` ("start" volta a ser deixa comum nos outros shots); composiêÂ§êÂµes sêÂ³ trocadas depois de todas as cenas validarem; SRT sem cue de duraêÂ§êÂ£o zero quando dois grupos comeêÂ§am juntos; mêÂ­dia gravada como `<hash>-nome` (sem colisêÂ£o) e zoom que nunca deixa faixa vazia; `punch_at`/`strike_at` nêÂ£o contam como mudanêÂ§a de conteêÂºdo; `reel_profile` exige `aspect 9:16`; `header: true` chega ao runtime; pisos do v1 inclusivos; fps e perfis lidos do mesmo contrato que o QA. Fora do reel, `--strict` com fallback volta a sêÂ³ avisar.
>
> 2.4.3: **reel** ê¢â¬â `"reel_profile"` (divulgacao | tutorial | mini-aula, contrato do makeshorts) liga: shot `hook` visêÂ­vel no frame 0, shot `media` (print real com zoom e destaques), legenda de atêÂ© 3 palavras em 70 px, sem cabeêÂ§alho no topo, aviso de trecho parado > 4 s (e `--strict` reprovando no reel), render 30 fps, ê¢Ëâ14 LUFS e QA do makeshorts com folha de quadros. Fora do reel, nada muda. Detalhes em `engine/v2/AUTHORING.md`.
>
> 2.3.3: modo vertical 9:16 no v2 ê¢â¬â `"aspect": "9:16"` na config v2 gera 1080êâ1920 (Reels/Shorts): as cenas continuam desenhadas em 1920êâ1080 com todos os primitivos, a êÂ¡rea êÂºtil êÂ© escalada para o topo, a legenda (46 px, 2 linhas) fica na zona segura e o avatar 16:9 recortado ocupa a faixa de baixo; coluna direita (CENA n/N, PARA LEVAR) nêÂ£o aparece. Sem `aspect`, tudo igual (16:9). Para blocos curtos, a config v1 aceita `min_block_seconds` (padrêÂ£o 60) e `min_words` (padrêÂ£o 100), os pisos do download e da transcriêÂ§êÂ£o. Primeiro uso: 9 shorts das êÂ¡reas do eventos.ARCKHê.pro (`examples/eventos-shorts-*.json` e `*-v2.json`).
>
> 2.2.3: Whisper local ê¢â¬â trechos pulados (buracos > 3 s entre palavras) sêÂ£o retranscritos sozinhos, com atêÂ© 3 inêÂ­cios; a checagem de alinhamento (v1 e v2) conta como acerto nêÂºmero falado em dêÂ­gitos ("83%") contra o roteiro por extenso. LOOP-R PT: 10 blocos reprovados entre 0,79 e 0,88 passaram para 0,97ê¢â¬â0,99.
>
> 2.2.2: os serviêÂ§os (`start`) sobem dentro de `explica.slice` (`~/.config/systemd/user/explica.slice`: MemoryMax=40G, sem swap). Se o lote de renders estourar, o kernel mata um render, nêÂ£o os terminais da sessêÂ£o (incidente de 2026-09-27 04:01).
>
> 2.2.1: `"transcriber": "whisper-local"` na config troca a Groq pelo Whisper large-v3 local (um processo por vez, lock em /tmp; `whisper_prompt` para nomes prêÂ³prios) e `"balanced_blocks": true` equilibra os blocos para nêÂ£o sobrar um êÂºltimo bloco curto (< 60 s). Sem as chaves, o comportamento êÂ© o anterior. Primeiro uso: LOOP-R (`examples/loop-r-*.json`).
>
> 2.1.1: v2 em PT/EN/ES (rêÂ³tulos fixos e `lang` por idioma; `setup_output` aceita v1 de qualquer idioma) e regra de autoria "nenhuma moldura vazia por mais de 3 s".
>
> 2.0.1: o shot anterior fica na tela atêÂ© o prêÂ³ximo mostrar conteêÂºdo (rêÂ³tulos nêÂ£o contam) e o têÂ­tulo grande da cena espera o primeiro conteêÂºdo ê¢â¬â palco vazio medido caiu de 26% para 17% no OSWork v6.2 M1; o que resta sêÂ£o molduras com pouco conteêÂºdo, a resolver no roteiro visual.

No v2, o visual explica o que estêÂ¡ sendo falado, no instante da fala. Cada cena recebe um roteiro visual (`<output>/visual-v2/pt-bNN.json`), com shots de 21 primitivos animados em `engine/v2/runtime/v2.js`. Todo tempo êÂ© uma **deixa falada**, resolvida pela transcriêÂ§êÂ£o real. A legenda usa a grafia do roteiro, e o avatar e o êÂ¡udio da produêÂ§êÂ£o v1 sêÂ£o reaproveitados, sem nova geraêÂ§êÂ£o no HeyGen. Regras e catêÂ¡logo: [engine/v2/AUTHORING.md](engine/v2/AUTHORING.md). Exemplo aprovado: `visual-v2/pt-b01.json` do OSWork.

```bash
export EXPLICAVIDEOS_CONFIG=examples/oswork-v2.json
python3 engine/v2/setup_output.py            # novo diretêÂ³rio de saêÂ­da; o v1 nêÂ£o êÂ© tocado
python3 engine/v2/build_block.py 1 --strict   # deixas ê¢â â tempos, 0 avisos, lacunas > 10 s acusadas
engine/v2/run_lane.sh 1 2 3                   # hyperframes check + render verificado por bloco; sai ê¢â°Â 0 se algum bloco falhar (2.4.5)
python3 engine/assemble_languages.py && python3 engine/publish_finished.py
```

O motor v1 (`explica.py`, `engine/*.py`) continua igual e disponêÂ­vel. A versêÂ£o anterior do vêÂ­deo OSWork fica no release `video-v1.0.0`.

## ConfiguraêÂ§êÂ£o para outros vêÂ­deos

Copie examples/oswork.json e altere id, title, source_repo, output, github_repo e release_tag. Para conteêÂºdo que nêÂ£o êÂ© OSWork, forneêÂ§a `scene_files` com caminhos por idioma, por exemplo `{"pt":"/caminho/lesson-pt.json"}`. Cada cena contêÂ©m title, chapter, speech, labels, source, kind e takeaway; svg êÂ© opcional. O roteiro precisa ser revisado antes de `start`.

As mêÂ­dias e os estados ficam em `~/projetos/output/<id>/`. O repositêÂ³rio contêÂ©m o motor, configuraêÂ§êÂµes, documentaêÂ§êÂ£o e recursos visuais; nêÂ£o contêÂ©m credenciais nem MP4s.

## Qualidade e recuperaêÂ§êÂ£o

- Fonte congelada em JSON, cobertura por têÂ³pico e SHA-256 de cada bloco.
- Nunca repetir automaticamente submissêÂ£o com resultado ambêÂ­guo.
- Avatar: template TEMPLATE-AVATAR16, Nei, voz ARCKHêTIME, Avatar III.
- TranscriêÂ§êÂ£o real; correspondêÂªncia de palavras acima de 90% para render/publicaêÂ§êÂ£o.
- ComposiêÂ§êÂ£o 1920êâ1080, 25 fps; legendas sem sobreposiêÂ§êÂ£o.
- ConferêÂªncia HyperFrames, duraêÂ§êÂ£o real, presenêÂ§a de êÂ¡udio e decodificaêÂ§êÂ£o FFmpeg.
- MP4 e SRT em Release; player com capêÂ­tulos e VTT no prêÂ³prio curso.
- Aviso final no bot v3 somente depois de publicaêÂ§êÂ£o e recibo do portal.

`verification/production.json` registra falhas por bloco. Corrija a causa e remova apenas o estado daquele bloco para retomêÂ¡-lo, preservando seu ID HeyGen. ServiêÂ§os têÂªm janela de 12 horas; acompanhe com status e journalctl. NêÂ£o hêÂ¡ retentativa cega de geraêÂ§êÂ£o.

## Custos

GeraêÂ§êÂ£o do avatar usa a sessêÂ£o da assinatura HeyGen no navegador. A API HeyGen êÂ© usada sêÂ³ para consulta; Groq cobra transcriêÂ§êÂ£o conforme a conta. HyperFrames renderiza localmente. O motor nêÂ£o chama um LLM para coordenar cada etapa. Assinatura nêÂ£o significa uso ilimitado; este projeto registra duraêÂ§êÂ£o e IDs, mas nêÂ£o calcula a fatura dos provedores.

## HeyGen: como o motor gera, confere e baixa (opêÂ§êÂµes)

**Modelo atual ê¢â¬â o padrêÂ£o, e o que estêÂ¡ em produêÂ§êÂ£o.** NêÂ£o mudou.

| etapa | como êÂ© feito hoje | custo |
|---|---|---|
| gerar o avatar | script Playwright no **estêÂºdio** do HeyGen (`engine/heygen-studio.mjs`): clona o `TEMPLATE-AVATAR16`, troca têÂ­tulo e fala, "Gerar" ê¢â â modal ê¢â â "Enviar" | assinatura (sessêÂ£o do navegador, perfil `~/.cache/ARCKHêccbot/perfil-heygen`, tela `:99`) |
| conferir se entrou na fila | `submit.py` lêÂª `GET /v3/videos/<id>` na **API** | sêÂ³ leitura; nêÂ£o gera cobranêÂ§a |
| acompanhar atêÂ© ficar pronto | `monitor.py` lêÂª a mesma rota da **API** a cada 60 s | sêÂ³ leitura |
| baixar o MP4 | `monitor.py` baixa o `video_url` que a **API** devolve | sêÂ³ leitura |

A chave usada na leitura êÂ© a `HEYGEN_API_KEY` de `~/projetos/openpcbotv2/.env`. Cada produêÂ§êÂ£o registra essa permissêÂ£o no `APROVADO_HEYGEN` ("API HeyGen sêÂ³ status/download").

**OpêÂ§êÂ£o em estudo ê¢â¬â estêÂºdio de ponta a ponta (ainda NêÆO implementada).** Mesma rota `| estudio` do [promoavatar3](https://github.com/linnoff88-dev/promoavatar3), levada atêÂ© o fim: conferir o status e baixar tambêÂ©m pelo estêÂºdio, pelo têÂ­tulo exato, sem nenhuma chamada de API.

| | modelo atual (API para ler) | estêÂºdio de ponta a ponta |
|---|---|---|
| chave de API | usada para ler | nenhuma |
| status que enxerga | o da API ê¢â¬â **rascunho aparece como `pending`** | o da tela: Draft, na fila, processando, pronto, falhou |
| velocidade da checagem | milissegundos, a cada 60 s | segundos (abre o navegador), a cada 5ê¢â¬â10 min |
| o que pode quebrar | a chave (vencida, sem permissêÂ£o) | a sessêÂ£o do perfil expira; o layout do HeyGen muda |
| navegador `:99` | sêÂ³ no envio | envio e checagem disputam a mesma tela: um de cada vez |

**Por que a opêÂ§êÂ£o existe ê¢â¬â o caso de 29/09/2026.** TrêÂªs blocos do OSWork v6.2 (M3 PT b02, M6 PT b01, M6 EN b03) ficaram 4 dias como `pending` na API. No estêÂºdio, os trêÂªs estavam como **Draft**: o "Enviar" do modal nêÂ£o pegou (o modal veio em inglêÂªs, "Submit"), o script registrou o ID mesmo assim, e a API responde `pending` para rascunho. Nada foi gerado nem cobrado. O monitor nêÂ£o tinha como perceber; o estêÂºdio mostra na hora. ConferêÂªncia sêÂ³ de leitura em `~/projetos/output/oswork-v62/verification-estudio-2026-09-29/`.

**ProteêÂ§êÂ£o mêÂ­nima que vale nos dois modelos (pendente):** depois do "Enviar", o `heygen-studio.mjs` confirma em Projetos que o têÂ­tulo saiu de **Draft**; se nêÂ£o saiu, marca `needs_review` em vez de gravar o ID como enviado.

Destravar um rascunho êÂ© **gerar vêÂ­deo**: sêÂ³ com autorizaêÂ§êÂ£o explêÂ­cita do Nei (novo `APROVADO_HEYGEN` com blocos e minutos). Nunca reenviar sem antes olhar o estêÂºdio: se o têÂ­tulo jêÂ¡ estêÂ¡ fora de Draft, o envio anterior valeu e jêÂ¡ foi cobrado.

## ReferêÂªncias e licenêÂ§as

Pipeline adaptado de astrabasico e oswork-quick. Fontes locais de layout: Montserrat e DejaVu; animaêÂ§êÂ£o GSAP. ConteêÂºdo educacional e diagramas pertencem ao curso fonte. Preserve as licenêÂ§as dos recursos ao redistribuir.

## VerificaêÂ§êÂ£o

```bash
python3 -m unittest discover -s tests -v
python3 -m compileall -q engine
```


## Entrega OSWork

[Assistir ao vêÂ­deo completo](https://linnoff88-dev.github.io/ Recibo de publicaêÂ§êÂ£o em docs/video-publication.json.

---

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="32" />
  <p><strong>Arckhé AI</strong></p>
</div>