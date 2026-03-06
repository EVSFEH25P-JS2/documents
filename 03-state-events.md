# State och events

## Varför?

Hittills har våra components visat statisk data. Men riktiga appar är interaktiva — användaren klickar, skriver, navigerar. Vi behöver ett sätt att hantera data som ändras över tid och ett sätt att reagera på användarens handlingar.

`State` är data som en component äger och kan ändra. När state ändras uppdaterar React automatiskt det som visas på skärmen. Vi behöver inte manuellt pilla med DOM:en — vi uppdaterar state och React sköter resten.

`Events` är hur vi fångar användarens interaktioner: klick, tangenttryckningar, formulärinmatning.

## Hur fungerar det?

### useState

`useState` är en hook som ger oss state i en component:

```jsx
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>Antal: {count}</p>
      <button onClick={() => setCount(count + 1)}>Öka</button>
    </div>
  );
}
```

`useState(0)` returnerar en array med två saker:

1. **Värdet** — `count` (börjar på `0`)
2. **Setter-funktionen** — `setCount` (uppdaterar värdet)

Vi destrukturerar dem och namnger dem själva. Konventionen är `[something, setSomething]`.

### Vad händer vid en state-uppdatering?

Så här ser flödet ut:

1. Användaren klickar på knappen
2. `setCount(count + 1)` anropas
3. React uppdaterar värdet av `count`
4. React kör componenten igen (re-render)
5. Nytt JSX med det uppdaterade värdet visas på skärmen

Vi ändrar aldrig state direkt — vi använder alltid setter-funktionen:

```jsx
// Fel — React vet inte att något ändrats
count = count + 1;

// Rätt — triggar en re-render
setCount(count + 1);
```

### Event handling

React har event-handlers som liknar HTML men med camelCase. Event-handlers får automatiskt ett event-objekt (ofta kallat `e`) som argument. Via `e.target` kan man komma åt det DOM-element som triggade eventet, till exempel `e.target.value` för att läsa ett input-fälts värde.

```jsx
function App() {
  function handleClick() {
    console.log("Klickad!");
  }

  return <button onClick={handleClick}>Klicka mig</button>;
}
```

Viktigt: vi skickar funktionen som referens (`handleClick`), inte anropar den (`handleClick()`).

Vanliga events:

| Event          | Används för               |
| -------------- | ------------------------- |
| `onClick`      | Klick på knappar, element |
| `onChange`     | Input-fält ändras         |
| `onSubmit`     | Formulär skickas          |
| `onMouseEnter` | Muspekare hovrar          |
| `onKeyDown`    | Tangent trycks ner        |

### Inline vs separata handlers

Enkla handlers kan skrivas inline. Mer komplexa bör vara separata funktioner:

```jsx
function App() {
  const [count, setCount] = useState(0);

  // Separat funktion — lättare att läsa vid mer logik
  function handleReset() {
    setCount(0);
    console.log("Räknaren nollställd");
  }

  return (
    <div>
      <p>{count}</p>
      {/* Inline — ok för enkla fall */}
      <button onClick={() => setCount(count + 1)}>+1</button>
      {/* Separat funktion */}
      <button onClick={handleReset}>Nollställ</button>
    </div>
  );
}
```

### Uppdatera state baserat på tidigare state

Om det nya state-värdet beror på det gamla, använd en funktion (functional update):

```jsx
function handleClick() {
  // Båda använder samma "count" från denna render,
  // så om count är 0 blir resultatet 1, inte 2.
  setCount(count + 1);
  setCount(count + 1); // Samma värde som ovan — skriver över!
}

function handleClickCorrect() {
  // Functional update läser alltid senaste värdet,
  // så resultatet blir 2.
  setCount((prev) => prev + 1);
  setCount((prev) => prev + 1);
}
```

Functional update garanterar att vi alltid jobbar med det senaste värdet, även om React batchat flera uppdateringar.

### Flera state-variabler

En component kan ha flera state-variabler:

```jsx
function SignupForm() {
  const [name, setName] = useState("");
  const [email, setEmail] = useState("");
  const [agreed, setAgreed] = useState(false);

  return (
    <div>
      <input value={name} onChange={(e) => setName(e.target.value)} />
      <input value={email} onChange={(e) => setEmail(e.target.value)} />
      <label>
        <input
          type="checkbox"
          checked={agreed}
          onChange={(e) => setAgreed(e.target.checked)}
        />
        Jag godkänner villkoren
      </label>
    </div>
  );
}
```

Varje state-variabel uppdateras oberoende av de andra.

### State är lokalt

State tillhör den specifika component-instansen. Två `Counter`-components har var sin `count`:

```jsx
function App() {
  return (
    <div>
      <Counter /> {/* Egen count */}
      <Counter /> {/* Egen count */}
    </div>
  );
}
```

Klickar vi på den ena räknaren påverkas inte den andra.

### Lifting state up

Ibland behöver två syskonelement dela samma data. Då flyttar vi state till deras gemensamma förälder:

```jsx
function App() {
  const [score, setScore] = useState(0);

  return (
    <div>
      <ScoreDisplay score={score} />
      <ScoreButton onScore={() => setScore((prev) => prev + 1)} />
    </div>
  );
}

function ScoreDisplay({ score }) {
  return <p>Poäng: {score}</p>;
}

function ScoreButton({ onScore }) {
  return <button onClick={onScore}>+1 poäng</button>;
}
```

State bor i `App`, och båda barnen får tillgång via props. Vi går igenom detta mer i detalj senare i kursen.

## I praktiken

En todo-app som visar state och events i aktion:

```jsx
import { useState } from "react";

function TodoApp() {
  const [todos, setTodos] = useState([]);
  const [input, setInput] = useState("");

  function handleAdd() {
    if (input.trim() === "") return;

    setTodos((prev) => [...prev, input]);
    setInput("");
  }

  function handleRemove(index) {
    setTodos((prev) => prev.filter((_, i) => i !== index));
  }

  return (
    <div>
      <h1>Todos</h1>
      <input
        value={input}
        onChange={(e) => setInput(e.target.value)}
        placeholder="Ny todo..."
      />
      <button onClick={handleAdd}>Lägg till</button>

      <ul>
        {todos.map((todo, index) => (
          <li key={index}>
            {todo}
            <button onClick={() => handleRemove(index)}>Ta bort</button>
          </li>
        ))}
      </ul>
    </div>
  );
}

export default TodoApp;
```

Denna component:

- Håller en lista av todos i state
- Har ett input-fält kopplat till state
- Lägger till nya todos när vi klickar "Lägg till"
- Tar bort todos via en callback som får index

## Vanliga misstag

**Ändrar state direkt istället för att använda setter**

```jsx
// Fel — muterar state direkt, ingen re-render
const [items, setItems] = useState(["a", "b"]);
items.push("c");

// Rätt — skapar en ny array
setItems((prev) => [...prev, "c"]);
```

State ska aldrig muteras direkt. Skapa alltid ett nytt värde.

**Anropar funktionen istället för att skicka referens**

```jsx
// Fel — handleClick körs direkt vid render
<button onClick={handleClick()}>Klicka</button>

// Rätt — skickar referens, körs vid klick
<button onClick={handleClick}>Klicka</button>

// Rätt — behöver skicka argument? Omslut med arrow function
<button onClick={() => handleClick(id)}>Klicka</button>
```

**Förväntar sig att state uppdateras direkt**

```jsx
const [count, setCount] = useState(0);

function handleClick() {
  setCount(count + 1);
  console.log(count); // Fortfarande 0! State uppdateras vid nästa render.
}
```

State-uppdateringar appliceras inte direkt — de köas och appliceras vid nästa render. Det nya värdet finns alltså inte tillgängligt direkt efter `set`-anropet.

## Sammanfattning

- `useState` ger en component data som kan ändras över tid
- Setter-funktionen (`setSomething`) triggar en re-render automatiskt
- Events som `onClick` och `onChange` fångar användarinteraktioner
- Mutera aldrig state direkt — skapa alltid ett nytt värde
- State är lokalt per component-instans — lyft det uppåt vid behov
