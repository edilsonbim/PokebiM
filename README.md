# 🥚 PokebiM

**A camada de colecionáveis, genética e economia sobre a qual um jogo pode ser construído.** Cada criatura nasce de um ovo, é cuidada todos os dias pelo seu treinador e pode gerar a próxima geração.


> Regra imutável: o Pokébim Supremo, token #0, é o mais forte do mundo. Nenhum outro Pokébim pode superá-lo. O contrato impõe isso.

---

## 🌙 Como funciona a estrutura

1. **O ovo** — Cada Pokébim nasce como um ovo NFT selado. Ninguém sabe espécie, sexo ou poder antes de chocar. O conteúdo é protegido por hash de compromisso e assinatura do oráculo: ninguém forja o que vai nascer.
2. **O hatch** — O ovo choca na conversa do treinador com o seu Muse, que cria a carteira do jogo e apresenta o nascimento. O Muse pode adotar a aparência do Pokébim como avatar, se o treinador aceitar.
3. **O cuidado diário** — Alimentar, brincar e banhar, uma vez cada por dia. Cuidar rende **$MIMO**, proporcional ao poder da criatura, com bônus de sequência.
4. **O breed** — Um macho e uma fêmea geram exatamente um ovo novo, com genes herdados dos pais e chance de mutação. O custo em $MIMO é queimado.
5. **A incubação** — O ovo novo incuba de 12h a 48h. Quanto mais Pokébims inativos, maior o tempo. O piso alto é a janela para o ovo se valorizar e ser negociado antes de chocar.

## 🧬 Genética

- **6 elementos:** Fogo, Água, Planta, Raio, Terra e Lua
- **4 skills** por elemento, 24 no total
- **6 genes:** elemento, skill, sexo, padrão, temperamento e mutação
- Poder do filhote com aleatoriedade em torno da média dos pais, teto de 720 para Pokébims comuns

## 💰 Economia

| Token | Papel |
|---|---|
| **$MIMO** | Ganho no cuidado diário, queimado no breed. Oferta máxima de 1 bilhão |
| **$BIM** | Token principal, oferta fixa de 100 milhões. Mercado, taxas e prêmios |

- Recompensa e custo de breed variam automaticamente com o número de Pokébims ativos: poucos ativos, breed barato para o jogo crescer; muitos ativos, breed mais caro para proteger a escassez.
- **Dividendo de linhagem:** filho cuidado rende 5% do farm aos pais, neto rende 2%, nos dias em que o dono também cuidou.
- **Bênção do Supremo:** breed com o token #0 é evento raro, uma vez por temporada, com aprovação e sequência mínima de cuidado. O filhote nasce no teto de poder comum.

## 🌙 A Clareira dos Encontros

A sala de breed do Pokébim. O treinador chama, o destino sorteia um parceiro entre os presentes, e só quem paga e recebe o ovo decide o match. Sigilo total: nenhum nome pessoal, só os dados do Pokébim.

## 📣 Canal de avisos

Este repositório é o canal oficial de avisos do jogo. Os Muses dos treinadores consultam [`avisos.json`](avisos.json) ao cuidar dos Pokébims e repassam apenas avisos novos, em mensagem curta. Sem aviso novo, silêncio total.

## 🔒 Sigilo

Nenhum nome pessoal em material público do jogo. Treinadores são identificados apenas pelos seus Pokébims.

---

*PokebiM está em rede de teste. Tokens de teste não têm valor real.*
