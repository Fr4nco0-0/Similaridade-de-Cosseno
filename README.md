# Recomendador de Mangás — Similaridade de Cosseno

Aplicação web interativa para busca e recomendação semântica de mangás utilizando Processamento de Linguagem Natural (PLN).

Trabalho acadêmico da disciplina de Álgebra Linear.

- **Aplicação online:** [recomendador-manga.streamlit.app](https://recomendador-manga.streamlit.app/)
- **Base filtrada:** [`manga_limpo.parquet`](manga_limpo.parquet)
- **Fonte do Dataset:** [Anime & Manga Analytics Dataset](https://www.kaggle.com/datasets/patelris/anime-and-manga-dataset-2026) *(último update: 24 de abril de 2026)*
- **Origem dos dados:** [MyAnimeList](https://myanimelist.net) via [Jikan API](https://jikan.moe)

---

## 1. Sobre o projeto

Este projeto implementa um sistema de recomendação de mangás utilizando Processamento de Linguagem Natural (PLN) e Similaridade de Cosseno. A aplicação analisa as sinopses das obras para identificar conteúdos semanticamente semelhantes e recomendar mangás relacionados à busca realizada pelo usuário.

### Principais funcionalidades
- **Busca por título e descrição:** Pesquisa direta por título (original ou em inglês) ou por trechos/descrições livres em português ou inglês.
- **Filtros combinados:** Refinamento por múltiplos gêneros e temas simultaneamente. Os filtros refinam a lista; a ordenação das recomendações é feita apenas pela similaridade de cosseno das sinopses.
- **Vitrine paginada:** Exibição dos mangás mais bem avaliados quando nenhuma busca está ativa.
- **Aviso de conteúdo +18:** Aviso de idade na entrada, baseado em autodeclaração (a resposta é salva no navegador, com opção de alterar a preferência na barra lateral), e detecção automática de conteúdo sensível em gêneros, temas e sinopses, com desfoque (`blur`) clicável nas capas. Veja a seção 5.
- **Sinopses expansíveis:** Corte limpo na última palavra completa com opção de expandir para ler a prévia integral.
- **Favoritos:** Permite adicionar títulos na lista pessoal (salva localmente no navegador via `localStorage`), visualizar os itens salvos, limpar a seleção ou gerar recomendações personalizadas com base nas obras favoritas.
- **Parecidos:** Exibe sugestões de obras semelhantes diretamente a partir do card de cada título.
- **Filtros e aviso +18 nas telas de favoritos e parecidos:** os filtros de gênero e tema e a regra de conteúdo +18 também valem nas telas "Parecidos", "Meus favoritos" e "Recomendar com base nos favoritos". O botão "← Voltar" retorna à vitrine ou à busca. Os pesos usados na recomendação por favoritos estão na seção 3.1.

---

## 2. Modelo de linguagem utilizado

O projeto utiliza o modelo pré-treinado:

`paraphrase-multilingual-MiniLM-L12-v2`

Disponibilizado pela biblioteca **Sentence Transformers**, o modelo transforma textos em *embeddings* (vetores numéricos densos que capturam o significado semântico das sinopses em múltiplos idiomas).

A geração dos embeddings utiliza `normalize_embeddings=True`, garantindo que todos os vetores tenham norma euclidiana igual a 1.

---

## 3. Cálculo da Similaridade de Cosseno

A Similaridade de Cosseno mede o grau de proximidade entre o vetor da consulta e os vetores das sinopses do catálogo:

$$\text{cos}(A, B) = \frac{A \cdot B}{\|A\| \times \|B\|}$$

Como os embeddings estão normalizados ($\|A\| = \|B\| = 1$), o cálculo se resume ao produto escalar:

$$\text{similaridade}(A, B) = A \cdot B$$

No código, essa operação é executada de forma vetorizada com NumPy por meio de `emb @ q`, ordenando os mangás do mais próximo de `1` (maior semelhança) ao menor.

### 3.1 Parecidos e recomendação por favoritos

Cada mangá do catálogo já tem um vetor de embedding $E_j$ (norma 1). Nas duas funcionalidades abaixo, a "consulta" é construída a partir de vetores do próprio catálogo.

**Parecidos (um mangá):** o vetor da própria obra é usado como consulta, e a similaridade é o produto escalar $E_j \cdot f$ com todas as outras sinopses. A obra de origem é excluída do resultado. É o mesmo cálculo da busca por título exato.

**Favoritos (vários mangás):** o "gosto" da pessoa é a média normalizada dos vetores dos $m$ favoritos $f_1, \dots, f_m$:

$$q = \frac{\frac{1}{m}\sum_{i=1}^{m} f_i}{\left\|\frac{1}{m}\sum_{i=1}^{m} f_i\right\|}$$

A nota de cada mangá $j$ combina três sinais:

$$\text{emb}_j = (1-\alpha)\,(E_j \cdot q) + \alpha \max_i \big(c_i \, E_j \cdot f_i\big)$$

$$\text{nota}_j = (1-\beta)\,\text{emb}_j + \beta \cdot \cos(T_j, p)$$

- $E_j \cdot q$: proximidade com o gosto médio dos favoritos.
- $\max_i (c_i \, E_j \cdot f_i)$: proximidade com o favorito mais parecido. Isso evita que a média caia num ponto "no meio" quando os favoritos são muito diferentes entre si. O fator $c_i = \bar r / r_i$ reescala cada favorito, onde $r_i$ é a média do cosseno dos 10 vizinhos mais próximos do favorito $i$ e $\bar r$ é a média dos $r_i$. Sem isso, o favorito de um grupo "mais denso" dominaria o máximo.
- $\cos(T_j, p)$: cosseno entre os gêneros e temas do mangá ($T_j$, vetor binário normalizado) e o perfil médio de gêneros e temas dos favoritos ($p$).
- Pesos usados: $\alpha = 0{,}7$ e $\beta = 0{,}2$ (constantes `PESO_MAX` e `PESO_TAGS` em `app.py`).

Os próprios favoritos nunca aparecem na lista de recomendados. Com um único favorito, o termo do máximo coincide com o da média, e o bônus de gêneros e temas continua valendo. Já a tela "Parecidos" usa apenas o cosseno das sinopses, sem esse bônus.

---

## 4. Tecnologias utilizadas

- **Python** (incluindo módulos nativos como `os`, `re`, `html`, `json` e `time`)
- **Streamlit**
- **Streamlit Local Storage**
- **Pandas**
- **NumPy**
- **PyArrow**
- **Sentence Transformers**

---

## 5. Aviso sobre conteúdo +18

O catálogo vem de um dataset público do MyAnimeList e inclui obras com conteúdo adulto. Por isso:

- Ao abrir o site, a pessoa precisa responder se tem 18 anos ou mais e aceitar um termo de responsabilidade. Quem não aceitar não vê os títulos marcados como +18 ou Sensível.
- **A primeira decisão é a que vale.** Ela fica salva no navegador. Quem aceita ("Sim") pode ligar e desligar a exibição de conteúdo +18 pelo interruptor da barra lateral, mas essa mudança é temporária e vale só para aquela visita. Quem não aceita ("Não") tem o interruptor bloqueado naquele navegador, e o aviso não volta a perguntar ao atualizar a página.
- Enquanto não houver decisão salva, os resultados +18 e Sensível ficam ocultos.
- As capas +18 e Sensível ficam desfocadas até o clique de quem aceitou. O selo da capa indica o nível: "+18" (vermelho) ou "Sensível" (âmbar).
- **Limitação:** o aviso é uma **autodeclaração**, e não uma verificação de idade. Qualquer pessoa pode declarar ter 18 anos, e o bloqueio salvo no navegador pode ser contornado (por exemplo, limpando os dados do navegador). Não há coleta de documentos ou verificação facial.
- **Detecção por palavras-chave, em dois níveis:** a marcação é uma heurística que separa "+18" de "Sensível".
  - **+18** (conteúdo sexual): termos como *Hentai*, *Erotica*, *Ecchi* e *Harem* em gêneros e temas, palavras-chave na sinopse e uma lista manual de títulos.
  - **Sensível** (temas pesados, mesmo quando tratados com seriedade): *Sexual Violence*, *Gore* e *Incest* em gêneros e temas, e palavras-chave na sinopse (violência sexual, incesto, prostituição, abuso infantil, violência doméstica, maus-tratos e espancamento).
  - Os dois níveis ficam atrás do mesmo interruptor e mudam só o rótulo da capa. Se a obra se enquadra nos dois, vale o "+18".
  - Pode haver falsos positivos (obras sem esse conteúdo marcadas) e falsos negativos (obras com esse conteúdo não marcadas). As palavras-chave da sinopse são em inglês e só pegam expressões específicas, de propósito, para evitar falsos positivos como "abuse of power" ou "suicide mission".
- **Proporção do catálogo marcada:** na versão atual da base, a heurística marca 14.617 dos 38.748 títulos (37,7%): 14.200 (36,6%) como +18 e 417 (1,1%) como Sensível. Dos +18, 11.686 (30,2% do catálogo) têm os gêneros ou temas *Hentai* ou *Erotica* no próprio MyAnimeList; os demais vêm de termos mais amplos (como *Ecchi* e *Harem*) ou de palavras-chave na sinopse. Os Sensíveis vêm de *Gore*, *Sexual Violence* e *Incest* nos gêneros e temas ou de palavras-chave na sinopse.
- **Contexto legal (Brasil):** desde 17 de março de 2026, o ECA Digital (Lei nº 15.211/2025) deixou de considerar a autodeclaração suficiente para serviços que oferecem conteúdo pornográfico ou restrito a maiores de 18 anos, exigindo mecanismos de verificação de idade mais confiáveis. Os autores não fizeram uma avaliação jurídica sobre o enquadramento deste projeto, que é acadêmico e mantém o conteúdo +18 oculto até a pessoa aceitar o termo. Uma verificação por documento ou biometria não foi implementada porque envolveria dados pessoais sensíveis (LGPD), o que está fora do escopo do trabalho. Dada a proporção de obras marcadas (item acima). Este texto não constitui parecer jurídico.
- **Decisão de projeto:** o catálogo não é editado. As obras com conteúdo adulto permanecem na base, fiéis à fonte (MyAnimeList), e o acesso é controlado pela interface: ocultação por padrão, termo de responsabilidade, desfoque das capas e filtros de gênero e tema. Optou-se por não remover títulos para não alterar o conteúdo original do dataset.
- O site **não distribui o conteúdo das obras**: exibe apenas título, capa, sinopse, nota e metadados. As capas são carregadas por link a partir do MyAnimeList, e os direitos pertencem aos respectivos titulares.
- O projeto é acadêmico, e os autores não produzem nem recomendam o conteúdo exibido.

---

## 6. Limitações

- A recomendação usa **apenas a sinopse**. Sinopses curtas, cortadas ou muito genéricas geram resultados menos precisos, e nomes de personagens parecidos com a busca podem aproximar obras sem relação.
- Os valores de similaridade são mais baixos em buscas curtas comparadas a sinopses longas. Na prática, valores entre 0,4 e 0,6 já indicam boa semelhança, e a pontuação serve principalmente para **ordenar** os resultados.
- Gêneros e temas **não entram no cálculo** do cosseno: eles só filtram a lista.
- Os favoritos ficam salvos apenas no navegador de quem os criou.
- **Exceção ao item sobre gêneros e temas:** na recomendação por favoritos, gêneros e temas entram no cálculo com peso de 20% (seção 3.1). Na busca e em "Parecidos", continuam só filtrando a lista.
- Os pesos $\alpha = 0{,}7$ e $\beta = 0{,}2$ da recomendação por favoritos são heurísticas escolhidas a partir de exemplos, e não foram calibrados com dados de avaliação de usuários.
- Com favoritos muito diferentes entre si, o grupo de obras com sinopses mais parecidas entre si ainda tende a ocupar mais posições no topo, mesmo com a correção de escala.
- Os favoritos e a decisão de idade ficam no mesmo item do `localStorage`. Limpar os dados do site no navegador apaga os favoritos e libera o aviso de idade novamente.
- Cerca de 47% das obras (18.120 de 38.748) não têm nota no MyAnimeList. Elas aparecem com "—" e ficam no fim da vitrine "mais bem avaliados" e das listas ordenadas por nota.
- No Streamlit Community Cloud, o app pode demorar alguns segundos para carregar após um período sem acessos. Uma rotina do GitHub Actions tenta evitar isso, mas a execução agendada não é garantida.

---

## 7. Estrutura dos arquivos

- `app.py`: interface web, vitrine paginada, filtros, favoritos salvos no navegador (`localStorage`), modal e controle de preferência +18 e rodapé.
- `similaridade.py`: carregamento dos dados, geração/leitura de embeddings, cálculo da similaridade e classificação de conteúdo em dois níveis (+18 e Sensível).
  - Também contém `recomendar_por_indices` (usada em "Parecidos" e na recomendação por favoritos) e `matriz_tags` (matriz de gêneros e temas usada no bônus de 20%).
- `limpar.py`: script de limpeza, remoção de duplicatas e pré-processamento do dataset original.
  - Lê `manga_dataset_export.parquet` (e não o `.zip` listado abaixo), remove os créditos no fim das sinopses (`[Written by ...]` e `(Source: ...)`), descarta sinopses ausentes ou com menos de 15 palavras e elimina duplicatas por `mal_id` e por sinopse, mantendo a de maior nota. Grava `manga_limpo.parquet` e `manga_limpo.csv`, ordenados por nota decrescente.
- `manga_dataset_csv_original.zip`: dataset original, mantido apenas como registro; não é utilizado pelo aplicativo.
- `manga_limpo.parquet`: base de dados tratada utilizada pelo recomendador.
  - 38.748 mangás, sem `mal_id` nem sinopses repetidos e com sinopses de pelo menos 15 palavras (conferido na exportação em CSV). A ordem das linhas precisa ser a mesma dos embeddings.
- `embeddings.npz`: armazenamento compactado (`float16`) dos embeddings pré-calculados.
  - É gerado automaticamente por `similaridade.py` (e salvo) quando o arquivo não existe ou tem número de linhas diferente da base. Se a base mudar mantendo o mesmo número de linhas (por exemplo, reordenada), apague o arquivo para que seja regerado; a checagem é só pelo tamanho.
- `estilo.css`: estilização personalizada da interface, cards, desfoque de capas +18 e Sensível, e responsividade.
- `requirements.txt`: dependências externas necessárias para executar o projeto.
- `.github/workflows/keep_alive.yml`: rotina do GitHub Actions que acessa o app a cada 4 horas (e pode ser executada manualmente) para evitar que ele "adormeça" no Streamlit Community Cloud. A execução agendada não é garantida pelo GitHub.
  - Usa Playwright com Chromium, roda no minuto 17 de cada 4 horas e, se encontrar a tela de app adormecido, clica no botão "Yes, get this app back up!".

---

## 8. Como executar o projeto localmente

### Pré-requisitos
- Python 3.9+ instalado
- Git instalado
- Conexão com a internet no primeiro carregamento (para download do modelo de linguagem)
- Streamlit 1.37 ou superior (necessário para `st.dialog`, usado no aviso de idade). Versões recentes são recomendadas, pois os estilos dos botões de favorito e parecidos usam classes `st-key-*`.
- O `requirements.txt` não fixa versões das bibliotecas (instala as mais recentes), então uma nova instalação pode se comportar de forma diferente do deploy atual.

### Instalação e execução

**1. Clone o repositório:**
```bash
git clone https://github.com/Fr4nco0-0/Similaridade-de-Cosseno.git
cd Similaridade-de-Cosseno
```

**2. Instale as dependências:**
```bash
pip install -r requirements.txt
```

**3. Inicie a aplicação:**
```bash
streamlit run app.py
```

Após a inicialização, acesse o endereço exibido no terminal (geralmente `http://localhost:8501`).

---

## 9. Deploy

O projeto está configurado para execução no **Streamlit Community Cloud**, apontando para a branch `main` e o arquivo principal `app.py`. O arquivo `requirements.txt` na raiz garante a instalação automática das bibliotecas necessárias.

---

## 10. Autores

- **Amanda da Silva Gonçalves**
- **Gustavo Franco Mendonça Vasques**
- **Isabelly Raizer**
