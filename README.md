# After Cristian: convite (site estático para a Vercel)

Arquivos:

- `index.html`: o convite, com os links de mapa, agenda, Pix e WhatsApp, e as tags de compartilhamento (Open Graph e Twitter).
- `og.jpg`: imagem de 1200×630 que aparece quando o link é compartilhado no WhatsApp, Instagram, Telegram, etc.
- `favicon.svg`: ícone da aba.
- `vercel.json`: URLs limpas e cache da imagem.

Não há build: a Vercel serve os arquivos como estão.

## Publicar pela CLI

```bash
npm i -g vercel        # se ainda não tiver
cd after-cristian
vercel login
vercel --prod
```

Na primeira execução, a CLI faz algumas perguntas:

- Set up and deploy? **Y**
- Which scope? **alncris2's projects**
- Link to existing project? **N**
- Project name: **after-cristian**
- In which directory is your code located? **./**
- Ela não detecta framework (é HTML puro). Aceite o padrão, sem alterar as configurações.

## Se o nome after-cristian não estiver livre

As tags de compartilhamento apontam para `https://after-cristian.vercel.app`. Se a Vercel der outro domínio ao projeto, troque esse endereço no `index.html` e rode `vercel --prod` de novo:

```bash
sed -i 's#https://after-cristian.vercel.app#https://SEU-DOMINIO#g' index.html
```

## Testar a prévia do link

- Abra `https://after-cristian.vercel.app/og.jpg` no navegador: a imagem precisa aparecer.
- Use https://www.opengraph.xyz ou o Sharing Debugger do Facebook para ver a prévia.
- O WhatsApp guarda a prévia em cache. Se você colou o link antes do deploy, mande com `?v=2` no final para forçar uma prévia nova.

## Trocar dados

O topo do `<script>` no `index.html` tem a chave Pix, o nome e a cidade do recebedor, o valor e o WhatsApp da confirmação.
