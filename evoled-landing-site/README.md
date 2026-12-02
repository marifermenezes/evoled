# EvoLED — Landing Page

Site estático (1 arquivo HTML, sem dependências de servidor) da EvoLED — recuperação de faróis LED.

## Como publicar no GitHub Pages

1. Crie um repositório novo no GitHub (ex: `evoled-site`).
2. Suba este arquivo `index.html` (e este `README.md`, se quiser) para a raiz do repositório.
3. No repositório, vá em **Settings → Pages**.
4. Em "Source", escolha a branch `main` e a pasta `/ (root)`. Salve.
5. Em alguns minutos o site estará no ar em `https://SEU-USUARIO.github.io/evoled-site/`.

Você também pode arrastar o `index.html` em serviços como Netlify ou Vercel (drag and drop) para publicar na hora, se preferir não usar o GitHub Pages.

## Como trocar o WhatsApp e o Instagram

Abra o `index.html` em qualquer editor de texto, procure por `<script>` perto do fim do arquivo e troque estas duas linhas:

```js
var WHATSAPP = "5534000000000"; // troque pelo número real, só dígitos com DDI+DDD, ex: 5534991234567
var INSTAGRAM = "evoled";       // troque pelo @ do Instagram
```

Todos os botões de WhatsApp (nav, hero, faixa de marca, rodapé) e o link do Instagram são atualizados automaticamente a partir dessas duas linhas.

## Como trocar as fotos de "antes e depois"

Procure por `ba-ph` no HTML — são 4 blocos tracejados com os textos "Foto antes" / "Foto depois". Troque cada `<div class="ba-ph">...</div>` por uma tag `<img src="..." alt="...">` apontando para suas fotos reais (hospedadas no próprio repositório, em uma pasta `img/`, por exemplo).

## Formulário de contato

O botão "Enviar" do rodapé abre o aplicativo de e-mail do visitante com a mensagem já preenchida (via `mailto:`), endereçada para `contato@evoled.com.br`. Troque esse e-mail no `<script>` final do arquivo, na linha que começa com `window.location.href = "mailto:..."`, se quiser usar outro endereço. Para um formulário que envia de verdade sem abrir o e-mail do visitante, seria necessário um serviço de formulário (ex: Formspree) ou um backend — posso ajudar a configurar isso se quiser.

## Fonte

A tipografia usa Google Fonts (Chakra Petch + Inter), carregada via link no `<head>` — funciona normalmente com o site publicado, só precisa de internet para carregar as fontes.
