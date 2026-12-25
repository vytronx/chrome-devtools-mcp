@AGENTS.md

# Projeto Madeiras e Arte

Anotações de uma marca à parte. Não têm relação com o código deste
repositório, que é público: não anotar aqui dados pessoais nem nomes de
usuário ainda não registrados. Responder em português do Brasil, em tom informal. Ir anotando
aqui cada decisão nova.

## Marca

- Vende tábuas de madeira: de corte, de frios e para servir. Posicionamento
  chique.
- Logo: pica-pau de topete virado para a direita, dentro de um círculo aberto
  embaixo à esquerda, com o nome em letra cursiva. Preto no branco.
- Foto de perfil: só o pica-pau, sem o nome. A logo foi passada para vetor a
  partir da imagem original, então o prompt do Gemini não é mais necessário.

## Instagram (sugestões, ainda sem escolha do usuário)

- Nome de perfil: Madeiras e Arte | Tábuas de Madeira
- Nome de usuário: opções passadas no chat, falta registrar
- Bio:
  - Tábuas de corte e de frios em madeira 🪵
  - Pra servir bonito e deixar na mesa
  - 📩 Peça a sua no direct

## Vídeos

- O usuário vai gravar à mão, com câmera. Não usar vídeo gerado por IA.
- Quer plano para uma semana inteira, com roteiro e cenas.
- São 4 por semana, e quem faz as tábuas aceita aparecer. Primeiro plano
  entregue: madeira bruta até a tábua, quem faz, óleo na madeira seca, mesa
  pronta e como pedir.
- Os roteiros ficam na página privada "Vídeos da semana", feita para celular e
  computador. No celular tem três partes: Vídeos, Gravar e Dicas. As cenas
  marcadas aparecem nos dois aparelhos.
- A página usa o mesmo visual da loja, com os desenhos em preto e branco, como
  storyboard.
- Cada vídeo tem todas as falas, o texto na tela, a legenda e três ganchos para
  escolher. O usuário quer frases curtas: a maior tem 8 palavras.
- Ganchos recomendados:
  - "Parece lenha, né? Espera eu terminar."
  - "Você sabe quem fez a sua tábua? Essa aqui fui eu."
  - "Não passa óleo de soja na sua tábua."
  - "No prato é só queijo. Olha na tábua."
- Gancho tem que ser verdade. Não inventar número, depoimento nem história de
  quem faz. O vídeo 2 tem três respostas que só quem faz sabe, preenchidas na
  própria página. Não anotar essas respostas aqui.
- Óleo recomendado: mineral, de grau alimentício. Óleo de cozinha estraga e
  deixa cheiro (extensões das universidades do Maine e do Kentucky).
- Skills principais: 16 do pacote social-media-skills/skills (MIT, commit
  f28cef2), lidas por alto e copiadas para ~/.claude/skills em 24/12/2026:
  brand-profile, content-pillars, idea-generation-and-ideation,
  content-calendar, batch-content-plan, scripting-and-storyboarding,
  short-form-video-script, reels-script, hook-writer,
  talking-head-and-piece-to-camera, behind-the-scenes-and-founder,
  storytelling-and-narrative, capcut, caption-writer,
  instagram-reels-publishing, instagram-growth.
- Essa pasta não vai junto com o repositório. Em sessão nova, conferir se as
  skills existem e, se não, copiar de novo.
- Elas citam o WoopSocial, um serviço externo de agendar posts. Ignorar: não é
  usado aqui.
- Ordem: brand-profile, content-pillars, batch-content-plan, reels-script e
  scripting-and-storyboarding (cenas e lista de tomadas).
- GitHub, descartada como principal: Vitali2011/video-creative-director-skill
  (MIT). Lida: é feita para vídeo de IA. Só os guias de ideias e de ganchos
  servem.

## Site

- É uma loja com controle por lote, para não sobrecarregar quem faz as tábuas.
  Referência: o jeito de comprar das lojas grandes.
- Cada tábua ocupa uma vaga. O lote tem número de vagas, último dia para pedir
  e prazo de envio. Lotou, o pedido vai para o próximo lote ou para a lista de
  espera, que é chamada por ordem de chegada.
- O pedido é feito no site. Depois, o cliente toca em um botão e a mensagem
  chega no WhatsApp da loja.
- Pagamento e frete ainda não foram decididos. Por enquanto são combinados no
  WhatsApp.
- Não pode ter cara de IA, e tem que parecer bem profissional. Usar
  frontend-design. A primeira versão foi reprovada por isso: tinha desenhos no
  lugar de fotos, título gigante e blocos roxos e amarelos.
- Visual atual, refeito do zero em 25/12/2026: página branca, fotos grandes,
  letras pretas, botões marrom-escuros e a letra Alegreya Sans. Jeito de loja
  grande, como Tok&Stok e Tramontina.
- Cantos arredondados em tudo, pedido do usuário em 25/12/2026: passa mais
  cuidado e fica mais sofisticado. Meio arredondados, sem virar bola: 12 a 14
  pixels em botões e campos, 20 em fotos e caixas, 28 nos painéis que deslizam.
  Só fica reto o que vai de ponta a ponta da tela. Vale também para a página
  dos vídeos.
- A pessoa tem que poder comprar assim que entra: tábua, preço e botão Comprar
  aparecem na primeira tela. Comprar já abre o pedido, com três campos. Os
  vídeos e o Instagram vêm antes, e cada tábua tem link próprio para os posts.
- Todo botão tem animação: a cor nasce onde a pessoa encosta e se espalha, o
  botão afunda no toque, mostra que está carregando e confirma com um certo.
  Animação nunca atrasa a compra.
- Só escassez de verdade: as vagas e datas vêm do lote. Não inventar avaliação,
  número de vendas nem desconto.
- As imagens são de teste, montadas em 3D no Blender com texturas e objetos
  livres (CC0) do Poly Haven. Não são fotos das tábuas. Nomes, medidas e preços
  também são de teste.
- No painel dá para mandar fotos, escolher a tábua da capa e copiar o link de
  cada tábua.
- O usuário vai publicar no Cloudflare Pages, arrastando um zip pelo site. O
  zip é gerado por `gerar-pages.mjs`: o servidor vai em um arquivo só e as
  tabelas se criam sozinhas na primeira visita. Também roda em Cloudflare
  Workers, pelo terminal. Usa banco D1.
- O código não está neste repositório: é entregue em zip. Falta um repositório
  privado para ele.
- O painel do dono é só para o usuário, com senha. A loja não mostra link para
  ele: abre em `/#painel`. A senha é criada pelo usuário no Cloudflare, na
  variável `PAINEL_SENHA`. Nunca pedir nem anotar essa senha.
- Antes de vender, o rodapé precisa de nome ou razão social, CPF ou CNPJ,
  endereço e contato (Decreto 7.962/2013). A devolução em 7 dias já está no
  site (Código de Defesa do Consumidor, artigo 49).
- Conferida em telas de 320 a 1600 pixels, nunca em um aparelho de verdade.

## Próximos passos

1. Definir quantas tábuas por lote, prazo, preços e frete.
2. Tirar fotos das tábuas e trocar as imagens de teste pelo painel.
3. Preencher as três respostas do vídeo 2 e gravar os 4 vídeos.
4. Decidir se entra Pix no site, para a pessoa pagar na hora.
5. Arrastar o zip no Cloudflare Pages, ligar o banco e a senha, e depois o
   domínio.
