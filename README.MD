<p align="center">
<img 
    src="./assets/cover.jpeg"
    width="300"
/>
</p>

<p align="center">
  <a href="./output/clipchamp_poscad.m4a">
    <img src="./assets/cover.jpeg" width="300" alt="Ouvir Guerra nas Bases" />
  </a>
</p>
<p align="center">
  <em>Clique na capa acima para ouvir o episódio piloto</em>
</p>

# 🎙️ Guerra nas Bases — Podcast Gerado por IA

Este repositório faz parte do desafio prático da **DIO.me** (*prompts-for-podcast-generate-by-ia*), cujo objetivo é documentar e aplicar técnicas de **Engenharia de Prompt** para conceber um podcast completo — do nome, roteiro e identidade visual até a síntese de voz e edição final — utilizando Inteligência Artificial generativa.

Neste projeto, todos os prompts originais foram adaptados para o universo da **bibliometria e pesquisa acadêmica**, unindo divulgação científica com referências à cultura pop.

---

## 🎯 Sobre o Projeto

- **Nome do Podcast:** Guerra nas Bases
- **Subtítulo:** *Redes, métricas e o despertar da ciência*
- **Público-alvo:** Iniciantes na pesquisa acadêmica (estudantes de graduação e pós-graduação que estão começando a mapear a literatura).
- **Apresentador:** Juan
- **Ferramentas Utilizadas:**
  - **Texto / Roteiro / Prompts:** Gemini
  - **Imagem / Capa:** Nano Banana (adaptado também para Midjourney)
  - **Áudio / Narração:** [ElevenLabs](https://elevenlabs.io/)
  - **Edição e Mixagem de Áudio:** [Clipchamp](https://clipchamp.com/)

---

## 📂 Estrutura do Repositório

```text
prompts-for-podcast-generate-by-ia/
├── assets/
│   └── cover.jpeg                          # Capa do podcast
├── output/
│   └── ElevenLabs_podcast_editado.MP3      # Áudio final editado no Clipchamp
├── src/prompts/                            # Prompts organizados por etapa
│   ├── 01-nome-podcast.md
│   ├── 02-roteiro-episodio.md
│   └── 03-capa-podcast.md
└── README.md                               # Documentação completa do desafio

## 🧠 Etapa 1: Criação do Nome do Podcast

### Prompt Utilizado
```markdown
Você é um roteirista de podcast e vamos criar um podcast de ciência e dados, focado em bibliometria e pesquisa acadêmica. Gostaria da sua ajuda para criar 5 sugestões de nomes criativos para esse podcast, feito por pesquisadores entusiastas da cultura pop, que traga um trocadilho nerd no nome.

O podcast vai abordar dicas práticas de ferramentas (como análise de redes, mapeamento científico e estatística), novidades da área e debates sobre o que está acontecendo no cenário da publicação científica e da pós-graduação.

{REGRAS}
- O nome deve ser enxuto: apenas um título principal e um subtítulo.
- O nome deve conter algum trocadilho nerd com franquias conhecidas, como Harry Potter, Star Wars ou O Senhor dos Anéis.
- O nome deve conter alguma palavra forte que remeta à ciência, dados, citações ou pesquisa acadêmica.

{REGRAS NEGATIVAS}
- Não quero que o título contenha palavras em inglês (evite termos como "paper", "open science", "insights" ou "review").
- Não quero que utilize nenhuma das palavras desta lista: cientista, artigo, mestrado, doutorado.
- Não utilize a palavra bibliometria no nome nem qualquer variação dela (como bibliométrico ou bibliometrix).
```

### Saída Gerada
1. **A Sociedade da Citação** — *A jornada pelos dados da pesquisa acadêmica* *(Ref: O Senhor dos Anéis)*
2. **Guerra nas Bases** — *Redes, métricas e o despertar da ciência* *(Ref: Guerra nas Estrelas)* ✅ **Escolhido**
3. **As Relíquias da Citação** — *Ferramentas e segredos do mapeamento científico* *(Ref: Harry Potter)*
4. **O Retorno do Índice** — *Tendências e debates na publicação científica* *(Ref: O Senhor dos Anéis / Star Wars)*
5. **O Cálice de Dados** — *Estatística aplicada e bastidores da pesquisa* *(Ref: Harry Potter)*

---

## 📝 Etapa 2: Roteiro do Episódio Piloto

### Prompt Utilizado
```markdown
Você é um roteirista de podcast e vamos criar o roteiro de um podcast de ciência e dados focado em bibliometria e pesquisa acadêmica, cujo nome é "Guerra nas Bases - Redes, métricas e o despertar da ciência". O público-alvo são iniciantes na pesquisa acadêmica (estudantes de graduação e pós-graduação que estão começando a mapear a literatura).

O formato do roteiro deve ser:

[INTRODUÇÃO]

[CURIOSIDADE 1]

[CURIOSIDADE 2]

[FINALIZAÇÃO]

{REGRAS}
- No bloco [INTRODUÇÃO], substitua por uma introdução no estilo dos vídeos do canal "Ei Nerd", como se fosse escrita pelo Peter Jordan (com energia alta, perguntas diretas e gancho rápido para o tema).
- No bloco [CURIOSIDADE 1], substitua por uma curiosidade sobre métricas ou citações científicas (como o Fator de Impacto, Índice H ou o chamado "Efeito Mateus" na ciência).
- No bloco [CURIOSIDADE 2], fale sobre uma ferramenta acessível para mapeamento científico ou análise de redes (como VOSviewer ou Biblioshiny).
- No bloco [FINALIZAÇÃO], substitua por uma despedida descontraída com o final: "Eu sou o Juan e esse foi o Guerra nas Bases dessa semana."
- Use termos de fácil explicação.
- O podcast vai ser apresentado somente por uma pessoa, chamada Juan.
- O podcast deve ser curto.

{REGRAS NEGATIVAS}
- Não use muitos termos técnicos ou jargões estatísticos complexos.
- Não ultrapasse 5 minutos de duração.
```

### Saída Gerada (Duração estimada: 3 a 4 min)

**[INTRODUÇÃO]**
> *(Música de fundo épica e acelerada, com leve toque eletrônico, diminuindo o volume quando a voz entra)*
>
> "Ei, pesquisador! Juan aqui! Você já parou para pensar que, enquanto você dorme, existe uma verdadeira batalha silenciosa acontecendo por trás de cada artigo científico publicado no mundo? Pois é! Quem é citado? Quem fica esquecido no lado sombrio das bases de dados? Será que os números realmente contam toda a história da ciência? Hoje a gente vai desvendar um efeito misterioso que deixa uns autores gigantes e outros invisíveis, e ainda te mostrar uma ferramenta gratuita que transforma montanhas de artigos em mapas dignos de ficção científica. Então já pega o seu café, ajusta o fone e bora pro episódio!"

**[CURIOSIDADE 1]**
> *(Transição sonora rápida)*
>
> "Vamos direto para a nossa primeira curiosidade: você já ouviu falar no **Efeito Mateus** na ciência? Não, não tem nada a ver com nenhum personagem de série — o nome vem de uma ideia bem antiga sobre como 'a quem muito tem, mais será dado'. Na pesquisa acadêmica, isso acontece o tempo todo!
>
> Imagina dois pesquisadores que chegam à mesma descoberta incrível, na mesma época. Um já é super famoso, cheio de prêmios e com milhares de citações. O outro está começando agora. Adivinha quem vai levar a maior parte do crédito e das citações? Quase sempre o que já é famoso! É como uma bola de neve: quanto mais conhecido o autor, mais fácil é o trabalho dele ser lido e citado de novo. Saber disso é libertador para quem está começando, porque te ajuda a olhar para as métricas com espírito crítico e não julgar a qualidade de uma pesquisa só pelo tamanho do nome na capa."

**[CURIOSIDADE 2]**
> *(Transição sonora leve e curiosa)*
>
> "Agora, como é que a gente sobrevive a um mar de centenas ou milhares de artigos sem enlouquecer lendo um por um? É aí que entra a segunda curiosidade de hoje: o **VOSviewer**!
>
> Se você está dando os primeiros passos na pesquisa, pensa no VOSviewer como um mapa estelar da ciência. Ele é um programa gratuito onde você joga os dados baixados de uma base de artigos e, em poucos segundos, ele desenha uma rede cheia de bolinhas coloridas ligadas por linhas. Cada bolinha pode ser uma palavra-chave ou um autor. Quanto maior a bolinha, mais importante ou frequente ela é; quanto mais perto duas bolinhas estão, mais elas conversam entre si. Em vez de encarar uma planilha gigante e sem graça, você bate o olho na tela e já enxerga na hora quais são os assuntos mais quentes e quem está trabalhando junto na sua área!"

**[FINALIZAÇÃO]**
> *(A música de fundo sobe levemente em tom animado e descontraído)*
>
> "Viu só? Explorar os dados da ciência não precisa ser nenhum bicho de sete cabeças — é quase como decifrar um mapa do tesouro com as ferramentas certas. Se esse episódio te ajudou a enxergar a pesquisa de um jeito diferente, compartilha com aquele colega de laboratório ou da turma que está sofrendo com a revisão de literatura.
>
> A gente se encontra na próxima semana com mais redes, métricas e histórias dos bastidores da ciência. Eu sou o Juan e esse foi o Guerra nas Bases dessa semana."
>
> *(Trilha final sobe por 3 segundos e encerra)*

---

## 🎨 Etapa 3: Prompts para a Capa do Podcast

Seguindo a fórmula: **`[o que você quer] + palavras de contexto de configurações e filtros + adjetivos da imagem`**.

### Versão para Nano Banana (Linguagem Natural)

**Opção 1 — Estilo Fotorrealista e Cinematográfico:**
```text
A square 1:1 podcast cover illustration of a smiling researcher podcaster sitting in front of a studio microphone. In the background, glowing holographic network graphs and constellation nodes of scientific citations float in a deep space nebula atmosphere inspired by sci-fi. Shot with camera settings f/8, 1/100s, ISO 100, complex backlighting with blue and warm amber rim light, dynamic cinematic lighting, global illumination, realistic colors, photorealistic, ultra detailed.
```

**Opção 2 — Estilo Retro / Pixel Art Isométrico:**
```text
A square 1:1 retro pixel art podcast cover. Isometric cube diorama of a sci-fi scholar character as a podcaster with a studio microphone inside a cozy futuristic desk setup displaying glowing network maps and data cubes. Down angle view, 8-bit game style, retro sprites, limited Game Boy color palette.
```

### Versão para Midjourney (com flags)

**Opção 1 — Estilo Fotorrealista e Cinematográfico:**
```text
a smiling researcher podcaster sitting in front of a studio microphone, glowing holographic network graphs and constellation nodes of scientific citations floating in the background, deep space nebula atmosphere inspired by sci-fi, camera settings f/ 8, 1/ 100s, ISO 100, complex lighting, backlighting, blue and warm amber rim light, dynamic cinematic lighting, global illumination, ultra-high resolution, realistic filter of real colors, photo processing in 16K, cinematic, photorealistic, hyperrealistic, ultra realistic photography, ultra detailed --ar 1:1 --v 5.2
```

**Opção 2 — Estilo Retro / Pixel Art Isométrico:**
```text
create a sci-fi scholar character as podcaster with a studio microphone inside a cozy futuristic desk setup displaying glowing network maps and data cubes, retro style, isometric, cube, game style, low resolution, down angle, game boy colors, 8 bits, retro sprites --ar 1:1 --v 5.2
```

---

## 🎧 Etapa 4: Síntese de Voz e Áudio (ElevenLabs)

Para transformar o roteiro em áudio, utilizamos a plataforma **[ElevenLabs](https://elevenlabs.io/)**.

### Como gerar o áudio:
1. Acesse o painel **Text to Speech** na ElevenLabs.
2. Selecione uma voz em português (ou multilíngue) com tom dinâmico e comunicativo.
3. Cole o **roteiro limpo** (sem as marcações de trilha sonora e rubricas entre parênteses) para evitar que a IA leia as instruções em voz alta.
4. Gere o áudio, faça o download em `.mp3` e salve em `assets/episodio-01.mp3`.

### Roteiro limpo usado na ElevenLabs
```text
Ei, pesquisador! Juan aqui! Você já parou para pensar que, enquanto você dorme, existe uma verdadeira batalha silenciosa acontecendo por trás de cada artigo científico publicado no mundo? Pois é! Quem é citado? Quem fica esquecido no lado sombrio das bases de dados? Será que os números realmente contam toda a história da ciência? Hoje a gente vai desvendar um efeito misterioso que deixa uns autores gigantes e outros invisíveis, e ainda te mostrar uma ferramenta gratuita que transforma montanhas de artigos em mapas dignos de ficção científica. Então já pega o seu café, ajusta o fone e bora pro episódio!

Vamos direto para a nossa primeira curiosidade: você já ouviu falar no Efeito Mateus na ciência? Não, não tem nada a ver com nenhum personagem de série — o nome vem de uma ideia bem antiga sobre como 'a quem muito tem, mais será dado'. Na pesquisa acadêmica, isso acontece o tempo todo!

Imagina dois pesquisadores que chegam à mesma descoberta incrível, na mesma época. Um já é super famoso, cheio de prêmios e com milhares de citações. O outro está começando agora. Adivinha quem vai levar a maior parte do crédito e das citações? Quase sempre o que já é famoso! É como uma bola de neve: quanto mais conhecido o autor, mais fácil é o trabalho dele ser lido e citado de novo. Saber disso é libertador para quem está começando, porque te ajuda a olhar para as métricas com espírito crítico e não julgar a qualidade de uma pesquisa só pelo tamanho do nome na capa.

Agora, como é que a gente sobrevive a um mar de centenas ou milhares de artigos sem enlouquecer lendo um por um? É aí que entra a segunda curiosidade de hoje: o VOSviewer!

Se você está dando os primeiros passos na pesquisa, pensa no VOSviewer como um mapa estelar da ciência. Ele é um programa gratuito onde você joga os dados baixados de uma base de artigos e, em poucos segundos, ele desenha uma rede cheia de bolinhas coloridas ligadas por linhas. Cada bolinha pode ser uma palavra-chave ou um autor. Quanto maior a bolinha, mais importante ou frequente ela é; quanto mais perto duas bolinhas estão, mais elas conversam entre si. Em vez de encarar uma planilha gigante e sem graça, você bate o olho na tela e já enxerga na hora quais são os assuntos mais quentes e quem está trabalhando junto na sua área!

Viu só? Explorar os dados da ciência não precisa ser nenhum bicho de sete cabeças — é quase como decifrar um mapa do tesouro com as ferramentas certas. Se esse episódio te ajudou a enxergar a pesquisa de um jeito diferente, compartilha com aquele colega de laboratório ou da turma que está sofrendo com a revisão de literatura.

A gente se encontra na próxima semana com mais redes, métricas e histórias dos bastidores da ciência. Eu sou o Juan e esse foi o Guerra nas Bases dessa semana.
```

---
## 🎚️ Etapa 5: Edição e Mixagem de Áudio (Clipchamp)
Após gerar a narração na ElevenLabs, o áudio foi finalizado e editado no Clipchamp, adicionando trilha sonora de fundo, transições suaves e ajuste de volume (ducking) para manter a voz clara e em destaque.

### Processo realizado:
1. Importação da faixa de narração gerada na ElevenLabs.
2. Inserção de trilha sonora de fundo (background music) com controle de volume e fade in/out na abertura e no encerramento.
3. Exportação do arquivo final editado e salvamento em output/ElevenLabs_podcast_editado.MP3.

---
Desenvolvido como parte do desafio de IA Generativa da [DIO.me](https://www.dio.me/).

⌨️ com 💜 por [Juan briceno](https://github.com/juanfisicobr)
