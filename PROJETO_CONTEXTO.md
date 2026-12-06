# Hunter — contexto de continuidade

> Documento escrito em 2026-12-04 para retomar o projeto numa máquina nova e numa conta nova do Claude, sem o histórico de conversas. Fontes: código, `git log`, README e as conversas do Claude de 2026-11-13, 2026-11-25, 2026-11-26 e 2026-12-01.

## Resumo

- **O que é:** Hunter, app local em Python/Streamlit que lê as **vagas públicas do LinkedIn** (sem login) para um cargo, localidade, nível, modalidade e data de publicação, mede **em quantas % das vagas cada skill aparece** e compara com o perfil do usuário (ZIP de dados do LinkedIn, PDF do perfil ou texto livre): nota de aderência, o que estudar primeiro, diferenciais e vagas com maior match.
- **Origem (usada no post do LinkedIn):** veio de uma pergunta do irmão do Thiago, que também é de TI: "como você procura vaga?".
- **Objetivo:** ferramenta open source para outras pessoas usarem + peça de portfólio + post no LinkedIn.
- **Status:** **funcionando e publicado** como repositório **público** em https://github.com/guinho0/hunter (licença MIT). Roda só localmente (não há versão hospedada).
- **Última atividade:** 2026-12-01 ~14:53 BRT — commit `6d0080b` "Filtro de modalidade: remoto, híbrido e presencial", com push.
- **Local da pasta:** até 2026-12-01 ficava em `Desktop\Hunter`; depois foi movida para `Desktop\Projetos_pessoais\Hunter` (por isso o histórico antigo do Claude está em `~/.claude/projects/c--Users-Thiago-Carvalho-Desktop-Hunter/`).

## Stack e arquitetura

- Python **3.12+** (o `.venv` desta máquina usa 3.13.9), Streamlit (~1.65), requests + BeautifulSoup (coleta), pandas, plotly, pypdf.
- Sem banco, sem backend, sem chaves de API. Cache em disco em `.cache/` (`jobs/`, `searches/`, `geo.json`), ignorado pelo git.

| Arquivo | O que faz |
|---|---|
| `app.py` | Interface Streamlit: barra lateral (Busca, Data de publicação, Modalidade, Opções avançadas, Buscas anteriores) e abas Mercado, Palavras-chave, Meu perfil, Aderência. `PERIODS` = Qualquer data / 24 h / semana / mês (padrão) / 3 meses |
| `hunter/ui.py` | Visual: CSS, barra de topo com logo (alvo SVG em data-URI) e botão GitHub, título, etapas, cards numerados, chips, rodapé, `style_fig`, `gauge`. Cores `COLOR_HAVE=#2a78d6`, `COLOR_GAP=#eb6834` |
| `hunter/taxonomy.py` | Catálogo de skills e apelidos PT/EN (extração determinística por dicionário) |
| `hunter/linkedin_jobs.py` | Coleta pelos endpoints públicos `jobs-guest`, com pausas e cache; `f_TPR=r{segundos}` para data |
| `hunter/locations.py` | Converte cidade/estado/região em localidades do LinkedIn; detecta estado e modalidade |
| `hunter/keywords.py` | Títulos de cargo, termos de 1–3 palavras, sugestão de título |
| `hunter/profile.py` | Lê ZIP do export, PDF e texto livre |
| `hunter/analysis.py` | Ranking, aderência (demanda das skills que tem ÷ demanda total do top N), cobertura, match por vaga |
| `.streamlit/config.toml` | Tema: azul `#2a78d6`, fonte Inter, `baseRadius 0.6rem`, toolbar mínima, sem telemetria |
| `iniciar.bat` | Windows sem terminal: cria `.venv`, instala dependências e abre http://localhost:8501 |
| `docs/*.png` | Prints do README (tirados com Playwright, tema claro) |

## Como rodar

```bash
git clone https://github.com/guinho0/hunter.git Hunter
cd Hunter
python -m venv .venv
.venv\Scripts\activate          # Windows  (macOS/Linux: source .venv/bin/activate)
pip install -r requirements.txt
streamlit run app.py            # http://localhost:8501
```
No Windows também dá para dar dois cliques em `iniciar.bat`. Para desenvolver, rode com `--server.runOnSave true` (módulos em `hunter/` não recarregam sozinhos).

Num clone novo, configurar o e-mail: `git config --local user.email <noreply do GitHub>` (os commits até agora saíram com o Gmail pessoal do Thiago).

## Histórico e decisões

- **2026-10-13:** primeira versão (skills do mercado e aderência) + filtro de localidade.
- **2026-11-11:** `iniciar.bat` para rodar em outro computador.
- **2026-11-25:** corrigido erro de numpy (venv em Python 3.13 com binários cp312 — reinstalados numpy/pandas) e `iniciar.bat` (`>/dev/null` → `>nul`).
- **2026-11-26:** visual novo (tema próprio, barra de topo, cards, métricas, gráfico de rosca, medidor), README de vitrine, licença MIT, **repositório tornado público**. Depois, a pedido do Thiago, **todos os emojis/ícones "de IA" removidos** ("cara de site, não vibecodado") e **filtro de data de publicação** (24 h, semana, mês, 3 meses, qualquer data; 90 dias testado e aceito pelo LinkedIn).
- **2026-11-26:** Thiago quis transformar em app na **Vercel** para testarem pelo link do post. **Descartado:** Streamlit não roda na Vercel, o LinkedIn bloqueia IPs de datacenter, há limite de tempo das funções e mais exposição aos Termos de Uso. Thiago: "deixa do jeito que está". Alternativa sugerida e **não adotada por enquanto**: Streamlit Community Cloud (gratuito, publica direto do GitHub) — mas também pode sofrer bloqueio do LinkedIn por IP.
- **2026-12-01:** filtros de **modalidade** Remoto / Híbrido / Presencial (multisseleção). O LinkedIn ignora o filtro de modalidade sem login, então o app: põe o termo da modalidade na busca, confere a modalidade no título e na descrição e descarta as outras, avisando quantas descartou; lê o dobro de vagas quando há filtro (busca mais lenta). Opções: "Remotas de qualquer lugar do Brasil" (só aparece com Remoto + cidade/estado) e "Manter vagas que não dizem a modalidade" (desmarcada por padrão).

## Onde parei

- Tudo commitado e enviado (`main` = `origin/main` = `6d0080b`). Nada pendente no código.
- **Post do LinkedIn:** o Claude escreveu um rascunho em tom de storytelling (a pergunta do irmão → "eu não tinha método" → resolveu com dados → resultados da busca de 50 vagas de Engenheiro de Dados júnior: ETL 88%, SQL 82%, Python 72%, Databricks 58% → feito em Python/Streamlit, roda local, gratuito e aberto → link do GitHub). Imagens sugeridas: `docs/aderencia.png` e `docs/mercado.png`. **Não há registro de que o post foi publicado** — perguntar ao Thiago. Se reescrever, mencionar o filtro de modalidade e de data e o `iniciar.bat`.
- Para mostrar o app sem fazer busca nova: barra lateral → "Buscas anteriores" → "13/10 22:19 · engenheiro de dados" → Carregar (só existe no `.cache/` desta máquina; num clone novo é preciso buscar de novo).

## Próximos passos (ideias, nada combinado)

1. Confirmar com o Thiago se o post do LinkedIn saiu; se não, finalizar o texto (curto, sem cara de IA, poucos emojis).
2. Se ele quiser um link para testar sem instalar: avaliar Streamlit Community Cloud, sabendo do risco de bloqueio do LinkedIn por IP.
3. Ampliar `hunter/taxonomy.py` para outras áreas (o README convida contribuições).
4. Conferir o tema escuro visualmente (não foi verificado; a emulação do Playwright não troca o tema do Streamlit).
5. Possível GIF curto das abas para o README/post (oferecido, não feito).

## Preferências do Thiago neste projeto

- Português, explicação clara e curta.
- Visual "de site de verdade": **sem emojis nem ícones genéricos de IA**.
- Textos públicos (post, README) com **cara de escrito por pessoa**, storytelling, não extensos.
- Gosta de ver o app rodando antes de publicar ("antes vamos rodar pra eu ver").
- Commits e push só quando ele pede ("atualize e coloque pra rodar" = commit + push + subir o app).

## Armadilhas

- **LinkedIn sem API:** a coleta vai contra os Termos de Uso; manter volume baixo (pausas + cache). Pode dar HTTP 429/999 — esperar e tentar depois.
- `st.html` remove `<svg>` inline → usar `<img>` com data-URI (como em `ui.py`).
- O aviso "Help agents write better apps" do Streamlit é escondido via CSS (`.stSkillsNudge`).
- `pyarrow` já corrompeu no venv (`No module named 'pyarrow.lib'`): `pip install --force-reinstall --no-deps pyarrow`.
- numpy compilado para outra versão do Python no venv: recriar o `.venv` ou reinstalar numpy/pandas.
- Prints automáticos: Chrome headless só pega a tela de carregamento; usar Playwright (venv separado, `channel="chrome"`).
- Heredoc grande no Git Bash quebra aspas: salvar o script num arquivo.
- `.cache/` contém buscas e pode conter dados; nunca versionar.
