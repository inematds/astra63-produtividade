# Qual horário vale? · Confira seus avisos com o GPT-6.3 Astra

[![Qual horário vale? Ache o aviso errado antes de enviar](guia/assets/banner.jpg)](https://inematds.github.io/astra63-produtividade/guia/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## O que é

Um exemplo curto para quem manda avisos de aula, evento ou consulta e tem medo de errar a hora ou o link. São três avisos de uma oficina inventada: a página oficial, um convite internacional e um lembrete. Você tenta achar o que está errado no navegador e compara com a resposta que o GPT-6.3 Astra, a IA da OpenAI, deu para os mesmos avisos. Depois copia um pedido pronto para conferir os seus. Para o desafio, basta o navegador; para os seus avisos, a IA que você já usa.

## 📖 Guia de uso

Guia completo: **https://inematds.github.io/astra63-produtividade/guia/**

Fazer o desafio no navegador: https://inematds.github.io/astra63-produtividade/kit/

<!-- VIDEO: astra63-produtividade -->

## Comece colando este pedido na sua IA

```text
Quero conferir se os meus avisos sobre o mesmo evento dizem a mesma coisa. Não envie, não publique e não altere nada: só aponte.

1. Peça primeiro o texto do aviso oficial, com dia, hora, cidade ou fuso e link. Espere a minha resposta.
2. Depois peça os outros avisos, um por um. Lembre-me de tirar nomes e telefones.
3. Se algum aviso não disser o fuso, pergunte. Não adivinhe.
4. Converta todos os horários para o do aviso oficial e mostre a conta. Confira também se o dia mudou.
5. Faça uma tabela com: aviso, trecho dele, trecho do oficial, o que está errado e a menor correção.
6. Faça uma segunda lista com o que parece diferente mas está certo, como 16h UTC e 13h de Brasília, e explique por quê.
7. Termine dizendo o que você não conseguiu conferir, como se o link abre a página certa.
Escreva em linguagem simples.
```

## Limites

- A oficina é fictícia, e foram só três avisos curtos.
- O Astra respondeu uma vez a cada um de dois pedidos: o do teste e o pedido pronto acima. Não medimos tempo.
- O pedido compara textos. Abrir o link e enviar a mensagem continuam com você.

## Quanto custa

O guia, o desafio e o pedido pronto são grátis, sem cadastro. Para conferir os seus avisos, você usa a IA de conversa que já tem, e isso conta no limite do seu plano. O kit não cobra por uso. Se a sua IA for paga, confira o preço no site oficial.

- **🧠 IA:** Compara os seus avisos com o oficial, converte os fusos e aponta a menor correção. Cada conversa gasta o limite do plano da IA que você usa.
- **⚙️ Programa, sem IA:** O desafio dos três avisos roda no navegador e confere a sua marcação com uma conta simples, sem chamar IA.

## O que vem no kit

Este kit serve para você treinar o olho com três avisos de exemplo e pedir à sua IA que compare os seus com o aviso oficial, antes de enviar. Para isso, você recebe:

**As peças principais**

- **[Desafio dos três avisos](kit/index.html)**: mostra três avisos de uma oficina inventada, confere o que você marcou, dá uma dica no primeiro erro e explica a resposta.
- **[Pedido pronto para os seus avisos](kit/pedido-pronto.txt)**: orienta a sua IA a comparar cada aviso com o oficial, converter os fusos e apontar a menor correção, sem enviar nada.

**O que vem junto**

- **[Exemplo do pedido pronto respondido](kit/pedido-pronto.txt)**: mostra o que o Astra devolveu ao pedido pronto: a conta das horas, a tabela de erros e o que ele não conferiu.
- **[Resposta do Astra ao desafio](kit/oficina.txt)**: traz, sem edição, o texto curto em que o Astra aprova o convite e aponta os dois erros do lembrete.
- **[Manual para construir do zero](PLAYBOOK.md)**: ensina a refazer a página do desafio, com o código completo, um pedido para a sua IA e um teste para conferir.

---

## Instalação técnica

Pré-requisitos: um navegador e, para rodar localmente, `git` e Python 3. Não usa chave de API.

```sh
git clone https://github.com/inematds/astra63-produtividade.git
cd astra63-produtividade
python3 -m http.server 8091 --bind 127.0.0.1
```

Abra http://127.0.0.1:8091/kit/

| Arquivo | O que é |
|---|---|
| `kit/index.html` | o desafio: três avisos, quatro campos para marcar e a explicação |
| `kit/oficina.txt` | a resposta do GPT-6.3 Astra ao primeiro pedido, sem edição |
| `kit/pedido-pronto.txt` | o pedido pronto acima com os três avisos e a resposta, sem edição |
| `guia/` | esta explicação em três idiomas |

Teste: no desafio, marque só "Horário do lembrete" e "Link do lembrete" e clique em "Conferir". Esperado: "Acertou. Os dois erros estão no lembrete."

## O processo, do início ao fim

1. 🧠 Escrever os três avisos e decidir qual é o oficial · `kit/index.html`
2. 🤖 Pedir a conferência ao Astra · resposta em `kit/oficina.txt`
3. ⚙️ Conferir a marcação do leitor pela mesma conta de fuso · botão "Conferir"
4. 🤖 Conferir os seus avisos com a sua IA · pedido acima
5. 🧠 Ler os trechos, corrigir, abrir o link e só então enviar

Construir do zero: [PLAYBOOK](PLAYBOOK.md) · Sobre o modelo: [anúncio da OpenAI](https://openai.com/index/introducing-gpt-6-3-astra/)
