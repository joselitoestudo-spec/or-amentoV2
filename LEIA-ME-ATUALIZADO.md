# Passo a passo (versão pré-compilada — mais confiável)

Essa versão foi **pré-compilada** aqui do meu lado: o app inteiro (React + ícones)
virou um único arquivo `bundle.js` já pronto pra rodar, e o visual virou um
`styles.css` já gerado. Não depende de nada carregando de fora na hora de abrir —
isso deve resolver o problema de ficar travado em "Carregando sistema...".

**8 arquivos, todos soltos, sem pasta nenhuma:**
`index.html`, `bundle.js`, `styles.css`, `manifest.json`, `sw.js`,
`icon-192.png`, `icon-512.png`, `icon-maskable-512.png`

---

## Se você já tem o repositório `orcamentos-eletricista` criado

1. Vá no repositório → **Add file → Upload files**.
2. Extraia este zip e selecione os 8 arquivos de uma vez.
3. Suba — isso vai **substituir** os arquivos antigos (`app.jsx`, `index.html` etc.)
   pelos novos. Tudo bem, é o esperado.
4. **Commit changes**.
5. Espere 1 minuto.

## Se está começando do zero

Siga o `COMECE-DO-ZERO.md` que te passei antes (criar repositório sem acento,
ativar Pages), só que subindo estes 8 arquivos no lugar dos de antes.

---

## Antes de testar: limpe o cache do navegador

Como você já tentou abrir o link antes e pode ter ficado alguma coisa velha
guardada:

1. Chrome → toca no **cadeado/ícone de site** ao lado do link
2. **Configurações do site** → **Excluir dados do site** / **Limpar e redefinir**
3. Feche a aba e abra o link de novo

## Testar

Abra `https://SEU-USUARIO.github.io/orcamentos-eletricista/` — deve carregar o
app direto. Se por acaso não carregar em até 6 segundos, uma mensagem vai
aparecer avisando (em vez de ficar girando pra sempre sem explicação) — nesse
caso, me manda um print.

Depois de confirmar que carrega, aí sim volta pro **pwabuilder.com** com esse
mesmo link pra gerar o `.apk`.
