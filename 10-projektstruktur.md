# Projektstruktur och arkitektur

## Varför?

En ny React-app med tre filer är lätt att navigera. Men appar växer — plötsligt har vi 30 components, 5 stores, 8 sidor och en handfull custom hooks. Utan en tydlig struktur lägger vi mer tid på att *leta* efter kod än att *skriva* den.

Bra projektstruktur gör att:

- Nya filer har en självklar plats
- Vi hittar kod snabbt
- Teammedlemmar förstår varandras kod
- Appen går att bygga ut utan att det blir kaos

## Hur fungerar det?

### Vite-projektets grundstruktur

När vi skapar en app med Vite ser det ut så här:

```
my-app/
├── index.html
├── package.json
├── vite.config.js
├── public/            # Statiska filer (favicon, bilder)
└── src/
    ├── main.jsx       # Startpunkt
    ├── App.jsx        # Rot-component
    ├── App.css
    └── index.css
```

Det funkar för en liten app. Men vi behöver mer struktur när projektet växer.

### Rekommenderad struktur

Så här organiserar vi en medelstor React-app:

```
src/
├── main.jsx
├── App.jsx
├── components/        # Återanvändbara UI-components
│   ├── Button.jsx
│   ├── Button.css
│   ├── Card.jsx
│   ├── Card.css
│   ├── Layout.jsx
│   └── Layout.css
├── pages/             # Sidor (en per route)
│   ├── Home.jsx
│   ├── Home.css
│   ├── Products.jsx
│   ├── ProductDetail.jsx
│   └── NotFound.jsx
├── stores/            # Zustand stores
│   ├── useCartStore.js
│   └── useUserStore.js
├── hooks/             # Custom hooks
│   ├── useFetch.js
│   └── useLocalStorage.js
├── assets/            # Bilder, fonter, ikoner
│   └── logo.svg
└── styles/            # Globala stilar
    └── index.css
```

### Vad bor var?

| Mapp | Innehåll | Exempel |
|------|----------|---------|
| `components/` | Återanvändbara components som inte är bundna till en specifik sida | `Button`, `Card`, `Layout`, `Modal` |
| `pages/` | Components som representerar en hel sida/route | `Home`, `Products`, `ProductDetail` |
| `stores/` | Zustand stores för global state | `useCartStore`, `useUserStore` |
| `hooks/` | Custom hooks med återanvändbar logik | `useFetch`, `useLocalStorage` |
| `assets/` | Statiska resurser som importeras i kod | Bilder, SVG:er, fonter |
| `styles/` | Globala CSS-filer | Reset, variabler, typografi |

### Namnkonventioner

Konsekventa namn gör koden lättare att navigera:

- **Components:** PascalCase — `ProductCard.jsx`, `Layout.jsx`
- **Hooks:** camelCase med `use`-prefix — `useFetch.js`, `useCartStore.js`
- **CSS:** Matchar component-namnet — `ProductCard.css`
- **Vanliga JS-filer:** camelCase — `helpers.js`, `constants.js`

### CSS bredvid sin component

Håll CSS-filen bredvid componenten den tillhör:

```
components/
├── Card.jsx
├── Card.css
├── Button.jsx
└── Button.css
```

Importera CSS direkt i componenten:

```jsx
// Card.jsx
import "./Card.css";

function Card({ children }) {
  return <div className="card">{children}</div>;
}

export default Card;
```

### Sidspecifika components

Ibland har en sida components som bara den använder. Då kan vi skapa en mapp för sidan:

```
pages/
├── Home.jsx
├── Products/
│   ├── Products.jsx
│   ├── Products.css
│   ├── ProductCard.jsx
│   └── ProductFilter.jsx
└── ProductDetail/
    ├── ProductDetail.jsx
    ├── ProductDetail.css
    └── ReviewSection.jsx
```

`ProductFilter` är bara relevant för produktsidan och bor därför i dess mapp. Om vi senare behöver den på fler ställen flyttar vi den till `components/`.

### App.jsx som router

Håll `App.jsx` ren — den ska bara sätta upp routes:

```jsx
// App.jsx
import { Routes, Route } from "react-router";
import Layout from "./components/Layout";
import Home from "./pages/Home";
import Products from "./pages/Products/Products";
import ProductDetail from "./pages/ProductDetail/ProductDetail";
import NotFound from "./pages/NotFound";

function App() {
  return (
    <Routes>
      <Route element={<Layout />}>
        <Route path="/" element={<Home />} />
        <Route path="/products" element={<Products />} />
        <Route path="/products/:id" element={<ProductDetail />} />
        <Route path="*" element={<NotFound />} />
      </Route>
    </Routes>
  );
}

export default App;
```

Ingen logik, inget state, inga side effects — bara routing.

## I praktiken

Så här ser strukturen ut för en webbshop-app:

```
src/
├── main.jsx
├── App.jsx
├── components/
│   ├── Layout.jsx
│   ├── Layout.css
│   ├── Button.jsx
│   ├── Button.css
│   ├── Card.jsx
│   └── Card.css
├── pages/
│   ├── Home.jsx
│   ├── Home.css
│   ├── Products/
│   │   ├── Products.jsx
│   │   ├── Products.css
│   │   ├── ProductCard.jsx
│   │   └── ProductCard.css
│   ├── ProductDetail/
│   │   ├── ProductDetail.jsx
│   │   ├── ProductDetail.css
│   │   └── AddToCartButton.jsx
│   ├── Cart/
│   │   ├── Cart.jsx
│   │   ├── Cart.css
│   │   └── CartItem.jsx
│   └── NotFound.jsx
├── stores/
│   ├── useCartStore.js
│   └── useProductStore.js
├── hooks/
│   └── useFetch.js
├── assets/
│   └── logo.svg
└── styles/
    └── index.css
```

Letar vi efter varukorgslogiken? → `stores/useCartStore.js`
Letar vi efter produktsidans UI? → `pages/Products/`
Letar vi efter den delade layouten? → `components/Layout.jsx`

Allt har en plats och platsen är förutsägbar.

## Vanliga misstag

**Allt i en platt components-mapp**

```
# Svårt att navigera med 40 filer
components/
├── Button.jsx
├── Card.jsx
├── CartItem.jsx
├── CartSummary.jsx
├── Header.jsx
├── Layout.jsx
├── ProductCard.jsx
├── ProductFilter.jsx
├── ProductDetail.jsx
├── ... 30 filer till
```

Dela upp i `components/` (delat) och `pages/` (sidspecifikt). Skapa undermappar när en sida har flera egna components.

**Överorganiserar för tidigt**

Skapa inte tio tomma mappar från start. Börja enkelt och lägg till struktur när det behövs. En app med tre sidor behöver inte `utils/`, `services/`, `types/`, `constants/` och `middleware/`.

**Blandar concerns i samma fil**

```jsx
// Fel — store, component och CSS i samma fil
const useStore = create(/* ... */);
function MyComponent() { /* ... */ }
```

En fil, ett ansvar. Stores i `stores/`, components i `components/` eller `pages/`.

**Inkonsekvent namngivning**

```
# Rörigt — blandade konventioner
components/
├── product-card.jsx     # kebab-case
├── UserProfile.jsx      # PascalCase
├── cartButton.jsx       # camelCase
```

Välj en konvention och håll dig till den. PascalCase för components är standard i React.

## Sammanfattning

- Organisera i `components/`, `pages/`, `stores/`, `hooks/` — varje mapp har ett tydligt syfte
- PascalCase för components, camelCase med `use`-prefix för hooks
- CSS-filer bredvid sin component
- Sidspecifika components bor i sidans mapp, delade i `components/`
- Håll `App.jsx` ren — bara routing
- Börja enkelt och lägg till struktur efterhand
