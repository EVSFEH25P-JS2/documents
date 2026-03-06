# React Router

## Varför?

En vanlig webbsida har flera sidor — startsida, om-sida, produkter, kontakt. I en traditionell webbapp laddar webbläsaren en helt ny HTML-sida för varje klick. Det fungerar, men det är långsamt och vi förlorar all state.

React-appar är **SPA:er** (Single Page Applications) — en enda HTML-sida som byter ut innehållet dynamiskt. Men vi behöver fortfarande URL:er som `/products` och `/about` så att användaren kan:

- Bokmärka sidor
- Använda bakåt/framåt-knapparna i webbläsaren
- Dela länkar

`React Router` ger oss client-side routing — URL:en ändras utan att sidan laddas om, och React renderar rätt component baserat på URL:en.

## Hur fungerar det?

### Installation

```bash
npm install react-router
```

I React Router v7 behöver vi bara paketet `react-router` — inget separat `react-router-dom`.

### Grundläggande setup

Vi omsluter hela appen med `BrowserRouter` och definierar routes:

```jsx
// main.jsx
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";
import { BrowserRouter } from "react-router";
import App from "./App.jsx";

createRoot(document.getElementById("root")).render(
  <StrictMode>
    <BrowserRouter>
      <App />
    </BrowserRouter>
  </StrictMode>
);
```

```jsx
// App.jsx
import { Routes, Route } from "react-router";
import Home from "./pages/Home";
import About from "./pages/About";
import Products from "./pages/Products";

function App() {
  return (
    <Routes>
      <Route path="/" element={<Home />} />
      <Route path="/about" element={<About />} />
      <Route path="/products" element={<Products />} />
    </Routes>
  );
}
```

`Routes` tittar på URL:en och renderar den `Route` vars `path` matchar.

### Navigation med Link

Istället för vanliga `<a>`-taggar använder vi `Link`:

```jsx
import { Link } from "react-router";

function Navbar() {
  return (
    <nav>
      <Link to="/">Hem</Link>
      <Link to="/about">Om oss</Link>
      <Link to="/products">Produkter</Link>
    </nav>
  );
}
```

`Link` ändrar URL:en utan att ladda om sidan. En vanlig `<a href>` laddar om hela sidan — det vill vi undvika i en SPA.

### NavLink för aktiva länkar

`NavLink` fungerar som `Link` men ger oss information om länken är aktiv:

```jsx
import { NavLink } from "react-router";

function Navbar() {
  return (
    <nav>
      <NavLink to="/" end className={({ isActive }) => isActive ? "active" : ""}>
        Hem
      </NavLink>
      <NavLink to="/about" className={({ isActive }) => isActive ? "active" : ""}>
        Om oss
      </NavLink>
    </nav>
  );
}
```

### URL-parametrar med useParams

Dynamiska routes med `:param` och `useParams`:

```jsx
// App.jsx
<Routes>
  <Route path="/products" element={<Products />} />
  <Route path="/products/:id" element={<ProductDetail />} />
</Routes>
```

```jsx
// ProductDetail.jsx
import { useParams } from "react-router";

function ProductDetail() {
  const { id } = useParams();

  return <h1>Produkt #{id}</h1>;
}
```

Om URL:en är `/products/42` blir `id` strängen `"42"`. Vi kan använda det för att hämta rätt data.

### Programmatisk navigation med useNavigate

Ibland vill vi navigera i kod, t.ex. efter en formulärinlämning:

```jsx
import { useNavigate } from "react-router";

function LoginForm() {
  const navigate = useNavigate();

  function handleSubmit(e) {
    e.preventDefault();
    // ... logga in
    navigate("/dashboard");
  }

  return (
    <form onSubmit={handleSubmit}>
      {/* ... */}
      <button type="submit">Logga in</button>
    </form>
  );
}
```

Vi kan också gå tillbaka: `navigate(-1)`.

### 404-sida

En catch-all route med `path="*"` fångar alla URL:er som inte matchar:

```jsx
<Routes>
  <Route path="/" element={<Home />} />
  <Route path="/about" element={<About />} />
  <Route path="*" element={<NotFound />} />
</Routes>
```

```jsx
import { Link } from "react-router";

function NotFound() {
  return (
    <div>
      <h1>404</h1>
      <p>Sidan hittades inte.</p>
      <Link to="/">Tillbaka till startsidan</Link>
    </div>
  );
}
```

### Layout routes och Outlet

Vi vill ofta ha en gemensam layout (header, navigation) som visas på alla sidor. Layout routes löser det:

```jsx
// Layout.jsx
import { Outlet, NavLink } from "react-router";

function Layout() {
  return (
    <div>
      <header>
        <nav>
          <NavLink to="/" end>Hem</NavLink>
          <NavLink to="/about">Om oss</NavLink>
          <NavLink to="/products">Produkter</NavLink>
        </nav>
      </header>

      <main>
        <Outlet />
      </main>

      <footer>
        <p>Min React-app</p>
      </footer>
    </div>
  );
}
```

```jsx
// App.jsx
function App() {
  return (
    <Routes>
      <Route element={<Layout />}>
        <Route path="/" element={<Home />} />
        <Route path="/about" element={<About />} />
        <Route path="/products" element={<Products />} />
        <Route path="*" element={<NotFound />} />
      </Route>
    </Routes>
  );
}
```

`Outlet` markerar var barn-routes renderas. Layout-routens component (header, footer, nav) visas alltid — bara `Outlet`-innehållet byts ut.

### Nested routes

Routes kan nästlas för hierarkisk struktur. Barn-routes använder relativa paths och renderas i förälderns `Outlet`:

```jsx
function App() {
  return (
    <Routes>
      <Route element={<Layout />}>
        <Route path="/" element={<Home />} />
        <Route path="/products" element={<Products />}>
          <Route path=":id" element={<ProductDetail />} />
        </Route>
      </Route>
    </Routes>
  );
}
```

Här är `/products/:id` en barn-route till `/products`. Det betyder att `Products`-componenten behöver en `Outlet` där `ProductDetail` renderas:

```jsx
// pages/Products.jsx
import { Outlet } from "react-router";

function Products() {
  return (
    <div>
      <h1>Produkter</h1>
      {/* Produktlista här */}
      <Outlet />
    </div>
  );
}
```

### Index routes

En `index`-route renderas som default när föräldern matchar men inget barn gör det:

```jsx
<Routes>
  <Route path="/dashboard" element={<Dashboard />}>
    <Route index element={<DashboardHome />} />
    <Route path="settings" element={<Settings />} />
  </Route>
</Routes>
```

Här renderas `DashboardHome` vid `/dashboard` och `Settings` vid `/dashboard/settings`. Båda visas inuti `Dashboard`-componentens `Outlet`.

## I praktiken

En komplett app-struktur med routing:

```
src/
├── main.jsx
├── App.jsx
├── pages/
│   ├── Home.jsx
│   ├── About.jsx
│   ├── Products.jsx
│   ├── ProductDetail.jsx
│   └── NotFound.jsx
└── components/
    └── Layout.jsx
```

```jsx
// App.jsx
import { Routes, Route } from "react-router";
import Layout from "./components/Layout";
import Home from "./pages/Home";
import About from "./pages/About";
import Products from "./pages/Products";
import ProductDetail from "./pages/ProductDetail";
import NotFound from "./pages/NotFound";

function App() {
  return (
    <Routes>
      <Route element={<Layout />}>
        <Route path="/" element={<Home />} />
        <Route path="/about" element={<About />} />
        <Route path="/products" element={<Products />} />
        <Route path="/products/:id" element={<ProductDetail />} />
        <Route path="*" element={<NotFound />} />
      </Route>
    </Routes>
  );
}

export default App;
```

```jsx
// pages/ProductDetail.jsx
import { useParams, Link } from "react-router";
import { useState, useEffect } from "react";

function ProductDetail() {
  const { id } = useParams();
  const [product, setProduct] = useState(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    async function fetchProduct() {
      try {
        const response = await fetch(`https://fakestoreapi.com/products/${id}`);
        const data = await response.json();
        setProduct(data);
      } catch (err) {
        console.error(err);
      } finally {
        setLoading(false);
      }
    }

    fetchProduct();
  }, [id]);

  if (loading) return <p>Laddar...</p>;
  if (!product) return <p>Produkten hittades inte.</p>;

  return (
    <div>
      <Link to="/products">← Tillbaka</Link>
      <h1>{product.title}</h1>
      <p>${product.price}</p>
      <p>{product.description}</p>
    </div>
  );
}

export default ProductDetail;
```

Notera att vi har `[id]` i dependency array — om användaren navigerar från `/products/1` till `/products/2` körs effecten igen med det nya ID:t.

## Vanliga misstag

**Använder `<a href>` istället för `<Link>`**

```jsx
// Fel — laddar om hela sidan
<a href="/about">Om oss</a>

// Rätt — client-side navigation
<Link to="/about">Om oss</Link>
```

**Installerar fel paket**

```bash
# Onödigt i v7 — react-router-dom behövs inte längre
npm install react-router-dom

# Rätt — React Router v7
npm install react-router
```

I v7 kommer allt från `react-router` — `react-router-dom` är inte nödvändigt längre.

**Glömmer BrowserRouter**

Om `Routes` ligger utanför en `BrowserRouter` kraschar appen. Sätt den i `main.jsx` så omsluter den allt.

**Glömmer att id från useParams är en sträng**

```jsx
const { id } = useParams();

// id är "42" (sträng), inte 42 (tal)
// Om du jämför med === mot ett tal: konvertera först
const numericId = Number(id);
```

**Har inte en catch-all route**

Utan `path="*"` visar appen en blank sida om användaren navigerar till en URL som inte matchar. Lägg alltid till en 404-route.

## Sammanfattning

- React Router ger client-side routing — URL:en ändras utan sidladdning
- I v7 installerar vi bara `react-router` och importerar allt därifrån
- `BrowserRouter` omsluter appen, `Routes` + `Route` mappar URL:er till components
- `Link` och `NavLink` för navigation, `useNavigate` för programmatisk navigation
- `useParams` ger tillgång till dynamiska URL-parametrar som `:id`
- Layout routes med `Outlet` ger gemensam header/footer utan upprepning
