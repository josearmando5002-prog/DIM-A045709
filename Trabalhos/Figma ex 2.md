# Atividade 2 — Prototipagem

> **Ficheiro Figma:** [DIM Atividade 2 — Feira Maker + Tasca do Ti Zé](https://www.figma.com/design/Ybko6HRCY6AOOYMKfmj06N)<br>
> **Protótipos:** [C — Landing page](https://www.figma.com/proto/Ybko6HRCY6AOOYMKfmj06N?node-id=24-540&starting-point-node-id=24%3A540&scaling=contain) · [D — Ementa (a partir do QR)](https://www.figma.com/proto/Ybko6HRCY6AOOYMKfmj06N?node-id=24-764&starting-point-node-id=24%3A764&scaling=contain)

Escolhi os exercícios **C** e **D**:
- **C — Landing page:** *Feira Maker da Maia*, um evento de impressão 3D, eletrónica e servidores caseiros (13 e 14 de março de 2027, Fórum da Maia). Formato desktop, 1440 × 900 px.
- **D — Ementa por QR:** *Tasca do Ti Zé*, petiscos e comida de tacho no Bonfim, Porto. Formato Android Compact, 412 × 917 px.

No Figma há uma página para cada exercício, com o wireframe e o protótipo final lado a lado. Todos os ecrãs foram montados com auto layout (secções, cartões, listas e botões), para o conteúdo se ajustar sozinho quando muda.

## Fase 1 — Wireframes (Baixa Fidelidade)

### Mockup C — Landing page (Feira Maker da Maia)

<img src="https://github.com/user-attachments/assets/b70a650d-81a8-4887-870f-08d46527e235" width="300" alt="Lo-fi da landing page">

**Comentários:**
- **Ordem das secções:** segue as perguntas de quem visita: o que é → quem fala → quando → quanto custa → onde é.
- **Hero:** título, data, local e os dois botões principais ("Comprar bilhete" e "Ver programa") ficam acima da dobra (900 px).
- **Programa:** em duas colunas, uma por dia, para comparar os dois dias de uma vez.
- **Bilhetes:** três opções lado a lado, com a do meio destacada.

### Mockup D — Ementa por QR (Tasca do Ti Zé)

<img src="https://github.com/user-attachments/assets/a01907f2-be78-43d9-91f0-7980f5ac0d61" width="600" alt="Lo-fi da ementa: lista, prato aberto e pedido">

**Comentários:**
- **Destaques primeiro:** a sugestão da cozinha e a "Hora do fino" aparecem antes da lista, porque é o que a casa quer vender.
- **Separadores (Petiscos, Pratos, Sobremesas, Bebidas):** ficam colados ao topo durante o scroll.
- **Prato aberto (Ecrã 2):** o detalhe abre no próprio sítio, com alergénios e harmonização, sem mudar de ecrã.
- **Uso com uma mão:** a barra "Ver pedido" e o botão de enviar ficam em baixo, na zona do polegar (Ecrã 3).

## Fase 2 — Protótipos

### App C — Landing page

**Progresso 1 — alta fidelidade, antes de ligar o protótipo**

<img src="https://github.com/user-attachments/assets/a0e83a3a-cd53-45f1-877f-7a2fd2699547" width="288" alt="Landing page em alta fidelidade, antes do protótipo">

**Progresso 2**

<img src="https://github.com/user-attachments/assets/5555094d-1389-437d-bf82-7a424e6d5288" width="800" alt="Overlay de compra: antes e depois da correção">

**Protótipo Final (Desktop)**

<img src="https://github.com/user-attachments/assets/0f79ae98-e87a-41d7-9a3f-9942cea6b108" width="800" alt="Protótipo final da landing page">

**Comentários sobre a evolução e solução final (App C):**
- **Evolução (Progresso 1 → Progresso 2):** montei a página completa em alta fidelidade, com fotografias, oradores, programa e bilhetes, ainda sem nenhuma ligação de protótipo (exportação real feita no fim dessa fase). Pelo caminho corrigi os números de destaque, que ficaram esmagados na primeira versão. No Progresso 2 testei o protótipo: o overlay de compra aparecia só com o título (à esquerda) e corrigi-o para ajustar ao conteúdo (à direita).
- **Identidade (Protótipo Final):** fundo quase preto, laranja "filamento" e verde-lima "LED", com a fonte Space Grotesk nos títulos, para dar o ar de oficina maker. O logótipo do IPMAIA aparece no hero, nos apoios e no rodapé.
- **Navegação (Protótipo Final):** a navbar fica fixa no topo e os links fazem scroll até cada secção. "Comprar" abre o overlay de compra.

### App D — Ementa por QR (Mobile)

**Progresso 1**

<img src="https://github.com/user-attachments/assets/018c2d00-95d0-4c7c-b334-aeb54fdcb484" width="700" alt="Primeira versão hi-fi da ementa">

**Progresso 2**

<img src="https://github.com/user-attachments/assets/38a22551-ea9a-4018-bdd5-bae87f78d999" width="500" alt="Separadores: antes e depois da correção">

**Protótipo Final (Mobile)**

<img src="https://github.com/user-attachments/assets/f9ace811-eeda-48a0-8732-e97727c61124" width="900" alt="Protótipo final: cartão QR, ementa, prato aberto, pedido e confirmação">

**Comentários sobre a evolução e solução final (App D):**
- **Evolução (Progresso 1 → Progresso 2):** na primeira versão hi-fi os separadores eram mais largos do que o ecrã e o rótulo dos alergénios mostrava o valor errado. Ao testar o protótipo, a barra de separadores ficava transparente e tapava os títulos (à esquerda). Corrigi com fundo creme, uma linha por baixo e mais margem em cada secção (à direita).
- **Identidade (Protótipo Final):** creme, azul azulejo e terracota, com a fonte Fraunces nos títulos, para lembrar uma tasca antiga do Porto. Os pratos e as bebidas são de cá: tripas, francesinha, fino e cimbalino.
- **Fluxo (Protótipo Final):** começa no cartão da mesa. Tocar no QR abre a ementa, tocar num prato mostra os alergénios e a harmonização, e daí segue para o pedido e para a confirmação. O QR do cartão é um código real, importado como imagem.

## Recursos Externos e Licenças

- **Fotografias** (oficina, oradores, pratos, fino e bifana): geradas com a ferramenta de IA de imagens do Figma logo nada doque está apresentado é real
- **Logótipo IPMAIA:** retirado do Manual de Marca do IPMAIA fornecido pelo professor.
- **Código QR do cartão de mesa:** gerado por mim, em imagem PNG, a partir do link do protótipo da ementa. Ao lê-lo com o telemóvel abre a ementa (protótipo D).
- Os nomes, preços, patrocinadores e contactos são fictícios.
