# Introduktion till React och JSX

React är ett JavaScript bibliotek för att bygga webbsidor.

## Varför?

När vi bygger webbsidor med vanlig HTML, CSS och JavaScript blir koden snabbt svår att hantera. Varje gång vi vill uppdatera något på sidan måste vi manuellt hitta rätt element i DOM:en och ändra det. I en liten app funkar det, men i en större applikation med många interaktiva delar blir det rörigt.

React löser det här genom att låta oss bygga UI:t med **components** — återanvändbara byggstenar som var och en ansvarar för sin del av sidan. Istället för att manuellt manipulera DOM:en beskriver vi _hur sidan ska se ut_ baserat på data, och React tar hand om att uppdatera det som behövs.

React är:

- **Komponentbaserat** — vi bygger UI:t av små, återanvändbara delar
- **Deklarativt** — vi beskriver vad vi vill visa, inte steg-för-steg hur
- **Populärt** — används av företag som Meta, Netflix, Airbnb och Spotify

## Hur fungerar det?

### Skapa ett React-projekt med Vite

`Vite` är ett build tool som ger oss en snabb utvecklingsmiljö. Vi skapar ett nytt React-projekt så här:

```bash
npm create vite@latest my-app -- --template react
cd my-app
npm install
npm run dev
```

Nu körs appen på `http://localhost:5173`.

### Projektstrukturen

Vite skapar denna struktur åt oss:

```
my-app/
├── index.html
├── package.json
├── vite.config.js
├── public/
└── src/
    ├── main.jsx        # Entry point
    ├── App.jsx          # Huvud-component
    ├── App.css
    └── index.css
```

De viktigaste filerna:

- `index.html` — HTML-sidan som laddar vår app
- `src/main.jsx` — startpunkten som renderar vår React-app
- `src/App.jsx` — vår första component

### Entry point: main.jsx

`main.jsx` kopplar ihop React med HTML-sidan:

```jsx
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";
import App from "./App.jsx";
import "./index.css";

createRoot(document.getElementById("root")).render(
  <StrictMode>
    <App />
  </StrictMode>,
);
```

Det som händer:

1. React hittar elementet med `id="root"` i `index.html`
2. Renderar `App`-componenten inuti det elementet
3. `StrictMode` hjälper oss att hitta problem under utveckling

### Vad är JSX?

`JSX` (JavaScript XML) låter oss skriva HTML-liknande kod direkt i JavaScript. Det ser ut som HTML men kompileras till vanlig JavaScript:

```jsx
function App() {
  return (
    <div>
      <h1>Hej från React!</h1>
      <p>Det här är JSX.</p>
    </div>
  );
}

export default App;
```

JSX kompileras till JavaScript-funktionsanrop bakom kulisserna. Vi behöver inte tänka på det — Vite sköter det automatiskt.

### JSX-regler

JSX liknar HTML men har några viktiga skillnader:

**1. Ett enda rot-element**

En component måste returnera ett enda element. Vill vi returnera flera, omsluter vi dem:

```jsx
// Fungerar inte — två root-element
function App() {
  return (
    <h1>Titel</h1>
    <p>Text</p>
  );
}

// Fungerar — ett root-element
function App() {
  return (
    <div>
      <h1>Titel</h1>
      <p>Text</p>
    </div>
  );
}

// Fungerar också — fragment (inget extra element i DOM:en)
function App() {
  return (
    <>
      <h1>Titel</h1>
      <p>Text</p>
    </>
  );
}
```

**2. className istället för class**

Eftersom `class` är ett reserverat ord i JavaScript använder vi `className`:

```jsx
<div className="container">
  <p className="text-bold">Fetstil</p>
</div>;
```

**3. Alla taggar måste stängas**

I HTML kan vi skriva `<img>` eller `<br>`. I JSX måste alla taggar stängas:

```jsx
<img src="bild.jpg" alt="En bild" />
<br />
<input type="text" />
```

**4. JavaScript-uttryck med {}**

Vi kan använda JavaScript inuti JSX med curly brackets:

```jsx
function App() {
  const name = "React";
  const year = new Date().getFullYear();

  return (
    <div>
      <h1>Hej {name}!</h1>
      <p>Året är {year}.</p>
      <p>2 + 2 = {2 + 2}</p>
    </div>
  );
}
```

Allt som är ett JavaScript-uttryck fungerar: variabler, matematiska operationer, funktionsanrop, ternary-operatorer.

### Rendera variabler och uttryck

Vi kan rendera olika typer av data i JSX:

```jsx
function App() {
  const title = "Min app";
  const isLoggedIn = true;
  const items = ["Äpple", "Banan", "Citron"];

  return (
    <div>
      <h1>{title}</h1>
      <p>Status: {isLoggedIn ? "Inloggad" : "Utloggad"}</p>
      <p>Antal: {items.length}</p>
    </div>
  );
}
```

Saker som **inte** kan renderas direkt: objekt ger ett felmeddelande ("Objects are not valid as a React child"), medan `{true}`, `{false}`, `{null}` och `{undefined}` renderar ingenting — det är faktiskt praktiskt som vi kommer se senare med conditional rendering.

## I praktiken

En enkel profilkorts-component som visar hur JSX används i ett mer realistiskt scenario:

```jsx
function App() {
  const user = {
    name: "Anna Svensson",
    role: "Frontend Developer",
    avatar: "https://i.pravatar.cc/150?img=32",
    skills: ["React", "JavaScript", "CSS"],
  };

  return (
    <div className="profile-card">
      <img className="avatar" src={user.avatar} alt={user.name} />
      <h2>{user.name}</h2>
      <p className="role">{user.role}</p>
      <p>{user.skills.length} skills</p>
    </div>
  );
}

export default App;
```

Notera:

- Vi använder ett JavaScript-objekt för att hålla data
- `{}` används för att sätta in värden i JSX
- `className` för CSS-klasser
- `export default` gör att andra filer kan importera componenten

## Vanliga misstag

**Glömmer att stänga taggar**

```jsx
// Fel
<img src="bild.jpg">

// Rätt
<img src="bild.jpg" />
```

**Använder class istället för className**

```jsx
// Fel — fungerar men ger en varning
<div class="container"></div>

// Rätt
<div className="container"></div>
```

**Försöker returnera flera root-element**

```jsx
// Fel
return (
  <h1>Hej</h1>
  <p>Tjena</p>
);

// Rätt — omslut med fragment
return (
  <>
    <h1>Hej</h1>
    <p>Tjena</p>
  </>
);
```

**Försöker rendera ett objekt**

```jsx
const user = { name: "Anna" };

// Fel — "Objects are not valid as a React child"
return <p>{user}</p>;

// Rätt — plocka ut värdet
return <p>{user.name}</p>;
```

## Sammanfattning

- React är ett komponentbaserat bibliotek för att bygga UI deklarativt
- `Vite` används för att skapa och köra React-projekt snabbt
- `JSX` låter oss skriva HTML-liknande kod i JavaScript
- Viktiga JSX-regler: en rot, `className`, stäng alla taggar, `{}` för JavaScript
- `main.jsx` är entry point som kopplar React till HTML-sidan
