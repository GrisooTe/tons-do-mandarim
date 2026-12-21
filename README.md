# Mandarim para brasileiros

Site experimental e gratuito para brasileiros praticarem os quatro tons e as consoantes do mandarim.
O nome mudou de "Tons do mandarim" para "Mandarim para brasileiros" quando entraram as consoantes; o endereço do site e do repositório continua o mesmo.

- **Tons** (`index.html`): três lições curtas em português e um treino de ouvido com resposta na hora.
  O treino tira as setas e as cores aos poucos, em três níveis.
- **Consoantes** (`consoantes.html`): três lições sobre os sons do pinyin que mais confundem brasileiros
  (letras que não se leem como em português, sons com e sem sopro, os três tipos de chiado e o r),
  uma tabela com as 21 consoantes iniciais e um treino de ouvido por pares e trios de sílabas
  (b ou p, x/sh/s, r ou l). O treino começa com dicas nos botões e passa a só o pinyin
  depois de 8 acertos nas últimas 10.

Não tem login e não coleta dados. O progresso fica só no navegador de quem usa (localStorage).

## Como está organizado

- `index.html`: a página dos tons (HTML e JavaScript, sem etapa de build).
- `consoantes.html`: a página das consoantes, no mesmo formato.
- `estilo.css`: o visual das duas páginas (e da 404). Mudou aqui, muda no site inteiro.
- `404.html`: página que o GitHub Pages mostra quando o endereço não existe, com links para os dois módulos.

### Navegação

- A barra preta do topo mostra os módulos numerados (**1 Tons**, **2 Consoantes**); o módulo aberto fica em vermelho.
- As seções da página aberta ficam na mesma barra, no computador. No celular (até 900 px de largura), elas viram uma
  barra fixa embaixo, ao alcance do polegar, e os módulos continuam no topo.
- Cada lição tem uma etiqueta com o módulo e a posição (“Tons · Lição 2 de 3”) e termina num botão para a próxima.
- O rodapé tem o mapa do site com todas as lições e treinos das duas páginas.
- Para um módulo novo (por exemplo, vogais ou HSK 1): crie a página copiando a estrutura de `consoantes.html`,
  acrescente o link numerado em `.mods` em todas as páginas (inclusive `404.html`), no mapa do rodapé e no `sitemap.xml`.

- `audio/manifest.json`: liga cada sílaba aos arquivos de gravação.
- `audio/`: pasta para as gravações de falantes nativos.
- `fonts/`: a fonte Figtree (licença OFL, em `fonts/OFL.txt`), servida pelo próprio site para não depender do Google Fonts. Os caracteres chineses usam as fontes do aparelho.
- `og.png`: imagem de 1200 × 630 px que aparece quando o link é compartilhado.
- `robots.txt` e `sitemap.xml`: para os buscadores.

## Áudio

Enquanto não há gravações, o site usa a voz em chinês do próprio aparelho (síntese do navegador).
Ela é provisória e pode errar tons.

Para usar gravações reais, coloque os arquivos MP3 em `audio/` e liste-os no `audio/manifest.json`.
Cada chave é a sílaba sem acento seguida do número do tom. Uma lista com mais de um arquivo
alterna as vozes:

```json
{
  "ma1": ["ma1_voz1.mp3", "ma1_voz2.mp3"],
  "ma3": ["ma3_voz1.mp3", "ma3_voz2.mp3"],
  "nihao": ["nihao_voz1.mp3"]
}
```

Chaves usadas nos tons: `ma`, `ba`, `yi`, `wu`, `shi`, `tang`, `fei`, `mi`, `tu`, `qi` (cada uma de 1 a 4) e `nihao`.

Chaves usadas nas consoantes: `ba1`, `pa1`, `bao3`, `pao3`, `da4`, `ta4`, `di1`, `ti1`, `ge1`, `ke1`, `gu3`, `ku3`,
`zi1`, `zi4`, `ci2`, `ci4`, `zhi1`, `chi1`, `chi2`, `ji1`, `qi1`, `qi2`, `jian1`, `qian1`, `xi1`, `xi4`, `shi1`, `shi4`,
`si1`, `si4`, `ju3`, `zhu3`, `zu3`, `xu4`, `shu4`, `su4`, `xiao3`, `shao3`, `sao3`, `ru4`, `lu4`, `rou4`, `lou4`,
`ran2`, `lan2`, `rao2`, `lao2`, `he1`, `re4`, `ma1`, `fei1`, `ni3`, `lai2`, `kan4`, `hao3`.
As duas páginas leem o mesmo manifesto, então uma gravação de `shi1` serve para as duas.
Uma sílaba sem gravação continua usando a voz do aparelho.

## Publicar com GitHub Pages

1. No repositório, abra **Settings > Pages**.
2. Em **Source**, escolha **Deploy from a branch**, a branch `main` e a pasta `/ (root)`.
3. Depois de um ou dois minutos, o site fica em `https://SEU-USUARIO.github.io/NOME-DO-REPOSITORIO/`.

No plano gratuito do GitHub, o Pages só funciona com repositório público.

## O que ainda precisa de revisão por falante nativo

- Todo o áudio (hoje provisório).
- As descrições dos tons em português ("hein?", "dando uma ordem").
- O texto sobre verbos e partículas.
- A apresentação de nǐ hǎo / ní hǎo (o rascunho original trazia "Ní hão").
- Os 40 caracteres do treino, seus pinyin e sentidos.
- Garantir que as sílabas do treino não coincidam com as do teste de percepção do TCC.
- Consoantes: as comparações com sons do português (“ts de pizza”, “rr de carro no Rio”, “j de já dobrado”).
  Elas variam de região para região no Brasil e precisam ser conferidas.
- Consoantes: a explicação do “i” depois de z, c, s, zh, ch, sh e r, e a do r.
- Consoantes: as 55 sílabas da página, seus caracteres e sentidos (a voz do aparelho pode ler errado
  caracteres com mais de uma leitura, como 少 shǎo/shào).
- Consoantes: se os pares e trios do treino são os melhores contrastes para brasileiros.

Esta lista fica só aqui no repositório. No rodapé do site, "Para professores e revisores" liga as marcas de revisão na página e aponta para esta seção.

## Privacidade

O site não usa cookies, análise de acesso nem serviços de terceiros: a fonte é servida pelo próprio site.
O progresso do treino fica no `localStorage` do navegador. O GitHub Pages, que hospeda o site, pode registrar dados técnicos de acesso.
Se um dia entrar um formulário ou uma ferramenta de análise, o texto de privacidade no rodapé precisa ser atualizado.

## Pendências que dependem do autor

- Completar o bloco "Sobre o projeto" do rodapé com o nome de quem fez, curso ou instituição, orientação e quem revisou o chinês.
- Decidir se as vogais difíceis (ü, e, o -i abafado, finais -n e -ng) ganham uma página como a das consoantes.
