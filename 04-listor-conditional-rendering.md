# Listor och conditional rendering

## Varför?

De flesta appar visar listor — produkter, användare, meddelanden, sökresultat. Och vi vill ofta visa olika saker beroende på situationen: en laddningsindikator medan data hämtas, ett felmeddelande om något gick fel, eller "Inga resultat" om listan är tom.

I React renderar vi listor med JavaScripts `.map()` och visar saker villkorligt med ternary-operatorer, `&&` och early return. Ingen ny syntax — bara JavaScript vi redan kan.

## Hur fungerar det?

### Rendera listor med .map()

`.map()` transformerar en array till JSX-element:

```jsx
function FruitList() {
  const fruits = ["Äpple", "Banan", "Citron"];

  return (
    <ul>
      {fruits.map((fruit) => (
        <li>{fruit}</li>
      ))}
    </ul>
  );
}
```

Det fungerar, men React ger oss en varning: varje element i en lista behöver en `key`.

### Key-propen

`key` är en speciell prop som hjälper React att hålla koll på vilka element som lagts till, ändrats eller tagits bort. Bäst är att använda ett unikt ID från datan:

```jsx
function UserList() {
  const users = [
    { id: 1, name: "Anna" },
    { id: 2, name: "Erik" },
    { id: 3, name: "Sara" },
  ];

  return (
    <ul>
      {users.map((user) => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  );
}
```

Har datan inget ID kan index fungera som key i enkla fall, men om listan kan sorteras, filtreras eller ändras kan det ge buggar:

```jsx
function FruitList() {
  const fruits = ["Äpple", "Banan", "Citron"];

  return (
    <ul>
      {fruits.map((fruit, index) => (
        <li key={index}>{fruit}</li>
      ))}
    </ul>
  );
}
```

**Tumregel:** Har datan ett ID? Använd det som key. Annars funkar index.

### Rendera en lista med komponenter

I praktiken renderar vi oftast components, inte bara `<li>`-element:

```jsx
function ProductList() {
  const products = [
    { id: 1, name: "Tangentbord", price: 899 },
    { id: 2, name: "Mus", price: 499 },
    { id: 3, name: "Skärm", price: 3499 },
  ];

  return (
    <div>
      {products.map((product) => (
        <ProductCard
          key={product.id}
          name={product.name}
          price={product.price}
        />
      ))}
    </div>
  );
}
```

Observera att `key` är en speciell prop som React använder internt — den skickas inte vidare till komponenten och går alltså inte att läsa som `props.key` i `ProductCard`.

### Filtrera listor

Vi kan kedja `.filter()` före `.map()`:

```jsx
function CheapProducts() {
  const products = [
    { id: 1, name: "Tangentbord", price: 899 },
    { id: 2, name: "Mus", price: 499 },
    { id: 3, name: "Skärm", price: 3499 },
  ];

  return (
    <div>
      <h2>Produkter under 1000 kr</h2>
      {products
        .filter((product) => product.price < 1000)
        .map((product) => (
          <p key={product.id}>
            {product.name} — {product.price} kr
          </p>
        ))}
    </div>
  );
}
```

Nu när vi vet hur vi renderar och filtrerar listor, låt oss titta på hur vi kan visa olika innehåll beroende på villkor.

### Conditional rendering med ternary

Ternary-operatorn (`villkor ? a : b`) är det vanligaste sättet att visa antingen det ena eller det andra:

```jsx
function Greeting({ isLoggedIn }) {
  return (
    <div>
      {isLoggedIn ? <p>Välkommen tillbaka!</p> : <p>Logga in för att fortsätta.</p>}
    </div>
  );
}
```

### Conditional rendering med &&

Om vi bara vill visa något *om* ett villkor är sant (och inget annars) använder vi `&&`:

```jsx
function Notification({ count }) {
  return (
    <div>
      <h1>Inkorg</h1>
      {count > 0 && <p>Du har {count} nya meddelanden.</p>}
    </div>
  );
}
```

**Varning:** Undvik att använda tal med `&&`. `{0 && <p>Text</p>}` renderar `0` på skärmen, inte ingenting. Använd istället ett explicit boolean-villkor:

```jsx
// Fel — visar "0" om count är 0
{count && <p>Meddelanden: {count}</p>}

// Rätt
{count > 0 && <p>Meddelanden: {count}</p>}
```

### Early return

Ibland vill vi avbryta renderingen tidigt. Det funkar bra i toppen av en component:

```jsx
function UserProfile({ user }) {
  if (!user) {
    return <p>Ingen användare hittad.</p>;
  }

  return (
    <div>
      <h2>{user.name}</h2>
      <p>{user.email}</p>
    </div>
  );
}
```

### Villkorliga CSS-klasser

Vi kan sätta CSS-klasser baserat på state:

```jsx
function Tab({ label, isActive }) {
  return (
    <button className={isActive ? "tab active" : "tab"}>
      {label}
    </button>
  );
}
```

Behöver vi flera villkor kan vi bygga ihop strängen:

```jsx
function Alert({ type, children }) {
  const className = `alert ${type === "error" ? "alert-error" : "alert-info"}`;

  return <div className={className}>{children}</div>;
}
```

## I praktiken

En sökbar lista som kombinerar state, listor, filtrering och conditional rendering:

```jsx
import { useState } from "react";

function ContactList() {
  const [search, setSearch] = useState("");

  const contacts = [
    { id: 1, name: "Anna Svensson", email: "anna@example.com" },
    { id: 2, name: "Erik Lindgren", email: "erik@example.com" },
    { id: 3, name: "Sara Johansson", email: "sara@example.com" },
    { id: 4, name: "Johan Karlsson", email: "johan@example.com" },
  ];

  const filtered = contacts.filter((contact) =>
    contact.name.toLowerCase().includes(search.toLowerCase())
  );

  return (
    <div>
      <h1>Kontakter</h1>
      <input
        value={search}
        onChange={(e) => setSearch(e.target.value)}
        placeholder="Sök kontakt..."
      />

      {filtered.length === 0 ? (
        <p>Inga kontakter hittades.</p>
      ) : (
        <ul>
          {filtered.map((contact) => (
            <li key={contact.id}>
              <strong>{contact.name}</strong> — {contact.email}
            </li>
          ))}
        </ul>
      )}
    </div>
  );
}

export default ContactList;
```

Här ser vi allting samverka: state för sökning, `.filter()` för filtrering, `.map()` för rendering, och ternary för att visa "inga resultat" eller listan.

## Vanliga misstag

**Glömmer key**

```jsx
// Fel — varning i konsolen
{items.map((item) => (
  <li>{item.name}</li>
))}

// Rätt
{items.map((item) => (
  <li key={item.id}>{item.name}</li>
))}
```

**Använder index som key på en lista som ändras**

Om vi sorterar, filtrerar eller tar bort element från listan kan index som key ge konstiga buggar. Använd ett stabilt ID istället.

**Renderar 0 istället för ingenting**

```jsx
// Visar "0" på sidan
{items.length && <List items={items} />}

// Rätt
{items.length > 0 && <List items={items} />}
```

**Glömmer return i .map()**

```jsx
// Fel — returnerar undefined (inget visas)
{items.map((item) => {
  <li key={item.id}>{item.name}</li>
})}

// Rätt — med explicit return
{items.map((item) => {
  return <li key={item.id}>{item.name}</li>;
})}

// Rätt — med implicit return (parenteser)
{items.map((item) => (
  <li key={item.id}>{item.name}</li>
))}
```

## Sammanfattning

- `.map()` transformerar arrayer till JSX — det är så vi renderar listor i React
- Varje element i en lista behöver en unik `key` — använd ID om det finns
- Ternary (`? :`) för "visa A eller B", `&&` för "visa A om sant"
- Early return fungerar bra för att hantera edge cases i toppen av componenten
- Kedja `.filter()` med `.map()` för filtrerade listor
