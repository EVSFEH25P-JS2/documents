# Component patterns och komposition

## Varför?

När en React-app växer från tre components till trettio börjar saker trassla till sig. Logik dupliceras, components sväller till hundratals rader, och det blir oklart var state egentligen hör hemma.

Component patterns är beprövade sätt att organisera kod så att den förblir läsbar, återanvändbar och enkel att ändra. Vi behöver inget extra bibliotek — React ger oss verktygen redan från start.

## Hur fungerar det?

### Komposition över arv

I många språk löser man koddelning med arv (inheritance). I React använder vi istället **komposition** — vi bygger ihop små, fokuserade components till större helheter:

```jsx
function Page() {
  return (
    <Card>
      <CardHeader title="Användare" />
      <UserList />
    </Card>
  );
}
```

Tankesättet: bygg lego, inte en arvshierarki.

### children — wrapper- och layout-components

`children`-propen är nyckeln till komposition. Den låter en component wrappa vad som helst utan att behöva känna till innehållet:

```jsx
function Card({ children }) {
  return <div className="card">{children}</div>;
}

function PageLayout({ children }) {
  return (
    <div className="page">
      <Header />
      <main className="content">{children}</main>
      <Footer />
    </div>
  );
}

function Dashboard() {
  return (
    <PageLayout>
      <Card>
        <h2>Statistik</h2>
        <p>Totalt 42 användare</p>
      </Card>
    </PageLayout>
  );
}
```

`PageLayout` bryr sig inte om vad som renderas inuti — anroparen bestämmer innehållet. Det gör componenten extremt återanvändbar.

### Lifting state up

När två syskon-components behöver dela samma data lyfter vi state till deras gemensamma förälder:

```jsx
function TemperatureConverter() {
  const [celsius, setCelsius] = useState("");
  const fahrenheit = celsius !== "" ? (celsius * 9) / 5 + 32 : "";

  return (
    <div>
      <TemperatureInput
        label="Celsius"
        value={celsius}
        onChange={setCelsius}
      />
      <TemperatureInput
        label="Fahrenheit"
        value={fahrenheit}
        onChange={(f) => setCelsius(((f - 32) * 5) / 9)}
      />
    </div>
  );
}

function TemperatureInput({ label, value, onChange }) {
  return (
    <label>
      {label}
      <input value={value} onChange={(e) => onChange(e.target.value)} />
    </label>
  );
}
```

Regeln: om två components behöver samma state, flytta det uppåt tills båda kan nå det. Behövs det över hela appen? Använd Zustand istället.

### Container vs presentational components

Ett vanligt mönster är att separera logik (datahämtning, state) från UI (rendering):

```jsx
// Container — hanterar logik och data
function UserListContainer() {
  const [users, setUsers] = useState([]);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    fetch("https://api.example.com/users")
      .then((res) => res.json())
      .then((data) => {
        setUsers(data);
        setLoading(false);
      });
  }, []);

  if (loading) return <p>Laddar...</p>;

  return <UserList users={users} />;
}

// Presentational — renderar bara UI
function UserList({ users }) {
  return (
    <ul>
      {users.map((user) => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  );
}
```

Fördelen: `UserList` går att återanvända, testa och förstå utan att bry sig om var datan kommer ifrån.

### Custom hooks — extrahera återanvändbar logik

När samma logik dyker upp i flera components bryter vi ut den till en **custom hook**. En custom hook är en funktion som börjar med `use` och kan använda andra hooks:

```jsx
function useFetch(url) {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    setLoading(true);
    fetch(url)
      .then((res) => {
        if (!res.ok) throw new Error("Nätverksfel");
        return res.json();
      })
      .then(setData)
      .catch(setError)
      .finally(() => setLoading(false));
  }, [url]);

  return { data, loading, error };
}
```

Nu kan vilken component som helst hämta data med en rad:

```jsx
function ProductPage({ id }) {
  const { data: product, loading, error } = useFetch(`/api/products/${id}`);

  if (loading) return <p>Laddar...</p>;
  if (error) return <p>Något gick fel.</p>;

  return <h1>{product.name}</h1>;
}
```

Jämför med att kopiera samma `useState` + `useEffect`-block i varje component.

Ett till exempel — `useLocalStorage` som fungerar som `useState` men sparar i webbläsarens localStorage:

```jsx
function useLocalStorage(key, initialValue) {
  // Funktionen körs bara vid första renderingen
  const [value, setValue] = useState(() => {
    try {
      const stored = localStorage.getItem(key);
      return stored !== null ? JSON.parse(stored) : initialValue;
    } catch {
      return initialValue;
    }
  });

  useEffect(() => {
    localStorage.setItem(key, JSON.stringify(value));
  }, [key, value]);

  return [value, setValue];
}

// Används precis som useState
function Settings() {
  const [theme, setTheme] = useLocalStorage("theme", "light");

  return (
    <button onClick={() => setTheme(theme === "light" ? "dark" : "light")}>
      Tema: {theme}
    </button>
  );
}
```

### Dela upp stora components

En component som gör för mycket är svår att förstå. Dags att bryta ut delar:

```jsx
// Före — en stor component
function ProductPage({ id }) {
  // ... fetch-logik, varukorg-logik, recensioner...
  return (
    <div>
      {/* 200 rader JSX */}
    </div>
  );
}

// Efter — uppdelad efter ansvar
function ProductPage({ id }) {
  const { data: product, loading } = useFetch(`/api/products/${id}`);

  if (loading) return <p>Laddar...</p>;

  return (
    <div className="product-page">
      <ProductHeader product={product} />
      <ProductGallery images={product.images} />
      <AddToCartButton product={product} />
      <ReviewSection productId={product.id} />
    </div>
  );
}
```

Varje utbruten component har ett tydligt ansvar och ett tydligt namn. `ProductPage` blir en översikt som är lätt att läsa.

### Props spreading

Ibland bygger vi en wrapper runt ett HTML-element och vill att alla vanliga HTML-attribut ska gå igenom:

```jsx
function Input({ label, id, ...rest }) {
  return (
    <div className="form-field">
      <label htmlFor={id}>{label}</label>
      <input id={id} {...rest} />
    </div>
  );
}

// Anroparen kan använda alla vanliga input-attribut
<Input label="E-post" id="email" type="email" required placeholder="namn@example.se" />
```

`...rest` fångar allt som inte destrukturerades explicit och sprider det på `<input>`.

## I praktiken

En todo-app som kombinerar flera patterns:

```jsx
// hooks/useLocalStorage.js
import { useState, useEffect } from "react";

function useLocalStorage(key, initialValue) {
  const [value, setValue] = useState(() => {
    try {
      const stored = localStorage.getItem(key);
      return stored !== null ? JSON.parse(stored) : initialValue;
    } catch {
      return initialValue;
    }
  });

  useEffect(() => {
    localStorage.setItem(key, JSON.stringify(value));
  }, [key, value]);

  return [value, setValue];
}

export default useLocalStorage;
```

```jsx
// components/AppLayout.jsx
function AppLayout({ children }) {
  return (
    <div className="app">
      <header><h1>Min todo-app</h1></header>
      <main>{children}</main>
    </div>
  );
}
```

```jsx
// components/TodoItem.jsx — presentational
function TodoItem({ todo, onToggle, onDelete }) {
  return (
    <li className={todo.done ? "done" : ""}>
      <input type="checkbox" checked={todo.done} onChange={() => onToggle(todo.id)} />
      <span>{todo.text}</span>
      <button onClick={() => onDelete(todo.id)}>Ta bort</button>
    </li>
  );
}
```

```jsx
// pages/TodoPage.jsx — container, äger state och logik
import { useState } from "react";
import useLocalStorage from "../hooks/useLocalStorage";
import AppLayout from "../components/AppLayout";
import TodoItem from "../components/TodoItem";

function TodoPage() {
  const [todos, setTodos] = useLocalStorage("todos", []);
  const [text, setText] = useState("");

  function addTodo(e) {
    e.preventDefault();
    if (!text.trim()) return;
    setTodos([...todos, { id: Date.now(), text, done: false }]);
    setText("");
  }

  function toggleTodo(id) {
    setTodos(todos.map((t) => (t.id === id ? { ...t, done: !t.done } : t)));
  }

  function deleteTodo(id) {
    setTodos(todos.filter((t) => t.id !== id));
  }

  return (
    <AppLayout>
      <form onSubmit={addTodo}>
        <input
          value={text}
          onChange={(e) => setText(e.target.value)}
          placeholder="Ny todo..."
        />
        <button type="submit">Lägg till</button>
      </form>
      {todos.length === 0 ? (
        <p>Inga todos ännu.</p>
      ) : (
        <ul>
          {todos.map((todo) => (
            <TodoItem
              key={todo.id}
              todo={todo}
              onToggle={toggleTodo}
              onDelete={deleteTodo}
            />
          ))}
        </ul>
      )}
    </AppLayout>
  );
}
```

Varje del har ett jobb: `useLocalStorage` sköter persistens, `AppLayout` hanterar layout, `TodoItem` renderar ett enskilt element, `TodoPage` binder ihop allt.

## Vanliga misstag

**Prop drilling genom många led**

Om en prop passerar genom tre eller fler components som inte använder den — flytta state till Zustand istället.

**Bryter ut för tidigt**

Det är frestande att extrahera allt direkt, men det gör koden svårare att följa om varje component bara är två rader. Börja med en större component och extrahera först när den gör för mycket eller när du behöver återanvända en del.

**Glömmer att children är en prop**

Allt mellan `<Component>` och `</Component>` skickas som `children`. Om wrapper-componenten inte renderar `{children}` försvinner innehållet utan felmeddelande.

**Custom hooks som gör för mycket**

En hook ska lösa ett problem. Om den tar tio parametrar och returnerar tio värden, dela upp den i flera hooks.

## Sammanfattning

- React bygger på **komposition** — små components ihopsatta, inte arv
- `children` gör det möjligt att bygga flexibla wrapper- och layout-components
- Lyft state uppåt till gemensam förälder, eller använd Zustand om det behövs globalt
- Custom hooks bryter ut återanvändbar logik utan att duplicera kod
- Dela upp en stor component när den gör för mycket — varje component ska ha ett tydligt ansvar
