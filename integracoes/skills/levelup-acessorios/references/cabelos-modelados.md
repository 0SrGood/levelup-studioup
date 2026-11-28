# Cabelos modelados: silhueta, mechas e encaixe

Leia integralmente ao criar cabelo, inclusive no contexto gratuito/enxuto. Não usar `round_part` nem empilhar cubos de cantos arredondados: são malhas de compatibilidade de projetos antigos, não uma receita de cabelo.

## Referências visuais e o que estudar

Consulta em 28/11/2026. Links são referências de linguagem visual, não autorização para copiar malhas, texturas ou prometer popularidade atual. O catálogo não forneceu vendas verificáveis nesta consulta; não inventar ranking de “mais vendidos”.

- [Beautiful Hair for Beautiful People](https://www.roblox.com/catalog/16630147/Beautiful-Hair-for-Beautiful-People): cabelo clássico de pontas; estudar a distribuição radial e a franja com direções distintas.
- [Brown Messy Anime Hair](https://www.roblox.com/catalog/6564201367/Brown-Messy-Anime-Hair): franja lateral e massas grandes que se afilam; não placas retangulares sobre uma tigela.
- [Black Layered Wolf Cut](https://www.roblox.com/catalog/13131021818/Black-Layered-Wolf-Cut): repartição, camadas e pontas quebradas nas laterais/nuca.
- [White Layered Wolf Cut](https://www.roblox.com/catalog/13131213425/White-Layered-Wolf-Cut): ler espaços entre mechas mesmo sem contraste de cor.
- [Mermaid Wolfcut Messy Layered Hair Black](https://www.roblox.com/catalog/14314063446/Mermaid-Wolfcut-Messy-Layered-Hair-Black): comparar a franja curta com as mechas longas que enquadram o rosto.
- [Black Curly Afro](https://www.roblox.com/catalog/16052493267/Black-Curly-Afro): volume externo irregular em grupos de cachos; evitar uma esfera lisa ou dezenas de bolinhas idênticas.
- [Criação de acessórios — documentação](https://create.roblox.com/docs/art/accessories/creating): conferir proporção/encaixe. APIs de Blender não são comandos disponíveis neste editor.

## Diagnóstico: por que parece capacete?

Uma calota lisa de altura uniforme, borda horizontal contínua sobre as sobrancelhas e laterais tapando as orelhas lê como capacete. Retângulos grossos colados nessa calota continuam parecendo telhas. Textura com riscos não corrige essa silhueta. Resolva a geometria antes de preparar a textura.

## Método obrigatório no Studio Up

1. Leia `currentAccessory`, cabeça e HairAttachment reais. Use o cabelo como AccessoryType=Hair, Handle filho direto, HairAttachment homônimo e soldas finais válidas. Não altere o rig. Meça largura W, altura H e profundidade D da cabeça; não assuma que todo R6/R15 possui cabeça 2x1x1.
2. Coordenadas: +Y para cima, frente local -Z, direita +X. Some deslocamentos ao centro da cabeça e aplique sua rotação; não usar coordenadas mundiais fixas de um exemplo em outro personagem. Cilindro cresce no X local. Dimensões mínimas 0.05.
3. Escolha um estilo antes da construção: curto lateral, curtain/wolf cut, longo em camadas ou cacheado. Marque risca e coroa. Esboce frente, perfil e costas. As mechas saem dessa raiz, passam por uma curva e terminam numa ponta; não apontam todas para baixo nem seguem uma grade.
4. Construa massas sobrepostas acompanhando a cabeça, com folga pequena (cerca de 2–5% de W, adaptada ao rig). Ball e Cylinder de Part conservam seção redonda no renderizador: Size desigual NÃO cria um elipsoide. Para volume orgânico afilado, converta uma esfera por intersect com um bloco que a envolve; o resultado é UnionOperation editável. Escale essa união de forma não uniforme e componha seções sobrepostas. Use cunhas/CSG para pontas. A cabeça não deve atravessar, mas a massa também não deve flutuar. Remova regiões inferiores excedentes com negativos da mesma cor, consumidos por subtract/intersect reais.
5. Cada mecha importante tem raiz larga, meio curvo e ponta estreita. Faça duas ou três seções que se sobrepõem, mudando posição/rotação e diminuindo largura/espessura até a ponta. Seções CSG elipsoidais alongadas evitam placas planas; uma Wedge fina no final dá uma terminação definida. Combine por union apenas as seções coerentes da mesma mecha. Use CSG para aparar a face que invade o olho/orelha, em vez de cobrir o erro com outra peça.
6. Varie comprimentos e orientação de forma deliberada: franja principal diagonal e 1–2 mechas secundárias, têmporas com abertura, nuca mais baixa e borda recortada. Não crie um anel contínuo de mesma altura. Divida em mechas somente onde isso muda a silhueta ou a leitura.
7. Curto lateral: coroa deslocada da linha central; uma mecha larga cruza a testa, duas menores acompanham; laterais curtas. Curtain/wolf cut: abertura central visível, massas arqueadas para lados opostos e pontas de nuca de comprimentos diferentes. Longo: mechas grossas em S com sobreposição, não um painel rígido nas costas. Cacheado: tufos de seções CSG elipsoidais agrupados, tamanhos e espaçamento variados; não fazer cada fio com uma peça.
8. Use cores próximas e brilho moderado, sem faixas pretas gigantes entre camadas. Termine com `accessory_texture` conforme seu contrato/skill: degradê acompanha o volume, raízes discretamente escuras, luz suave no alto. Não desenhe um capacete na textura nem reintroduza peças apagadas pelo aluno.

## Receita numérica de uma mecha, sem malha inventada

Exemplo didático em espaço local, cabeça centrada em [0,0,0], W=2. Não é um cabelo completo. Para outro tamanho, multiplique os deslocamentos e Size por W/2, respeitando 0.05. Substitua `ACESSORIO_REAL` pelo ID real e converta posições para o frame da cabeça antes de enviar. O envelope/base vem do contexto atual, não destes exemplos.

```json
[
 {
  "op": "create",
  "ref": "raizFranjaEsfera",
  "cls": "Part",
  "parent": "ACESSORIO_REAL",
  "name": "Volume de raizFranja",
  "props": {
   "Position": [
    0,
    0,
    0
   ],
   "Color": [
    78,
    45,
    28
   ],
   "Anchored": false,
   "CanCollide": false,
   "Shape": "Ball",
   "Size": [
    1,
    1,
    1
   ]
  }
 },
 {
  "op": "create",
  "ref": "raizFranjaRecorte",
  "cls": "Part",
  "parent": "ACESSORIO_REAL",
  "name": "Recorte de raizFranja",
  "props": {
   "Position": [
    0,
    0,
    0
   ],
   "Color": [
    78,
    45,
    28
   ],
   "Anchored": false,
   "CanCollide": false,
   "Shape": "Block",
   "Size": [
    1.2,
    1.2,
    1.2
   ]
  }
 },
 {
  "op": "intersect",
  "ref": "raizFranja",
  "ids": [
   "raizFranjaEsfera",
   "raizFranjaRecorte"
  ],
  "name": "raizFranja",
  "parent": "ACESSORIO_REAL"
 },
 {
  "op": "update",
  "id": "raizFranja",
  "props": {
   "Size": [
    0.75,
    0.28,
    0.36
   ],
   "Position": [
    -0.32,
    0.56,
    -0.36
   ],
   "Orientation": [
    0,
    18,
    -12
   ]
  }
 },
 {
  "op": "create",
  "ref": "curvaFranjaEsfera",
  "cls": "Part",
  "parent": "ACESSORIO_REAL",
  "name": "Volume de curvaFranja",
  "props": {
   "Position": [
    0,
    0,
    0
   ],
   "Color": [
    78,
    45,
    28
   ],
   "Anchored": false,
   "CanCollide": false,
   "Shape": "Ball",
   "Size": [
    1,
    1,
    1
   ]
  }
 },
 {
  "op": "create",
  "ref": "curvaFranjaRecorte",
  "cls": "Part",
  "parent": "ACESSORIO_REAL",
  "name": "Recorte de curvaFranja",
  "props": {
   "Position": [
    0,
    0,
    0
   ],
   "Color": [
    78,
    45,
    28
   ],
   "Anchored": false,
   "CanCollide": false,
   "Shape": "Block",
   "Size": [
    1.2,
    1.2,
    1.2
   ]
  }
 },
 {
  "op": "intersect",
  "ref": "curvaFranja",
  "ids": [
   "curvaFranjaEsfera",
   "curvaFranjaRecorte"
  ],
  "name": "curvaFranja",
  "parent": "ACESSORIO_REAL"
 },
 {
  "op": "update",
  "id": "curvaFranja",
  "props": {
   "Size": [
    0.64,
    0.23,
    0.3
   ],
   "Position": [
    0.08,
    0.43,
    -0.51
   ],
   "Orientation": [
    0,
    14,
    -24
   ]
  }
 },
 {
  "op": "create",
  "ref": "pontaFranjaEsfera",
  "cls": "Part",
  "parent": "ACESSORIO_REAL",
  "name": "Volume de pontaFranja",
  "props": {
   "Position": [
    0,
    0,
    0
   ],
   "Color": [
    78,
    45,
    28
   ],
   "Anchored": false,
   "CanCollide": false,
   "Shape": "Ball",
   "Size": [
    1,
    1,
    1
   ]
  }
 },
 {
  "op": "create",
  "ref": "pontaFranjaRecorte",
  "cls": "Part",
  "parent": "ACESSORIO_REAL",
  "name": "Recorte de pontaFranja",
  "props": {
   "Position": [
    0,
    0,
    0
   ],
   "Color": [
    78,
    45,
    28
   ],
   "Anchored": false,
   "CanCollide": false,
   "Shape": "Block",
   "Size": [
    1.2,
    1.2,
    1.2
   ]
  }
 },
 {
  "op": "intersect",
  "ref": "pontaFranja",
  "ids": [
   "pontaFranjaEsfera",
   "pontaFranjaRecorte"
  ],
  "name": "pontaFranja",
  "parent": "ACESSORIO_REAL"
 },
 {
  "op": "update",
  "id": "pontaFranja",
  "props": {
   "Size": [
    0.42,
    0.13,
    0.19
   ],
   "Position": [
    0.38,
    0.24,
    -0.55
   ],
   "Orientation": [
    0,
    8,
    -39
   ]
  }
 },
 {
  "op": "union",
  "ref": "franjaFinal",
  "ids": [
   "raizFranja",
   "curvaFranja",
   "pontaFranja"
  ],
  "name": "Franja lateral curva",
  "parent": "ACESSORIO_REAL"
 }
]
```

A interseção com o bloco envolvente preserva o volume da esfera e o converte em CSG escalável; não é um recorte de buraco. Somente depois dessa conversão Size não uniforme produz elipsoide. Essa construção demonstra seções curvas afiladas; não repetir a mesma mecha em toda a cabeça. Para uma ponta mais marcada, interseccione sua extremidade com Wedge orientada e ajustada na prévia. Não invente ângulo de cunha: confira qual face está cortando, ajuste e só então replique o método. A união altera IDs: soldas devem usar franjaFinal e o Handle final, nunca raizFranja consumida. Textura deve vir depois de todo o cabelo estar modelado. Handle invisível não entra no PNG nem na malha de publicação.

## Critérios de revisão e orçamento

- Frente: testa/olhos legíveis, risca ou direção reconhecível, borda sem régua horizontal contínua.
- Perfil: curvatura acompanhando crânio, pontas afiladas, sem blocos salientes ou placas retas.
- Costas: nuca trabalhada; sem calota lisa ou repetição de telhas em linhas.
- Vestido: orbitar 360°, testar cabelo com a cabeça em movimento, sem clipping de olhos/orelhas e sem flutuar.
- Publicação: malha até 10.000 triângulos e até 24 peças finais conforme limites atuais do contexto. Isso é teto de aceitação, não meta de consumo. CSG pode aumentar triângulos: medir antes/depois; esconder várias peças não é otimizar. Não sacrificar forma para atingir contagem arbitrária.
- Não afirmar ter visto/testado o modelo se só entregou JSON. MCP: criar, observar três vistas e corrigir. Gratuito: entregar operações editáveis completas e pedir a conferência na prévia antes do catálogo.
