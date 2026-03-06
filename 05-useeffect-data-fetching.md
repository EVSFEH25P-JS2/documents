# useEffect och data fetching

## Varför?

React-components har ett jobb: ta in data, returnera JSX. Men ibland behöver vi göra saker *utanför* det flödet — hämta data från ett API, starta en timer, lyssna på events. Sådant kallas **side effects**.

Vi kan inte bara skriva `fetch()` rakt i component-funktionen. Funktionen körs vid varje render, och vi vill inte skicka ett API-anrop varje gång React uppdaterar skärmen.

`useEffect` ger oss kontroll över *när* side effects körs.

## Hur fungerar det?

### Grundläggande syntax

```jsx
import { useEffect } from "react";

function App() {
  useEffect(() => {
    // Denna kod körs som en side effect
    console.log("Effect kördes!");
  });

  return <p>Hej</p>;
}
```

`useEffect` tar en callback-funktion. Men *när* körs den?

### Dependency array

Den andra parametern styr när effecten körs:

**Ingen array — körs vid varje render:**

```jsx
useEffect(() => {
  console.log("Körs varje gång componenten renderar");
});
```

Det här är sällan vad vi vill. Undvik detta.

**Tom array `[]` — körs bara en gång vid mount:**

```jsx
useEffect(() => {
  console.log("Körs en gång när componenten mountas");
}, []);
```

Perfekt för att hämta data när componenten visas.

**Array med värden — körs när värdena ändras:**

```jsx
useEffect(() => {
  console.log(`Söktermen ändrades till: ${search}`);
}, [search]);
```

Effecten körs första gången och sedan varje gång `search` ändras.

### Data fetching med fetch

Det vanligaste användningsfallet för `useEffect` är att hämta data från ett API:

```jsx
import { useState, useEffect } from "react";

function UserList() {
  const [users, setUsers] = useState([]);

  useEffect(() => {
    fetch("https://jsonplaceholder.typicode.com/users")
      .then((response) => response.json())
      .then((data) => setUsers(data));
  }, []);

  return (
    <ul>
      {users.map((user) => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  );
}
```

Steg för steg:

1. Componenten renderas med en tom array
2. `useEffect` körs efter render
3. `fetch` hämtar data från API:et
4. `.then()` tar emot svaret och uppdaterar state
5. State-uppdateringen triggar en re-render med den nya datan

### Async/await i useEffect

Vi kan inte göra useEffect-callbacken `async` direkt, eftersom en async-funktion alltid returnerar en Promise — men useEffect förväntar sig att returvärdet antingen är en cleanup-funktion eller `undefined`. Istället skapar vi en async funktion inuti:

```jsx
useEffect(() => {
  async function fetchUsers() {
    const response = await fetch("https://jsonplaceholder.typicode.com/users");
    const data = await response.json();
    setUsers(data);
  }

  fetchUsers();
}, []);
```

### Loading och error state

En riktig app behöver hantera tre tillstånd: laddar, data, fel:

```jsx
function UserList() {
  const [users, setUsers] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    async function fetchUsers() {
      try {
        const response = await fetch("https://jsonplaceholder.typicode.com/users");

        if (!response.ok) {
          throw new Error("Något gick fel");
        }

        const data = await response.json();
        setUsers(data);
      } catch (err) {
        setError(err.message);
      } finally {
        setLoading(false);
      }
    }

    fetchUsers();
  }, []);

  if (loading) return <p>Laddar...</p>;
  if (error) return <p>Fel: {error}</p>;

  return (
    <ul>
      {users.map((user) => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  );
}
```

Det här mönstret — loading, error, data — kommer vi använda ofta.

### Fetcha när state ändras

Vi kan hämta ny data baserat på state, t.ex. vid sökning:

```jsx
function SearchUsers() {
  const [query, setQuery] = useState("");
  const [results, setResults] = useState([]);

  useEffect(() => {
    if (query === "") {
      setResults([]);
      return;
    }

    async function search() {
      const response = await fetch(
        `https://jsonplaceholder.typicode.com/users?name_like=${query}`
      );
      const data = await response.json();
      setResults(data);
    }

    search();
  }, [query]);

  return (
    <div>
      <input
        value={query}
        onChange={(e) => setQuery(e.target.value)}
        placeholder="Sök användare..."
      />
      <ul>
        {results.map((user) => (
          <li key={user.id}>{user.name}</li>
        ))}
      </ul>
    </div>
  );
}
```

Varje gång `query` ändras körs effecten igen och hämtar nya resultat.

### Cleanup-funktion

Ibland behöver vi städa upp efter oss — t.ex. stoppa en timer eller avregistrera en lyssnare. Vi returnerar en funktion från useEffect:

```jsx
useEffect(() => {
  const timer = setInterval(() => {
    console.log("Tick");
  }, 1000);

  // Cleanup — körs när componenten unmountas
  return () => {
    clearInterval(timer);
  };
}, []);
```

Cleanup körs när componenten tas bort från DOM:en, eller innan effecten körs igen (om dependencies ändrats).

> **OBS:** I utvecklingsläge med React StrictMode körs varje effect två gånger (mount, unmount, mount) för att hjälpa dig hitta buggar. Det är därför cleanup-funktioner är extra viktiga — utan dem kan du få dubbla API-anrop eller läckande lyssnare under utveckling. I produktion körs effecten bara en gång som förväntat.

## I praktiken

En komplett component som hämtar och visar poster från ett API med loading, error och tom-lista-hantering:

```jsx
import { useState, useEffect } from "react";

function PostList() {
  const [posts, setPosts] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    async function fetchPosts() {
      try {
        const response = await fetch(
          "https://jsonplaceholder.typicode.com/posts?_limit=10"
        );

        if (!response.ok) {
          throw new Error(`HTTP ${response.status}`);
        }

        const data = await response.json();
        setPosts(data);
      } catch (err) {
        setError(err.message);
      } finally {
        setLoading(false);
      }
    }

    fetchPosts();
  }, []);

  if (loading) {
    return <p className="loading">Laddar inlägg...</p>;
  }

  if (error) {
    return <p className="error">Kunde inte hämta inlägg: {error}</p>;
  }

  if (posts.length === 0) {
    return <p>Inga inlägg hittades.</p>;
  }

  return (
    <div>
      <h1>Inlägg</h1>
      {posts.map((post) => (
        <article key={post.id} className="post">
          <h2>{post.title}</h2>
          <p>{post.body}</p>
        </article>
      ))}
    </div>
  );
}

export default PostList;
```

## Vanliga misstag

**Gör useEffect-callbacken async**

```jsx
// Fel — useEffect kan inte returnera en Promise
useEffect(async () => {
  const data = await fetch("...");
}, []);

// Rätt — skapa en async funktion inuti
useEffect(() => {
  async function fetchData() {
    const response = await fetch("...");
    const data = await response.json();
  }
  fetchData();
}, []);
```

**Glömmer dependency array**

```jsx
// Farligt — körs vid VARJE render, kan skapa oändlig loop
useEffect(() => {
  fetch("...").then((r) => r.json()).then((data) => setUsers(data));
});

// Rätt — körs bara en gång
useEffect(() => {
  fetch("...").then((r) => r.json()).then((data) => setUsers(data));
}, []);
```

Om vi sätter state utan dependency array triggar det en re-render, som kör effecten igen, som sätter state igen — oändlig loop.

**Glömmer att hantera loading och error**

Utan loading state ser användaren en tom sida medan data hämtas. Utan error-hantering kraschar appen tyst.

**Lägger till onödiga dependencies**

```jsx
// Kan orsaka onödiga anrop om "user" är ett nytt objekt vid varje render
useEffect(() => {
  fetchProfile(user.id);
}, [user]);

// Bättre — beror bara på ID:t
useEffect(() => {
  fetchProfile(user.id);
}, [user.id]);
```

## Sammanfattning

- `useEffect` kör side effects utanför Reacts renderingsflöde
- Dependency array styr *när* effecten körs: `[]` = en gång, `[val]` = när val ändras
- Grundmönstret för data fetching: skapa async funktion inuti useEffect, hämta data, uppdatera state
- Hantera alltid tre tillstånd: loading, error och data
- Returnera en cleanup-funktion om effecten skapar något som behöver stoppas
