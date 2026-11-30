# Flash Random — resumo do código

> Guia para explicar o projeto. Para ver formatado no VS Code: abra este arquivo e aperte **Ctrl + Shift + V**.

---

## 1. O que é, em uma frase

Aplicativo Android de **sorteios** (nomes, roleta, dados, corrida, moeda, números e "quem começa?"), feito em **JavaScript com React Native + Expo**, com foco em **imersão** (animações e sons próprios em cada sorteio) e **usabilidade** (4 idiomas, acessibilidade, funciona offline).

**O app em números**

| | |
|---|---|
| Linguagem do código | **JavaScript** (arquivos `.js`, com JSX) |
| Arquivos de código em `src/` | 68 (mais `App.js` e `index.js` na raiz) |
| Linhas de código | cerca de 8.500 |
| Telas | 13 (mais 3 arquivos da Home) |
| Componentes visuais | 34 |
| Modos de sorteio | 7 |
| Idiomas | 4 (Português, English, Español, Deutsch) |
| Sons | 63 arquivos (48 `.wav` e 15 `.mp3`) |
| Tamanho dos assets | cerca de 17 MB |
| Bibliotecas instaladas (dependências) | 13 |

---

## 2. Linguagens e formatos que existem no projeto

| Tipo de arquivo | Para que serve |
|---|---|
| **JavaScript** (`.js`) | Todo o app: telas, lógica, animações, motores de física |
| **JSX** (dentro dos `.js`) | Jeito de escrever a tela como se fosse HTML, dentro do JavaScript (`<View>`, `<Text>`) |
| **JSON** (`.json`) | Configuração: `package.json` (bibliotecas), `app.json` (nome, ícone, permissões), `eas.json` (como gerar o APK) |
| **Markdown** (`.md`) | Documentação: `README.md` e este resumo |
| **PNG, WAV, MP3, TTF** | Imagens, sons e a fonte Nunito (ficam em `assets/`) |

Não usamos TypeScript, nem HTML ou CSS separados: o "CSS" do app é escrito em JavaScript com `StyleSheet`.

---

## 3. Ferramentas usadas (e o que cada uma faz)

| Ferramenta | Papel |
|---|---|
| **VS Code** | Editor onde o código é aberto, lido e editado |
| **Node.js** | Executa JavaScript fora do navegador. O Expo e o `npm` rodam em cima dele |
| **npm** | Gerenciador de pacotes. Lê o `package.json` e baixa as bibliotecas para a pasta `node_modules/` |
| **React Native** | Biblioteca do Facebook/Meta que transforma código JavaScript em **telas nativas** de Android e iOS |
| **Expo** | Conjunto de ferramentas em cima do React Native: já traz som, voz, compartilhar etc., e dispensa configurar Android Studio |
| **Expo Go** | App no celular para abrir o projeto em desenvolvimento, lendo um QR code |
| **EAS Build** | Serviço do Expo na nuvem que gera o **APK** (arquivo de instalação) |
| **GitHub** | Guarda o código e o histórico de versões (cada versão tem sua *branch*: `v4.62`, `v4.63`, `v4.64`…) |
| **Claude (IA da Anthropic)** | Ajudou a escrever e revisar o código, conversando e testando passo a passo, em versões pequenas |
| **Alex** | Parceiro do projeto: artes e ícones (troféu, roleta dourada, ícones dos modos) |

Comandos mais usados:

```bash
npm install          # baixa as bibliotecas (cria node_modules)
npx expo start       # roda o app em desenvolvimento (abre o QR code para o Expo Go)
eas build -p android --profile preview   # gera o APK na nuvem
```

---

## 4. Mapa de pastas

```
flash-random/
├── index.js              ← PORTA DE ENTRADA: registra o App no Expo (8 linhas)
├── App.js                ← CORPO DO APP: guarda o estado, navega entre telas (130 linhas)
├── app.json              ← nome, ícone, tela de abertura, permissões do Android
├── eas.json              ← perfis de build (preview = APK de teste)
├── package.json          ← lista de bibliotecas e scripts
├── README.md             ← apresentação do projeto
├── docs/                 ← documentação (este arquivo)
│
├── assets/               ← TUDO que não é código (17 MB)
│   ├── sounds/           ← 63 sons dos sorteios
│   ├── fonts/            ← fonte Nunito (4 pesos + licença)
│   ├── modes/            ← ilustração de cada um dos 7 modos
│   ├── coin/             ← estrela (cara) e coroa
│   ├── trophy/           ← troféu do campeão
│   ├── roleta/           ← aro dourado com luzes da roleta
│   └── icon.png, logo.png, splash-icon.png, adaptive-*.png  ← ícone e abertura
│
└── src/                  ← O CÓDIGO
    ├── screens/          ← 13 TELAS (uma por modo + resultado, histórico, ajustes…)
    │   └── home/         ← os 2 visuais da Home: HomeNormal e HomeGlass
    ├── components/       ← 34 PEÇAS VISUAIS reutilizáveis (botões, dado, moeda, roleta, raios…)
    └── (arquivos soltos) ← "motores" e utilidades: lógica sem tela (veja a seção 7)
```

Regra de bolso para explicar: **`screens/` = o que aparece**, **`components/` = peças que as telas usam**, **arquivos soltos em `src/` = cérebro (física, sorteio, idiomas, salvamento)**, **`assets/` = arquivos de mídia**.

---

## 5. Como o app funciona, do toque até a tela

1. O Android abre o app e roda o **`index.js`**, que entrega o `App` ao Expo (`registerRootComponent`).
2. O **`App.js`** (o "corpo"):
   - carrega a fonte, as configurações, os sons e os dados salvos no celular;
   - guarda duas coisas que **todas as telas** compartilham: a **lista de participantes** e o **histórico**;
   - controla a navegação com uma **pilha de telas** (`stack`): `navigate` empilha, `back` desempilha, `replace` troca a de cima. A tela mostrada é sempre a última da pilha;
   - desenha o fundo neon e a tela atual, passando para ela `navigate`, `back`, `participants`, `history` etc. (*props*).
3. Cada **tela** (`src/screens/`) faz o sorteio do seu modo e, no fim, chama `navigate('Result', …)` ou `addHistory(…)`.
4. A **`ResultScreen`** mostra o campeão, com troféu, cadeia de raios, som de vitória e o botão de **compartilhar** (que fotografa um cartão e abre o compartilhamento do celular).

Navegação: **não usamos biblioteca de navegação** (nem React Navigation nem Expo Router). É uma pilha própria de poucas linhas no `App.js`, simples e suficiente para o app.

**Os 7 modos e onde cada um mora**

| Modo | Tela | Peças e motores principais |
|---|---|---|
| Tambor (sorteio de nomes) | `DrawNamesScreen.js` | `DrumArt.js` (tambor 3D em SVG), `LightningBurst.js`, `lightning.js` |
| Roleta | `RouletteScreen.js` | `WheelArt.js` (6 estilos de roda), `LightningField.js` |
| Dados | `DiceScreen.js` | `Dice3D.js` + `dice3d.js` (física 3D) |
| Corrida de bolinhas | `RaceScreen.js` | `raceEngine.js`, `Sphere.js` |
| Cara ou coroa | `CoinScreen.js` | `Coin.js` (física da moeda dentro da tela) |
| Número | `NumberScreen.js` | dígitos girando como slot machine |
| Quem começa? | `WhoStartsScreen.js` | toque de vários dedos + `lightning.js` |

Telas de apoio: `HomeScreen` (e `home/`), `ParticipantsScreen` (lista de nomes e listas prontas), `ResultScreen`, `HistoryScreen`, `SettingsScreen`, `WelcomeScreen` (primeira abertura).

---

## 6. Imports: o que vem de fora (bibliotecas)

Contagem de quantos arquivos importam cada biblioteca:

| Import | Arquivos | Para que serve no app |
|---|---|---|
| `react` | 53 | Base de tudo: componentes, `useState`, `useEffect`, `useRef` |
| `react-native` | 43 | Peças básicas: `View`, `Text`, `Animated`, `PanResponder` (arrastar), `StyleSheet`, `BackHandler`, `Vibration` |
| `react-native-svg` | 22 | **Todo o desenho vetorial**: roleta, tambor, dados, moeda, raios, ícones, bolinhas |
| `expo-linear-gradient` | 13 | Degradês (fundos, botões, títulos metálicos) |
| `expo-audio` | 1 (`sounds.js`) | Toca os 63 sons |
| `expo-speech` | 1 (`a11y.js`) | Leitura por voz (acessibilidade) |
| `react-native-view-shot` | 2 | Tira "foto" do cartão do resultado para compartilhar |
| `expo-sharing` | 2 | Abre o compartilhamento do celular (WhatsApp etc.) |
| `@react-native-async-storage/async-storage` | 1 (`storage.js`) | Salva dados no celular (participantes, histórico, ajustes) |
| `react-native-safe-area-context` | 1 | Respeita entalhe da câmera e barras do sistema |
| `expo-status-bar` | 1 | Barra de status do Android |
| `expo-splash-screen` | config | Tela de abertura azul (configurada no `app.json`) |
| `expo-font` | 1 | Carrega a fonte Nunito (já vem junto com o Expo) |

Imports **internos** (entre os nossos arquivos) seguem um padrão: telas importam componentes e utilidades (`import { t } from '../i18n'`, `import Sphere from '../components/Sphere'`). Dá para mostrar no topo de qualquer tela, por exemplo `App.js` linhas 1 a 33.

---

## 7. O "motor gráfico" (importante para a apresentação)

**Não usamos engine de jogos** (nada de Unity, Three.js ou Skia). Tudo é desenhado com **SVG** (`react-native-svg`) e animado com o **`Animated` do React Native**, em cima de um motor de física e de efeitos escritos por nós em JavaScript puro:

| Arquivo | O que faz |
|---|---|
| `src/dice3d.js` | **Motor 3D dos dados**: cada dado é um cubo com posição, velocidade e orientação (matriz 3×3). Simula gravidade, quique, atrito e batidas. A rolagem é calculada **de uma vez** e a tela só "toca" os quadros (60 por segundo). A face virada para cima é o número sorteado |
| `src/raceEngine.js` | **Motor da corrida**: cada bolinha tem velocidade que oscila; há um "elástico" que segura quem disparou, para a disputa ficar acirrada, e raios que eliminam bolinhas |
| `src/lightning.js` | **Gerador de raios**: traçado fractal (cada trecho é quebrado ao meio com desvio aleatório, várias vezes) |
| `src/heats.js` | Baterias: com mais de 12 participantes, sorteia grupos de 12 e os vencedores vão à final (até 48) |
| `components/DrumArt.js` | Tambor de bingo 3D desenhado em SVG, com base nas medidas de um modelo 3D |
| `components/WheelArt.js` | Os 6 estilos da roleta (tudo vetor) |
| `components/Dice3D.js` | Desenho dos dados, com 4 estilos de material |
| `components/Sphere.js`, `GlassBall.js` | Bolinhas brilhantes com reflexo e sombra |
| `components/LightningBurst.js`, `LightningField.js`, `BoltLayers.js`, `Sparks.js` | Camadas de efeitos: raios, faíscas, clarões |
| `components/Trophy.js`, `Coin.js`, `Logo.js` | Troféu, moeda e logo (imagens + desenho em código por cima) |

Técnica de desempenho que vale citar: **simular antes, reproduzir depois** (dados e corrida) e usar **`useNativeDriver`** nas animações, que passa o trabalho para o lado nativo do Android e deixa tudo fluido.

---

## 8. Cérebro e utilidades (arquivos soltos de `src/`)

| Arquivo | O que faz |
|---|---|
| `i18n.js` | Todos os textos nos 4 idiomas. `t('chave')` devolve o texto no idioma escolhido (se faltar, cai no português) |
| `settings.js` | Configurações (volume, idioma, perfil, tema, acessibilidade) + o hook `useSettings` que redesenha o app quando algo muda |
| `storage.js` | Salva e lê dados no celular com `AsyncStorage` (chaves como `@flash/participants`, `@flash/history`) |
| `sounds.js` | Carrega e toca os sons (carrega só o grupo da tela atual, para economizar memória) |
| `a11y.js` | Acessibilidade: vibração, leitura por voz, detecção de leitor de tela |
| `theme.js`, `themes.js` | Paleta de cores e os 7 temas de cor do app |
| `skin.js` | Perfis visuais: **Normal** (neon) e **Vidro** (translúcido) |
| `looks.js` | Lista de estilos da roleta e dos dados |
| `modeColors.js`, `playerColors.js` | Cor de cada modo e cor de cada participante (sem repetir) |
| `iconData.js` | Desenho dos ícones (formas SVG em dados puros) |
| `shortName.js`, `removed.js` | Abreviar nomes longos; guardar a lista completa quando se tiram sorteados |

---

## 9. Dados e privacidade

- Tudo fica **no próprio celular** (AsyncStorage): participantes, últimos 20 sorteios e configurações.
- **Funciona offline**, sem conta e sem enviar dados para servidor.
- Permissões do Android declaradas em `app.json`: áudio e reprodução de mídia (o app toca sons e voz; ele não grava nada).

---

## 10. Pontos honestos (caso perguntem)

- **Aleatoriedade:** os sorteios usam `Math.random()` do JavaScript. É pseudoaleatório e atende bem sorteios do dia a dia, mas **não é criptográfico**; para sorteio com prêmio de valor, valeria usar uma fonte mais forte.
- **Navegação própria:** em vez de uma biblioteca, uma pilha simples no `App.js`. Vantagem: menos código e dependências. Desvantagem: não tem transições prontas nem links diretos para telas.
- **Sem testes automáticos:** a conferência foi feita rodando e olhando o app (em navegador e no celular).
- **Sem anúncios e sem loja** nesta versão.
- **Uso de IA:** o código foi escrito com ajuda do Claude, em conversas por versões pequenas, e o Celso dirigiu, testou no celular e decidiu o que entra. A arte original é do Alex.

---

## 11. Roteiro sugerido para explicar o código (uns 10 minutos)

1. **Abrir `package.json`**: tecnologias e bibliotecas (1 min).
2. **Abrir a árvore de pastas**: `assets` (mídia), `src/screens` (telas), `src/components` (peças), arquivos soltos (motores) (2 min).
3. **Abrir `index.js` e `App.js`**: entrada, estado compartilhado, pilha de telas (2 min).
4. **Abrir uma tela simples**, como `CoinScreen.js`: estado, animação e `addHistory` (2 min).
5. **Abrir `dice3d.js`** ou `lightning.js`: o motor próprio, simulação antes e reprodução depois (2 min).
6. **Abrir `i18n.js`**: os 4 idiomas e `t()` (1 min).

**Perguntas que podem aparecer**

- *Por que React Native e não Java/Kotlin?* Um código só em JavaScript, que também roda no iPhone, e o Expo gera o APK sem instalar Android Studio.
- *Como o app salva os dados?* `AsyncStorage`, no próprio celular; nada vai para a internet.
- *Como vocês fizeram o 3D?* Não tem engine 3D: os dados têm matemática própria (matriz de rotação, gravidade e colisão em `dice3d.js`) e são desenhados em SVG.
- *Como virou APK?* O Expo EAS Build compila na nuvem a partir do GitHub e entrega um link e um QR code.
