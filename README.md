# Conjecturas

Hipóteses e métodos em forma de mapa interativo. Cada página é um esquema clicável: toca-se numa estrutura e aparecem a função, os circuitos de que ela participa, o nível de evidência de cada elo e as referências com DOI.

Tudo roda offline, em HTML puro, sem biblioteca externa, sem fonte baixada e sem nenhum serviço além do GitHub Pages.

## Páginas

| Página | Link curto | Arquivo |
| --- | --- | --- |
| **Índice** | https://rachelingrid.github.io/conjecturas/ | `index.html` |
| **Locus coeruleus: do fluxo sanguíneo à demência** | https://rachelingrid.github.io/conjecturas/lc-fluxo-demencia/ | [`lc-fluxo-demencia/lc-fluxo-demencia.html`](https://rachelingrid.github.io/conjecturas/lc-fluxo-demencia/lc-fluxo-demencia.html) |
| **Circuitos do TOC e o locus coeruleus** | https://rachelingrid.github.io/conjecturas/toc-locus-coeruleus/ | [`toc-locus-coeruleus/toc-locus-coeruleus.html`](https://rachelingrid.github.io/conjecturas/toc-locus-coeruleus/toc-locus-coeruleus.html) |
| **Termografia: o setup da pesquisa e por que ela importa agora** | https://rachelingrid.github.io/conjecturas/termografia-setup/ | [`termografia-setup/termografia-setup.html`](https://rachelingrid.github.io/conjecturas/termografia-setup/termografia-setup.html) |

Os dois links levam à mesma página: o curto é o endereço da pasta, o outro é o arquivo. Nenhum depende do índice — cada página abre direto.

Os endereços começam a responder depois que o GitHub Pages estiver ativo. Se o repositório tiver outro nome, troque `conjecturas` no endereço.

### Locus coeruleus: do fluxo sanguíneo à demência

Conjectura. A queda de fluxo no tronco leva o locus coeruleus à disfunção, e a desmodulação noradrenérgica explicaria cinco sintomas de abertura: hipersensibilidade, hiper-reatividade, apatia, perseveração orofaríngea (fungar, arrotar e soluçar, em três circuitos separados) e apneia do sono. Quatro alças devolvem o dano ao encéfalo como demência. Duas vistas (encéfalo; tronco e vias aéreas), nove circuitos e uma sequência de causa e efeito em 12 passos. 34 referências.

### Circuitos do TOC e o locus coeruleus

Conjectura. Os laços córtico-estriado-tálamo-corticais do transtorno obsessivo-compulsivo e onde o locus coeruleus poderia entrar, do freio motor aos dados que vão contra. Duas vistas (lateral e medial), sete circuitos. 17 referências.

### Termografia: o setup da pesquisa e por que ela importa agora

Método. O corte lateral da cabine ProPOM, peça por peça; a cadeia que leva da radiação da pele ao número gravado; a sequência da coleta em 12 passos; e os vieses — deriva do sensor, umidade, radiação refletida, distância e ângulo — que cada parte do setup existe para controlar. 13 referências, incluindo a ISO/TR 13154:2017 e a IEC 80601-2-59:2017, com link para as páginas oficiais.

## Como está organizado

```
conjecturas/
├─ index.html                     índice público, um cartão por página
├─ README.md
├─ .nojekyll                      impede o GitHub de processar os arquivos
├─ lc-fluxo-demencia/
│  ├─ lc-fluxo-demencia.html      a página
│  └─ index.html                  3 linhas: redireciona para o arquivo acima
├─ toc-locus-coeruleus/
│  ├─ toc-locus-coeruleus.html
│  └─ index.html
└─ termografia-setup/
   ├─ termografia-setup.html
   └─ index.html
```

**Vários `index.html` no mesmo repositório não conflitam.** O que define o endereço é a pasta: o da raiz responde em `/conjecturas/` e o de cada pasta em `/conjecturas/nome-da-pasta/`. Aqui o arquivo de verdade tem o nome da conjectura, e o `index.html` de cada pasta é só um desvio de três linhas para ele — assim o link curto funciona e os arquivos continuam distinguíveis quando baixados.

Cada página é inteira num único arquivo: HTML, CSS e JavaScript juntos, sem nada a carregar da rede. Dentro de cada uma, logo no começo do script, há um bloco comentado (`BLOCO DE DADOS`) com os textos, as estruturas, os circuitos e a sequência. É ali que se edita o conteúdo sem mexer no desenho nem no código.

## Publicar no GitHub Pages

1. Crie o repositório público `conjecturas` e envie estes arquivos para a raiz dele.
2. Em **Settings → Pages**, publique a partir do branch `main`, pasta raiz (`/`).
3. Em um ou dois minutos o índice responde em `https://rachelingrid.github.io/conjecturas/`.

No plano gratuito, o Pages só publica a partir de repositório público: o código das páginas fica visível. Uma página fora do índice continua aberta para quem tiver o link e pode ser indexada por buscadores — não listar não é o mesmo que deixar privada.

## Acrescentar uma conjectura

Toda vez que entrar uma pasta nova, os quatro passos valem juntos. **O passo 4 é parte do trabalho, não um extra:** este README é o registro do que existe no repositório, e um README desatualizado vale menos que nenhum.

1. Crie uma pasta com nome curto, em minúsculas, sem acento nem espaço (`apneia-hipoxia-tau`, por exemplo). O nome da pasta vira o endereço.
2. Coloque dentro o arquivo da página com o mesmo nome da pasta (`apneia-hipoxia-tau.html`) e copie o `index.html` de desvio de outra pasta, trocando as duas ocorrências do nome do arquivo e o título.
3. No `index.html` da raiz, copie um bloco `<li class="cj">` inteiro e troque o link, o tema, o título, o resumo e a data.
4. **Atualize este README:** acrescente a linha na tabela de páginas, o parágrafo de descrição e a pasta no diagrama de organização.

O link "← Todas as conjecturas" aparece sozinho em cada página quando ela está dentro de uma pasta chamada `conjecturas`, e some quando o arquivo é aberto solto, direto do computador.

## Convenções das páginas

- **Nível de evidência** em cada elo: Moderada, Indireta, Hipótese, Lacuna nas conjecturas; Medido, Literatura, Norma, Projeto, Em aberto na página de método. Hipótese quer dizer inferência a partir de achados separados, não achado direto.
- **Referências** numeradas, com DOI ou link oficial, ao pé da página; os números no texto levam até elas.
- **Sem dado de paciente.** As páginas descrevem mecanismos e método, não casos.

## Autoria e uso

Rachel Ingrid Pereira da Rocha Jannuzzi — Fisioterapeuta (CREFITO-2 46655-F), Mestranda em Engenharia Biomédica, PEB/COPPE/UFRJ. ORCID [0000-0002-0408-6302](https://orcid.org/0000-0002-0408-6302).

Material de estudo e documentação de método. Não é orientação clínica.
