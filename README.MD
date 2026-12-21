<p align="center">
<img 
    src="./assets/cover.jpeg"
    width="300"
/>
</p>

<p align="center">
<a href="https://dio.me/">
    <img 
        src="https://img.shields.io/badge/DIO-Code_The_Future-28DA77?logo=youtube" 
        alt="DIO - Code The Future">
</a>
<a href="https://dio.me/">
<img 
    src="https://img.shields.io/badge/🔴_LIVE_CODE-FF5E72" 
    alt="🔴 LIVE CODE">
</a>
</p>

<p align="center">
    preview do podcast
</p>

<div align="center">
    <audio src="output/podcast_editado.MP3" controls title="Podcast editado"></audio>
</div>
# 🎙️ Guerra nas Bases — Podcast Gerado por IA

Este repositório documenta o desafio da [DIO.me](https://www.dio.me/) focado em engenharia de prompt para a criação completa de um podcast utilizando Inteligência Artificial Generativa.

O projeto foi adaptado para o universo da **Bibliometria e Pesquisa Acadêmica**, unindo divulgação científica, cultura pop e ferramentas práticas de mapeamento da ciência.

---

## 📌 Sobre o Podcast

- **Nome:** Guerra nas Bases
- **Subtítulo:** Redes, métricas e o despertar da ciência
- **Apresentador:** Juan
- **Público-alvo:** Iniciantes na pesquisa acadêmica (estudantes de graduação e pós-graduação começando a mapear a literatura).
- **Duração estimada:** 3 a 4 minutos.

---

## 🛠️ Ferramentas Utilizadas

- **Roteiro, Nome e Engenharia de Prompt:** Gemini
- **Geração de Capa:** Nano Banana / Midjourney (prompts adaptados para ambos)
- **Versionamento:** GitHub

---

## 📂 Estrutura do Repositório

```text
prompts-for-podcast-generate-by-ia/
├── assets/
│   └── capa-guerra-nas-bases.png   # (Adicione aqui a capa gerada)
├── prompts/
│   ├── 01-nome-podcast.md
│   ├── 02-roteiro-episodio.md
│   └── 03-capa-podcast.md
└── README.md
```

---

## 1️⃣ Etapa 1: Criação do Nome do Podcast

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
1. **A Sociedade da Citação** — *A jornada pelos dados da pesquisa acadêmica* *(O Senhor dos Anéis)*
2. **Guerra nas Bases** — *Redes, métricas e o despertar da ciência* *(Guerra nas Estrelas)* ✅ **Escolhido**
3. **As Relíquias da Citação** — *Ferramentas e segredos do mapeamento científico* *(Harry Potter)*
4. **O Retorno do Índice** — *Tendências e debates na publicação científica* *(O Senhor dos Anéis / Guerra nas Estrelas)*
5. **O Cálice de Dados** — *Estatística aplicada e bastidores da pesquisa* *(Harry Potter)*

---

## 2️⃣ Etapa 2: Roteiro do Episódio 01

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

### Saída Gerada (Roteiro Completo)

**[INTRODUÇÃO]**  
*(Música de fundo épica e acelerada, com leve toque eletrônico, diminuindo o volume quando a voz entra)*

"Ei, pesquisador! Juan aqui! Você já parou para pensar que, enquanto você dorme, existe uma verdadeira batalha silenciosa acontecendo por trás de cada artigo científico publicado no mundo? Pois é! Quem é citado? Quem fica esquecido no lado sombrio das bases de dados? Será que os números realmente contam toda a história da ciência? Hoje a gente vai desvendar um efeito misterioso que deixa uns autores gigantes e outros invisíveis, e ainda te mostrar uma ferramenta gratuita que transforma montanhas de artigos em mapas dignos de ficção científica. Então já pega o seu café, ajusta o fone e bora pro episódio!"

**[CURIOSIDADE 1]**  
*(Transição sonora rápida)*

"Vamos direto para a nossa primeira curiosidade: você já ouviu falar no **Efeito Mateus** na ciência? Não, não tem nada a ver com nenhum personagem de série — o nome vem de uma ideia bem antiga sobre como 'a quem muito tem, mais será dado'. Na pesquisa acadêmica, isso acontece o tempo todo!

Imagina dois pesquisadores que chegam à mesma descoberta incrível, na mesma época. Um já é super famoso, cheio de prêmios e com milhares de citações. O outro está começando agora. Adivinha quem vai levar a maior parte do crédito e das citações? Quase sempre o que já é famoso! É como uma bola de neve: quanto mais conhecido o autor, mais fácil é o trabalho dele ser lido e citado de novo. Saber disso é libertador para quem está começando, porque te ajuda a olhar para as métricas com espírito crítico e não julgar a qualidade de uma pesquisa só pelo tamanho do nome na capa."

**[CURIOSIDADE 2]**  
*(Transição sonora leve e curiosa)*

"Agora, como é que a gente sobrevive a um mar de centenas ou milhares de artigos sem enlouquecer lendo um por um? É aí que entra a segunda curiosidade de hoje: o **VOSviewer**!

Se você está dando os primeiros passos na pesquisa, pensa no VOSviewer como um mapa estelar da ciência. Ele é um programa gratuito onde você joga os dados baixados de uma base de artigos e, em poucos segundos, ele desenha uma rede cheia de bolinhas coloridas ligadas por linhas. Cada bolinha pode ser uma palavra-chave ou um autor. Quanto maior a bolinha, mais importante ou frequente ela é; quanto mais perto duas bolinhas estão, mais elas conversam entre si. Em vez de encarar uma planilha gigante e sem graça, você bate o olho na tela e já enxerga na hora quais são os assuntos mais quentes e quem está trabalhando junto na sua área!"

**[FINALIZAÇÃO]**  
*(A música de fundo sobe levemente em tom animado e descontraído)*

"Viu só? Explorar os dados da ciência não precisa ser nenhum bicho de sete cabeças — é quase como decifrar um mapa do tesouro com as ferramentas certas. Se esse episódio te ajudou a enxergar a pesquisa de um jeito diferente, compartilha com aquele colega de laboratório ou da turma que está sofrendo com a revisão de literatura. 

A gente se encontra na próxima semana com mais redes, métricas e histórias dos bastidores da ciência. Eu sou o Juan e esse foi o Guerra nas Bases dessa semana."

*(Trilha final sobe por 3 segundos e encerra)*

---

## 3️⃣ Etapa 3: Prompts para a Capa do Podcast

### Versão para Nano Banana (Linguagem Natural)

**Opção 1 — Fotorrealista e Cinematográfica:**
```text
A square 1:1 podcast cover illustration of a smiling researcher podcaster sitting in front of a studio microphone. In the background, glowing holographic network graphs and constellation nodes of scientific citations float in a deep space nebula atmosphere inspired by sci-fi. Shot with camera settings f/8, 1/100s, ISO 100, complex backlighting with blue and warm amber rim light, dynamic cinematic lighting, global illumination, realistic colors, photorealistic, ultra detailed.
```

**Opção 2 — Retro / Pixel Art Isométrico:**
```text
A square 1:1 retro pixel art podcast cover. Isometric cube diorama of a sci-fi scholar character as a podcaster with a studio microphone inside a cozy futuristic desk setup displaying glowing network maps and data cubes. Down angle view, 8-bit game style, retro sprites, limited Game Boy color palette.
```

### Versão Original para Midjourney (com flags)

**Opção 1 — Fotorrealista e Cinematográfica:**
```text
a smiling researcher podcaster sitting in front of a studio microphone, glowing holographic network graphs and constellation nodes of scientific citations floating in the background, deep space nebula atmosphere inspired by sci-fi, camera settings f/ 8, 1/ 100s, ISO 100, complex lighting, backlighting, blue and warm amber rim light, dynamic cinematic lighting, global illumination, ultra-high resolution, realistic filter of real colors, photo processing in 16K, cinematic, photorealistic, hyperrealistic, ultra realistic photography, ultra detailed --ar 1:1 --v 5.2
```

**Opção 2 — Retro / Pixel Art Isométrico:**
```text
create a sci-fi scholar character as podcaster with a studio microphone inside a cozy futuristic desk setup displaying glowing network maps and data cubes, retro style, isometric, cube, game style, low resolution, down angle, game boy colors, 8 bits, retro sprites --ar 1:1 --v 5.2
```

---

## 🚀 Como Submeter / Reproduzir

1. Faça o fork deste repositório.
2. Gere a imagem da capa utilizando um dos prompts da Etapa 3 e salve na pasta `assets/`.
3. *(Opcional)* Transforme o roteiro da Etapa 2 em áudio usando ferramentas como **ElevenLabs** ou **NotebookLM**.
4. Faça o commit e envie o link do repositório na plataforma da DIO.me.

---

Desenvolvido como parte do desafio de IA Generativa da [DIO.me](https://www.dio.me/).

⌨️ com 💜 por [Juan briceno](https://github.com/juanfisicobr)
