# Formulär och controlled components

## Varför?

Formulär är överallt — inloggning, sökfält, kontaktformulär, inställningar. I vanlig HTML hanterar webbläsaren formulärens state själv. Men i React vill vi att React äger all data, så att vi kan validera, transformera och reagera på ändringar direkt.

Det här konceptet kallas **controlled components** — React kontrollerar formulärelementens värde via state.

## Hur fungerar det?

### Controlled vs uncontrolled

I ett **controlled** input-fält sätter React värdet och lyssnar på ändringar:

```jsx
import { useState } from "react";

function SearchBar() {
  const [query, setQuery] = useState("");

  return (
    <input
      value={query}
      onChange={(e) => setQuery(e.target.value)}
      placeholder="Sök..."
    />
  );
}
```

`value={query}` gör att React styr vad som visas. `onChange` uppdaterar state varje gång användaren skriver. Det skapar en loop: användaren skriver → state uppdateras → inputen visar nya state.

### Text-input

Det vanligaste fallet:

```jsx
function NameForm() {
  const [name, setName] = useState("");

  return (
    <div>
      <label htmlFor="name">Namn:</label>
      <input
        id="name"
        type="text"
        value={name}
        onChange={(e) => setName(e.target.value)}
      />
      <p>Hej {name || "..."}!</p>
    </div>
  );
}
```

Notera: vi använder `htmlFor` istället för `for` i labels, precis som vi använder `className` istället för `class`.

### Textarea

I HTML har `<textarea>` sitt innehåll mellan taggarna. I React använder vi `value` precis som med input:

```jsx
function CommentForm() {
  const [comment, setComment] = useState("");

  return (
    <textarea
      value={comment}
      onChange={(e) => setComment(e.target.value)}
      placeholder="Skriv en kommentar..."
    />
  );
}
```

### Select

Samma mönster — `value` på select-elementet:

```jsx
function CategoryPicker() {
  const [category, setCategory] = useState("all");

  return (
    <select value={category} onChange={(e) => setCategory(e.target.value)}>
      <option value="all">Alla kategorier</option>
      <option value="electronics">Elektronik</option>
      <option value="books">Böcker</option>
      <option value="clothing">Kläder</option>
    </select>
  );
}
```

### Checkbox

Checkboxar använder `checked` istället för `value`:

```jsx
function AgreementBox() {
  const [agreed, setAgreed] = useState(false);

  return (
    <label>
      <input
        type="checkbox"
        checked={agreed}
        onChange={(e) => setAgreed(e.target.checked)}
      />
      Jag godkänner villkoren
    </label>
  );
}
```

### Radioknappar

Radioknappar fungerar som checkboxar, men vi jämför `checked` mot det valda värdet:

```jsx
function ColorPicker() {
  const [color, setColor] = useState("red");

  return (
    <div>
      <label>
        <input
          type="radio"
          name="color"
          value="red"
          checked={color === "red"}
          onChange={(e) => setColor(e.target.value)}
        />
        Röd
      </label>
      <label>
        <input
          type="radio"
          name="color"
          value="blue"
          checked={color === "blue"}
          onChange={(e) => setColor(e.target.value)}
        />
        Blå
      </label>
    </div>
  );
}
```

### Hantera formulärinlämning

Vi lyssnar på `onSubmit` och förhindrar sidladdning med `preventDefault()`:

```jsx
function LoginForm() {
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");

  function handleSubmit(e) {
    e.preventDefault();
    console.log("Loggar in med:", email, password);
  }

  return (
    <form onSubmit={handleSubmit}>
      <input
        type="email"
        value={email}
        onChange={(e) => setEmail(e.target.value)}
        placeholder="E-post"
      />
      <input
        type="password"
        value={password}
        onChange={(e) => setPassword(e.target.value)}
        placeholder="Lösenord"
      />
      <button type="submit">Logga in</button>
    </form>
  );
}
```

`e.preventDefault()` stoppar formuläret från att ladda om sidan — standardbeteendet i HTML.

### Flera inputs med en handler

Med många fält kan vi använda `name`-attributet och en gemensam handler:

```jsx
function RegistrationForm() {
  const [formData, setFormData] = useState({
    name: "",
    email: "",
    age: "",
  });

  function handleChange(e) {
    const { name, value } = e.target;
    setFormData((prev) => ({
      ...prev,
      [name]: value,
    }));
  }

  function handleSubmit(e) {
    e.preventDefault();
    console.log("Registrering:", formData);
  }

  return (
    <form onSubmit={handleSubmit}>
      <input name="name" value={formData.name} onChange={handleChange} placeholder="Namn" />
      <input name="email" value={formData.email} onChange={handleChange} placeholder="E-post" />
      <input name="age" value={formData.age} onChange={handleChange} placeholder="Ålder" />
      <button type="submit">Registrera</button>
    </form>
  );
}
```

`[name]: value` är computed property names — vi sätter rätt nyckel i objektet baserat på inputens `name`. Om `name` är `'email'` och `value` är `'test@test.se'` blir resultatet `{ ...prev, email: 'test@test.se' }`.

### Enkel validering

Vi kan validera i handleSubmit och visa felmeddelanden:

```jsx
function ContactForm() {
  const [email, setEmail] = useState("");
  const [message, setMessage] = useState("");
  const [error, setError] = useState("");

  function handleSubmit(e) {
    e.preventDefault();

    if (email.trim() === "") {
      setError("E-post krävs");
      return;
    }

    if (message.trim() === "") {
      setError("Meddelande krävs");
      return;
    }

    setError("");
    console.log("Skickar:", { email, message });
  }

  return (
    <form onSubmit={handleSubmit}>
      {error && <p className="error">{error}</p>}
      <input
        type="email"
        value={email}
        onChange={(e) => setEmail(e.target.value)}
        placeholder="E-post"
      />
      <textarea
        value={message}
        onChange={(e) => setMessage(e.target.value)}
        placeholder="Meddelande"
      />
      <button type="submit">Skicka</button>
    </form>
  );
}
```

### Nollställa formuläret

Efter att formuläret skickats vill vi ofta rensa fälten:

```jsx
function handleSubmit(e) {
  e.preventDefault();
  console.log("Skickar:", { name, email });

  // Nollställ
  setName("");
  setEmail("");
}
```

## I praktiken

Ett komplett formulär för att lägga till en produkt:

```jsx
import { useState } from "react";

function AddProductForm({ onAdd }) {
  const [name, setName] = useState("");
  const [price, setPrice] = useState("");
  const [category, setCategory] = useState("electronics");
  const [error, setError] = useState("");

  function handleSubmit(e) {
    e.preventDefault();

    if (name.trim() === "") {
      setError("Produktnamn krävs");
      return;
    }

    if (price === "" || Number(price) <= 0) {
      setError("Ange ett giltigt pris");
      return;
    }

    setError("");
    onAdd({
      name: name.trim(),
      price: Number(price),
      category,
    });

    setName("");
    setPrice("");
    setCategory("electronics");
  }

  return (
    <form onSubmit={handleSubmit} className="product-form">
      <h2>Lägg till produkt</h2>

      {error && <p className="error">{error}</p>}

      <label>
        Namn:
        <input
          type="text"
          value={name}
          onChange={(e) => setName(e.target.value)}
        />
      </label>

      <label>
        Pris (kr):
        <input
          type="number"
          value={price}
          onChange={(e) => setPrice(e.target.value)}
        />
      </label>

      <label>
        Kategori:
        <select value={category} onChange={(e) => setCategory(e.target.value)}>
          <option value="electronics">Elektronik</option>
          <option value="books">Böcker</option>
          <option value="clothing">Kläder</option>
        </select>
      </label>

      <button type="submit">Lägg till</button>
    </form>
  );
}

export default AddProductForm;
```

Componenten tar emot en `onAdd`-callback som prop. När formuläret skickas validerar vi, anropar callbacken med datan, och nollställer fälten.

## Vanliga misstag

**Glömmer value på inputen**

```jsx
// Uncontrolled — React styr inte värdet
<input onChange={(e) => setName(e.target.value)} />

// Controlled — React äger värdet
<input value={name} onChange={(e) => setName(e.target.value)} />
```

Utan `value` kan vi inte nollställa fältet eller garantera att det visar rätt state.

**Glömmer preventDefault**

```jsx
// Fel — sidan laddas om
function handleSubmit() {
  console.log("Skickar formulär");
}

// Rätt
function handleSubmit(e) {
  e.preventDefault();
  console.log("Skickar formulär");
}
```

**Sätter initialt state till undefined**

```jsx
// Fel — warning om "uncontrolled to controlled"
const [name, setName] = useState();

// Rätt
const [name, setName] = useState("");
```

Om initialt state är `undefined` betraktar React inputen som uncontrolled. Sätt alltid ett startvärde som matchar typen — `""` för text, `false` för checkbox.

**Muterar state-objektet direkt**

```jsx
// Fel — muterar befintligt objekt
formData.name = "Nytt namn";
setFormData(formData);

// Rätt — skapar nytt objekt med spread
setFormData((prev) => ({ ...prev, name: "Nytt namn" }));
```

## Sammanfattning

- Controlled components: React styr formulärvärden via `value` + `onChange`
- Alla input-typer följer samma mönster: state-variabel + setter i onChange
- `onSubmit` + `preventDefault()` hanterar formulärinlämning utan sidladdning
- Validera i handleSubmit och visa felmeddelanden med conditional rendering
- Nollställ fälten genom att sätta state tillbaka till startvärden
