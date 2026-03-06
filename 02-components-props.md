# Components och props

## Varför?

Tänk dig att du bygger en sida med 20 produktkort. Utan components kopierar du samma HTML 20 gånger. Ändrar du designen måste du uppdatera alla 20 ställen. Det funkar inte.

Components löser det. Vi skapar en `ProductCard`-component en gång och återanvänder den med olika data. Ändrar vi designen behöver vi bara ändra på ett ställe. Det ger oss:

- **Återanvändbarhet** — samma component på flera ställen med olika data
- **Läsbarhet** — varje component har ett tydligt ansvar, lättare att förstå koden
- **Underhåll** — en ändring på ett ställe påverkar alla användningar

`Props` (kort för "properties") är hur vi skickar data till en component. Precis som en funktion tar emot argument tar en component emot props.

## Hur fungerar det?

### Skapa en component

En component är en JavaScript-funktion som returnerar JSX. Namnet ska börja med stor bokstav:

```jsx
function Greeting() {
  return <h1>Hej från min component!</h1>;
}
```

Vi kan använda den som en HTML-tagg:

```jsx
function App() {
  return (
    <div>
      <Greeting />
      <Greeting />
    </div>
  );
}
```

### Filer och import/export

Varje component bor i sin egen fil. Filnamnet matchar component-namnet:

```jsx
// Greeting.jsx
function Greeting() {
  return <h1>Hej!</h1>;
}

export default Greeting;
```

```jsx
// App.jsx
import Greeting from "./Greeting";

function App() {
  return <Greeting />;
}
```

`export default` gör componenten tillgänglig för andra filer. `import` hämtar den.

Det finns två sätt att exportera:

```jsx
// Default export — en per fil (vanligast för components)
export default Greeting;
import Greeting from "./Greeting"; // Valfritt namn vid import

// Named export — kan ha flera per fil
export function Greeting() { ... }
import { Greeting } from "./Greeting"; // Måste matcha namnet
```

Vi använder **default export** i de flesta fallen för components.

### Skicka data med props

Props låter oss skicka data till en component:

```jsx
function Greeting({ name }) {
  return <h1>Hej {name}!</h1>;
}

function App() {
  return (
    <div>
      <Greeting name="Anna" />
      <Greeting name="Erik" />
    </div>
  );
}
```

Vi skickar `name="Anna"` som ett attribut. Componenten tar emot det som en prop och visar värdet. Detta liknar parametrar i funktioner väldigt mycket, och fungerar genom faktiska parametrar.

### Destructuring av props

Props kommer som ett objekt. Vi destrukturerar direkt i parametern:

```jsx
// Med destructuring (rekommenderat)
function UserCard({ name, age, role }) {
  return (
    <div>
      <h2>{name}</h2>
      <p>{age} år, {role}</p>
    </div>
  );
}

// Utan destructuring (funkar men mer att skriva)
function UserCard(props) {
  return (
    <div>
      <h2>{props.name}</h2>
      <p>{props.age} år, {props.role}</p>
    </div>
  );
}
```

Vi kan skicka alla typer av data som props — strängar, tal, booleans, arrayer, objekt och funktioner:

```jsx
<UserCard name="Anna" age={28} role="Developer" />;
```

Notera: strängar omges av citattecken, allt annat av `{}`.

### Standardvärden (default values)

Vi kan sätta standardvärden om en prop inte skickas med. Det gör att componenten fungerar även utan att alla props skickas:

```jsx
function Button({ text = "Klicka", color = "blue" }) {
  return <button style={{ color: color }}>{text}</button>;
}

// Använder default-värden
<Button />

// Överskriver text men behåller default-color
<Button text="Skicka" />
```

Det är ett bra mönster för props som har ett "normalt" fall. Props utan default-värden är i praktiken obligatoriska — componenten kan krascha eller visa `undefined` om de saknas.

### children-propen

Allt vi placerar mellan en components öppnings- och stängningstagg blir `children`:

```jsx
function Card({ children }) {
  return <div className="card">{children}</div>;
}

function App() {
  return (
    <Card>
      <h2>Rubrik</h2>
      <p>Lite text i kortet.</p>
    </Card>
  );
}
```

`children` är kraftfullt — det gör att vi kan skapa wrapper-components som inte behöver veta vad de omsluter.

### Kombinera components

Styrkan med components är att vi bygger ihop dem:

```jsx
function Avatar({ src, alt }) {
  return <img className="avatar" src={src} alt={alt} />;
}

function UserInfo({ name, role }) {
  return (
    <div>
      <h3>{name}</h3>
      <p>{role}</p>
    </div>
  );
}

function UserCard({ user }) {
  return (
    <div className="user-card">
      <Avatar src={user.avatar} alt={user.name} />
      <UserInfo name={user.name} role={user.role} />
    </div>
  );
}
```

Varje component har ett ansvar. `Avatar` visar en bild, `UserInfo` visar textinfo, `UserCard` sätter ihop dem.

### När ska man dela upp i components?

Det finns inga absoluta regler, men här är tecken på att det är dags att bryta ut en ny component:

- **Duplicering** — samma JSX-struktur upprepas med olika data
- **Flera ansvarsområden** — componenten hämtar data, hanterar formulär OCH renderar en lista
- **Blir svår att överblicka** — mer än ~50-80 rader JSX
- **En del kan återanvändas** — t.ex. en knapp med specifik styling som används på flera ställen

**Tumregel:** Varje component ska göra en sak. Om du kan beskriva en component med "den gör X **och** Y" är det ofta två components.

Bryt inte ut för tidigt. Tre likadana rader kod är bättre än en prematur abstraktion. Vänta tills du ser ett tydligt mönster eller duplicering.

## I praktiken

En produktlista där vi använder components och props:

```jsx
// ProductCard.jsx
function ProductCard({ name, price, inStock }) {
  return (
    <div className="product-card">
      <h3>{name}</h3>
      <p>{price} kr</p>
      <p>{inStock ? "I lager" : "Slut"}</p>
    </div>
  );
}

export default ProductCard;
```

```jsx
// App.jsx
import ProductCard from "./ProductCard";

function App() {
  return (
    <div className="product-list">
      <h1>Produkter</h1>
      <ProductCard name="Tangentbord" price={899} inStock={true} />
      <ProductCard name="Mus" price={499} inStock={true} />
      <ProductCard name="Skärm" price={3499} inStock={false} />
    </div>
  );
}
```

Tre produktkort som alla delar samma design men visar olika data. Vill vi ändra designen behöver vi bara ändra `ProductCard`.

## Vanliga misstag

**Glömmer stor bokstav på component-namn**

```jsx
// Fel — React tror det är en vanlig HTML-tagg
function greeting() {
  return <h1>Hej!</h1>;
}

// Rätt
function Greeting() {
  return <h1>Hej!</h1>;
}
```

**Försöker ändra props inuti componenten**

```jsx
// Fel — props är read-only
function Greeting(props) {
  props.name = "Hacked"; // Gör inte detta! React ignorerar mutationen.
  return <h1>{props.name}</h1>;
}
```

Att mutera props-objektet direkt bryter mot Reacts dataflöde. React upptäcker inte ändringen, så UI:t uppdateras inte som förväntat. Props ägs av föräldern — componenten ska bara läsa dem.

**Glömmer {} runt icke-strängvärden**

```jsx
// Fel — skickar strängen "28", inte talet 28
<UserCard age="28" />

// Rätt
<UserCard age={28} />

// Fel — skickar strängen "true", inte boolean
<UserCard inStock="true" />

// Rätt
<UserCard inStock={true} />
```

**Gör componenten för stor**

Om en component är längre än ~50-80 rader eller gör flera saker, dela upp den. Se "När ska man dela upp i components?" ovan för vägledning.

## Sammanfattning

- En component är en funktion som returnerar JSX — en återanvändbar UI-byggsten
- Props skickar data från förälder till barn, precis som funktionsargument
- Destrukturera props direkt i parametern för renare kod
- `children` låter oss bygga flexibla wrapper-components
- Props är read-only — componenten äger inte sin egen data
