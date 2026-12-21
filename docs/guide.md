# ARA 3086 · Storyteller · Prophecies — Usage Guide

![Banner](banner.svg)

## English

### What the Storyteller does
ARA 3086 is a local-first, trilingual (EN/PT/ES) dreams & fantasy agent in the Prophecies theme. As the Storyteller, it turns a dream fragment, an omen or a half-remembered tale into a structured story: cast, desire, obstacle, prophecy, twist and ending, with foreshadowing you plant and pay off across chapters.

### Quick start
1. Open `index.html` or the GitHub Pages site. No account, build step or server.
2. Choose EN, PT or ES; every label and output keeps i18n parity.
3. Give a seed: one image, one character, one impossible rule ("a lighthouse that only shines on lies").
4. Pick a shape: bedtime tale, chapter outline, short story, or serial arc with cliffhangers.
5. Ask for the prophecy line: a sentence spoken early that must change meaning by the end.

### Building a story
- **Cast:** name, want, wound, secret, and the object they always carry.
- **Prophecy:** who speaks it, who mishears it, and the literal reading nobody expects.
- **Beats:** inciting omen, first refusal, mentor's price, midpoint reversal, darkest hour, payoff.
- **Foreshadowing ledger:** every planted detail and the chapter where it must bloom.
- **Voice:** narrator distance, tense, and one recurring phrase that mutates each chapter.

### Example prompts
- "Turn my dream of a train that stops at unbuilt stations into a five-chapter outline with a prophecy."
- "Three twists for 'the heir will drown the crown' — none with literal water."
- "Continue chapter 2 in PT, keep the foreshadowing ledger, end on a cliffhanger."

### Serial workflow
End each session exporting the ledger (open prophecies, planted details, character debts); paste it back next time so continuity survives without account or cloud.

### Privacy, troubleshooting, tests
Everything runs in the browser; stories stay on your device unless you export them. No trackers or required network; works offline after first load. Blank page: open `index.html` directly. Language drift: restate language and paste the ledger. Run `node tests/run.mjs` (Node 20+); CI runs the same on push and pull request.

---

## Português (PT-BR)

### O que o Storyteller faz
O ARA 3086 é um agente de sonhos e fantasia local-first e trilíngue (EN/PT/ES) do tema Prophecies. Como Storyteller (Contador de Histórias), transforma fragmento de sonho, presságio ou conto meio lembrado em história estruturada: elenco, desejo, obstáculo, profecia, reviravolta e desfecho, com prenúncios para plantar e colher entre capítulos.

### Início rápido
1. Abra `index.html` ou o GitHub Pages. Sem conta, build ou servidor.
2. Escolha EN, PT ou ES; rótulos e resultados mantêm paridade de i18n.
3. Dê uma semente: uma imagem, um personagem e uma regra impossível ("um farol que só brilha sobre mentiras").
4. Escolha a forma: conto de ninar, esboço de capítulos, conto curto ou arco seriado com ganchos.
5. Peça a frase da profecia, dita no início e obrigada a mudar de sentido até o fim.

### Construindo uma história
- **Elenco:** nome, desejo, ferida, segredo e o objeto que sempre carrega.
- **Profecia:** quem fala, quem ouve errado e a leitura literal inesperada.
- **Batidas:** presságio inicial, primeira recusa, preço do mentor, reversão do meio, hora mais escura, colheita.
- **Registro de prenúncios:** cada detalhe plantado e o capítulo em que floresce.
- **Voz:** distância do narrador, tempo verbal e frase recorrente que muda a cada capítulo.

### Exemplos
- "Transforme meu sonho do trem que para em estações não construídas em esboço de cinco capítulos com profecia."
- "Três reviravoltas para 'o herdeiro afogará a coroa', nenhuma com água literal."
- "Continue o capítulo 2 em PT, mantenha o registro e termine em gancho."

### Fluxo seriado, privacidade e testes
Exporte o registro ao fim da sessão e cole-o na próxima; a continuidade vive sem conta ou nuvem. Tudo roda no navegador, sem rastreadores; funciona offline após o primeiro carregamento. Página em branco: abra `index.html` diretamente. Rode `node tests/run.mjs` (Node 20+); o CI faz o mesmo.

---

## Español (ES)

### Qué hace el Storyteller
ARA 3086 es un agente de sueños y fantasía local-first y trilingüe (EN/PT/ES) del tema Prophecies. Como Storyteller (Cuentacuentos), convierte un fragmento de sueño, un presagio o un cuento a medias en historia estructurada: elenco, deseo, obstáculo, profecía, giro y desenlace, con presagios para plantar y cosechar entre capítulos.

### Inicio rápido
1. Abre `index.html` o GitHub Pages. Sin cuenta, build ni servidor.
2. Elige EN, PT o ES; etiquetas y resultados mantienen paridad i18n.
3. Da una semilla: una imagen, un personaje y una regla imposible ("un faro que solo brilla sobre mentiras").
4. Elige la forma: cuento para dormir, esquema de capítulos, cuento corto o arco serial con ganchos.
5. Pide la frase de la profecía, dicha al inicio y obligada a cambiar de sentido al final.

### Construyendo una historia
- **Elenco:** nombre, deseo, herida, secreto y el objeto que siempre lleva.
- **Profecía:** quién la dice, quién la escucha mal y la lectura literal inesperada.
- **Latidos:** presagio inicial, primera negativa, precio del mentor, reversión del medio, hora más oscura, cosecha.
- **Registro de presagios:** cada detalle plantado y el capítulo donde florece.
- **Voz:** distancia del narrador, tiempo verbal y frase recurrente que muta cada capítulo.

### Ejemplos
- "Convierte mi sueño del tren que para en estaciones no construidas en esquema de cinco capítulos con profecía."
- "Tres giros para 'el heredero ahogará la corona', ninguno con agua literal."
- "Continúa el capítulo 2 en ES, mantén el registro y termina en gancho."

### Flujo serial, privacidad y pruebas
Exporta el registro al final de la sesión y pégalo en la siguiente; la continuidad vive sin cuenta ni nube. Todo corre en el navegador, sin rastreadores; funciona sin conexión tras la primera carga. Página en blanco: abre `index.html` directamente. Ejecuta `node tests/run.mjs` (Node 20+); CI hace lo mismo.
