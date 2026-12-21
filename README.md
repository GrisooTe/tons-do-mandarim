# Tons do mandarim

Site experimental e gratuito para brasileiros praticarem os quatro tons do mandarim.
Tem três lições curtas em português e um treino de ouvido com resposta na hora.
O treino tira as setas e as cores aos poucos, em três níveis.

Não tem login e não coleta dados. O progresso fica só no navegador de quem usa (localStorage).

## Como está organizado

- `index.html`: o site inteiro (HTML, CSS e JavaScript num arquivo só, sem etapa de build).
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

Chaves usadas: `ma`, `ba`, `yi`, `wu`, `shi`, `tang`, `fei`, `mi`, `tu`, `qi` (cada uma de 1 a 4) e `nihao`.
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

Esta lista fica só aqui no repositório. No rodapé do site, "Para professores e revisores" liga as marcas de revisão na página e aponta para esta seção.

## Privacidade

O site não usa cookies, análise de acesso nem serviços de terceiros: a fonte é servida pelo próprio site.
O progresso do treino fica no `localStorage` do navegador. O GitHub Pages, que hospeda o site, pode registrar dados técnicos de acesso.
Se um dia entrar um formulário ou uma ferramenta de análise, o texto de privacidade no rodapé precisa ser atualizado.

## Pendências que dependem do autor

- Completar o bloco "Sobre o projeto" do rodapé com o nome de quem fez, curso ou instituição, orientação e quem revisou o chinês.
- Decidir se as consoantes (zh, ch, sh, j, q, x, r) entram no site ou se ele fica só com os tons.
