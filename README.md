# Marquinho — Lavagens Leves e Pesadas

Site do **Marquinho Lavagens**, um lava-rápido em Mairinque/SP que lava de moto a carreta.

🔗 **No ar:** https://marquinho.lindolfoo.com.br

O site tem um objetivo: fazer o cliente chamar no WhatsApp. Cada botão abre uma conversa com a mensagem pronta, já dizendo o tipo de veículo e pedindo o modelo. Isso evita confusão de preço, como agendar o valor de moto e chegar com um carro.

## O que tem na página

- **Início:** vídeo de fundo do lava-rápido, apresentação e botão de agendamento
- **Tabela de valores:** quatro cards (moto, carro pequeno, médio e grande), cada um com o próprio botão de WhatsApp
- **Linha pesada:** caminhões, carretas, ônibus e vans, com orçamento pelo WhatsApp e um caminhão desenhado em animação
- **Estética automotiva:** vitrificação, polimento e higienização, com orçamento pelo WhatsApp
- **Trabalhos recentes:** carrossel com fotos reais do Instagram do Marquinho, usadas com autorização dele
- **Avaliação:** botão para o cliente avaliar o lava-rápido no Google
- **Como funciona:** chamar, combinar o horário e retirar o veículo
- **Frotas:** atendimento recorrente para transportadoras e empresas da região
- **Onde estamos:** mapa, horário e botões de agendar, ligar e Instagram

## Detalhes técnicos

- HTML, CSS e JavaScript puros, num único `index.html`, sem framework nem build
- **Tema escuro e claro:** abre no escuro, e a escolha fica salva no navegador (`localStorage`)
- **Animações de linha** (stroke-dash em SVG) que desenham os veículos. Ficam desligadas para quem ativou "reduzir movimento" no sistema
- **Carrossel com `scroll-snap`:** 3 fotos no computador, 2 no tablet, 1 no celular. Funciona com arrasto, setas na tela e setas do teclado
- **Responsivo:** testado de 320 px a 1280 px, sem rolagem lateral
- **SEO:** título e descrição, `sitemap.xml`, `robots.txt` e dados estruturados `AutoWash` (schema.org) com endereço, telefone, horário e Instagram
- Hospedado no **GitHub Pages**, com domínio próprio e HTTPS

## Estrutura

```
index.html          → site atual
nova-versao/        → logo, vídeo, poster e fotos usados pelo site
versao-antiga/      → primeira versão do site, guardada para comparação (fora do Google)
sitemap.xml         → mapa do site para o Google
robots.txt          → regras para buscadores
CNAME               → domínio marquinho.lindolfoo.com.br
```

## Tabela de valores

| Veículo       | Serviço           | Valor  |
|---------------|-------------------|--------|
| Moto          | Lavagem simples   | R$ 20  |
| Moto          | Lavagem completa  | R$ 40  |
| Moto          | Lavagem detalhada | R$ 150 |
| Carro pequeno | Cera líquida      | R$ 80  |
| Carro pequeno | Cera em pasta     | R$ 150 |
| Carro pequeno | Lavagem completa  | R$ 150 |
| Carro médio   | Cera líquida      | R$ 100 |
| Carro médio   | Cera em pasta     | R$ 150 |
| Carro médio   | Lavagem completa  | R$ 150 |
| Carro grande  | Cera líquida      | R$ 100 |
| Carro grande  | Cera em pasta     | R$ 200 |
| Carro grande  | Lavagem completa  | R$ 200 |

Picapes RAM, linha pesada e estética automotiva têm valor sob consulta.

## Como rodar

Abra o `index.html` no navegador ou sirva a pasta:

```bash
python3 -m http.server 8000
# acesse http://localhost:8000
```

## Como atualizar

- **Preços:** procure o nome do serviço no `index.html` e troque o número logo depois de `R$</small>`
- **WhatsApp:** substitua `5511998245254` em todos os links `https://wa.me/...`. Atualize também o `telephone` dos dados estruturados no `<head>`
- **Horário e endereço:** na seção `id="onde"` e nos dados estruturados no `<head>`
- **Fotos do carrossel:** coloque a imagem em `nova-versao/fotos/` e adicione um `<img>` dentro de `id="carrossel"`

## Contato

- **WhatsApp / Telefone:** (11) 99824-5254
- **Instagram:** [@lavagens_marquinhos](https://www.instagram.com/lavagens_marquinhos)
- **Endereço:** Estr. Gov. Mário Covas, 10200, Moreiras, Mairinque/SP
- **Horário:** segunda a sábado, das 8h às 18h. Domingos e feriados sob consulta

## Créditos e licença

Desenvolvido por [Henrique](https://lindolfoo.com.br).

Código sob licença [MIT](LICENSE). O nome, o logo e as fotos do Marquinho Lavagens pertencem ao estabelecimento.
