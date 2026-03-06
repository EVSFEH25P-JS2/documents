# Zustand

## Varför?

Tänk dig en webbshop. Varukorgen behöver vara tillgänglig överallt — i headern (visa antal), på produktsidan (lägg till), på kassasidan (visa allt). Med bara `useState` måste vi lyfta state hela vägen upp till `App` och skicka ner det genom props i varje led. Det kallas **prop drilling** och det blir rörigt snabbt:

```jsx
// Prop drilling — varukorg-state måste passera genom varje nivå
<App>              {/* äger cart state */}
  <Layout>         {/* skickar vidare cart */}
    <Header>       {/* skickar vidare cart */}
      <CartIcon>   {/* visar cart.length */}
```

Varje component i kedjan måste ta emot och skicka vidare props som den själv inte bryr sig om.

`Zustand` löser det. Det är ett lättviktigt state management-bibliotek som ger oss **global state** — vilken component som helst kan läsa och uppdatera datan direkt, utan providers eller prop drilling.

## Hur fungerar det?

### Installation

```bash
npm install zustand
```

### Skapa ett store

Ett store är ett objekt med state och actions (funktioner som uppdaterar state):

```jsx
// stores/useCartStore.js
import { create } from "zustand";

const useCartStore = create((set) => ({
  items: [],

  addItem: (product) =>
    set((state) => ({
      items: [...state.items, product],
    })),

  removeItem: (id) =>
    set((state) => ({
      items: state.items.filter((item) => item.id !== id),
    })),

  clearCart: () => set({ items: [] }),
}));

export default useCartStore;
```

`create` returnerar en hook. Callbacken tar emot två funktioner:

- `set` — uppdaterar state (gör en shallow merge med befintligt state, så vi bara behöver returnera det som ändrats)
- `get` — läser nuvarande state inifrån storen, t.ex. för att beräkna värden baserat på befintligt state

### Använda storen i en component

Vi använder hooken precis som `useState`:

```jsx
import useCartStore from "../stores/useCartStore";

function CartIcon() {
  const items = useCartStore((state) => state.items);

  return <span>Varukorg ({items.length})</span>;
}
```

```jsx
import useCartStore from "../stores/useCartStore";

function ProductCard({ product }) {
  const addItem = useCartStore((state) => state.addItem);

  return (
    <div>
      <h3>{product.name}</h3>
      <p>{product.price} kr</p>
      <button onClick={() => addItem(product)}>Lägg i varukorg</button>
    </div>
  );
}
```

Inga providers, inga wrappers. Vi importerar hooken och använder den. Det är hela setupen.

### Selectors

Funktionen vi skickar till hooken kallas en **selector** — den väljer ut vilken del av state vi vill ha:

```jsx
// Prenumererar på hela items-arrayen
const items = useCartStore((state) => state.items);

// Prenumererar bara på antalet
const count = useCartStore((state) => state.items.length);

// Hämtar en action
const addItem = useCartStore((state) => state.addItem);
```

Selectors är viktiga för prestanda. Om vi hämtar hela storen renderas componenten om varje gång *något* ändras. Med en selector renderas den bara om det valda värdet ändras:

```jsx
// Dåligt — renderas om vid varje state-ändring
const store = useCartStore();

// Bra — renderas bara om items ändras
const items = useCartStore((state) => state.items);
```

### Flera stores vs ett store

Vi kan ha flera stores för olika delar av appen:

```jsx
// stores/useCartStore.js
const useCartStore = create((set) => ({
  items: [],
  addItem: (product) => set((state) => ({ items: [...state.items, product] })),
}));

// stores/useUserStore.js
const useUserStore = create((set) => ({
  user: null,
  setUser: (user) => set({ user }),
  logout: () => set({ user: null }),
}));

// stores/useThemeStore.js
const useThemeStore = create((set) => ({
  theme: "light",
  toggleTheme: () =>
    set((state) => ({
      theme: state.theme === "light" ? "dark" : "light",
    })),
}));
```

**Tumregel:** Separata stores för orelaterad data. Gemensam store för data som hänger ihop.

### Async actions

Vi kan göra asynkrona saker i actions, t.ex. hämta data:

```jsx
const useProductStore = create((set) => ({
  products: [],
  loading: false,
  error: null,

  fetchProducts: async () => {
    set({ loading: true, error: null });

    try {
      const response = await fetch("https://fakestoreapi.com/products");

      if (!response.ok) {
        throw new Error(`HTTP ${response.status}`);
      }

      const data = await response.json();
      set({ products: data, loading: false });
    } catch (err) {
      set({ error: err.message, loading: false });
    }
  },
}));
```

```jsx
import { useEffect } from "react";
import useProductStore from "../stores/useProductStore";

function ProductList() {
  const products = useProductStore((state) => state.products);
  const loading = useProductStore((state) => state.loading);
  const fetchProducts = useProductStore((state) => state.fetchProducts);

  useEffect(() => {
    fetchProducts();
  }, [fetchProducts]);

  if (loading) return <p>Laddar produkter...</p>;

  return (
    <ul>
      {products.map((product) => (
        <li key={product.id}>{product.title}</li>
      ))}
    </ul>
  );
}
```

### När Zustand vs useState?

| Situation | Välj |
|-----------|------|
| State som bara en component behöver | `useState` |
| Formulärdata | `useState` |
| Toggle för att visa/dölja element | `useState` |
| State som delas mellan sidor/routes | Zustand |
| Varukorg, inloggad användare, tema | Zustand |
| Data från API som flera components visar | Zustand |

**Tumregel:** Börja med `useState`. Byt till Zustand när state behöver delas eller prop drilling blir jobbigt.

## I praktiken

En komplett varukorg med store och components:

```jsx
// stores/useCartStore.js
import { create } from "zustand";

const useCartStore = create((set) => ({
  items: [],

  addItem: (product) =>
    set((state) => {
      const existing = state.items.find((item) => item.id === product.id);

      if (existing) {
        return {
          items: state.items.map((item) =>
            item.id === product.id
              ? { ...item, quantity: item.quantity + 1 }
              : item
          ),
        };
      }

      return {
        items: [...state.items, { ...product, quantity: 1 }],
      };
    }),

  removeItem: (id) =>
    set((state) => ({
      items: state.items.filter((item) => item.id !== id),
    })),
}));

// Selector — beräknar totalPrice utifrån items
export const selectTotalPrice = (state) =>
  state.items.reduce((sum, item) => sum + item.price * item.quantity, 0);

export default useCartStore;
```

```jsx
// components/CartSummary.jsx
import useCartStore, { selectTotalPrice } from "../stores/useCartStore";

function CartSummary() {
  const items = useCartStore((state) => state.items);
  const removeItem = useCartStore((state) => state.removeItem);
  const total = useCartStore(selectTotalPrice);

  if (items.length === 0) {
    return <p>Varukorgen är tom.</p>;
  }

  return (
    <div>
      <h2>Varukorg</h2>
      {items.map((item) => (
        <div key={item.id}>
          <span>
            {item.name} x{item.quantity} — {item.price * item.quantity} kr
          </span>
          <button onClick={() => removeItem(item.id)}>Ta bort</button>
        </div>
      ))}
      <p>
        <strong>Totalt: {total} kr</strong>
      </p>
    </div>
  );
}

export default CartSummary;
```

`CartSummary` och `ProductCard` (från tidigare) kan leva var som helst i appens komponentträd. De kommunicerar via storen, inte via props.

## Vanliga misstag

**Hämtar hela storen istället för att använda selectors**

```jsx
// Dåligt — componenten renderas om vid alla state-ändringar
const { items, addItem, removeItem } = useCartStore();

// Bra — hämta bara det du behöver
const items = useCartStore((state) => state.items);
const addItem = useCartStore((state) => state.addItem);
```

**Muterar state direkt i actions**

```jsx
// Fel — muterar befintlig array
addItem: (product) =>
  set((state) => {
    state.items.push(product); // Muterar!
    return { items: state.items };
  }),

// Rätt — skapar ny array
addItem: (product) =>
  set((state) => ({
    items: [...state.items, product],
  })),
```

Precis som med `useState` — skapa alltid nya objekt/arrayer.

**Använder Zustand för allt**

Inte all state behöver vara global. Formulärdata, toggle-state och annat som bara en component bryr sig om passar bättre i `useState`.

**Glömmer att exportera storen**

```jsx
// Glöm inte detta!
export default useCartStore;
```

## Sammanfattning

- Zustand löser prop drilling genom att ge oss global state utan providers
- `create()` skapar ett store med state och actions, returnerar en hook
- Selectors (`state => state.items`) ger bättre prestanda — hämta bara det du behöver
- Async actions fungerar direkt i storen — perfekt för API-anrop
- Börja med `useState`, byt till Zustand när state behöver delas mellan components
