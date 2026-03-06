# Termer

## BrowserRouter

componenten från `react-router` som omsluter hela applikationen och aktiverar client-side routing. Läs mer: [React Router](07-react-router.md)

## children

En speciell prop i React som innehåller allt som placeras mellan en components öppnings- och stängningstagg. Används för wrapper- och layout-components. Läs mer: [Component patterns](09-component-patterns.md)

## Cleanup function

En funktion som returneras från `useEffect` och körs när componenten unmountas eller innan effecten körs om. Används för att städa upp timers, prenumerationer och event listeners. Läs mer: [useEffect och data fetching](05-useeffect-data-fetching.md)

## Component

En återanvändbar byggsten i React som returnerar JSX. Kan ta emot `props` och hantera eget `state`. Läs mer: [Components och props](02-components-props.md)

## Conditional rendering

Teknik för att visa eller dölja element baserat på ett villkor. Vanliga sätt är ternary (`? :`), `&&`-operatorn och early return. Läs mer: [Listor och conditional rendering](04-listor-conditional-rendering.md)

## Controlled component

Ett formulärelement där React styr värdet via state. Inputens `value` sätts av state och `onChange` uppdaterar state. Läs mer: [Formulär och controlled components](06-formular-controlled-components.md)

## create (Zustand)

Funktionen från Zustand som skapar ett store. Returnerar en hook som components använder för att läsa och uppdatera state. Läs mer: [Zustand](08-zustand.md)

## Custom hook

En egen funktion som börjar med `use` och som kan använda andra hooks. Används för att extrahera och återanvända logik mellan components. Läs mer: [Component patterns](09-component-patterns.md)

## Dependency array

Den andra parametern till `useEffect` — en array som bestämmer när effecten körs om. Tom array = bara vid mount, med värden = körs när värdena ändras. Läs mer: [useEffect och data fetching](05-useeffect-data-fetching.md)

## Event handler

En funktion som körs när en händelse inträffar, t.ex. `onClick`, `onChange` eller `onSubmit`. Läs mer: [State och events](03-state-events.md)

## fetch

Inbyggd funktion i JavaScript för att göra HTTP-anrop. Används i React tillsammans med `useEffect` för att hämta data från API:er. Läs mer: [useEffect och data fetching](05-useeffect-data-fetching.md)

## Fragment

En tom wrapper (`<>...</>` eller `<Fragment>...</Fragment>`) som låter en component returnera flera element utan att lägga till en extra DOM-nod. Läs mer: [Components och props](02-components-props.md)

## Functional component

En JavaScript-funktion som returnerar JSX. Det enda sättet vi skapar components i modern React. Läs mer: [Components och props](02-components-props.md)

## Hook

Funktioner som börjar med `use` och ger components tillgång till React-funktionalitet som state och side effects. Exempel: `useState`, `useEffect`. Hooks får bara anropas på toppnivån i en component — inte inuti if-satser, loopar eller nästlade funktioner. Läs mer: [State och events](03-state-events.md)

## JSX

JSX (JavaScript XML) — en syntax som låter oss skriva HTML-liknande kod i JavaScript. JSX kompileras till vanliga JavaScript-funktionsanrop. Läs mer: [Introduktion till React och JSX](01-introduktion-react-jsx.md)

## key

En speciell prop som React använder för att identifiera element i listor. Krävs vid `.map()` och ska vara unik bland syskonelement. Läs mer: [Listor och conditional rendering](04-listor-conditional-rendering.md)

## Lifting state up

Mönstret där state flyttas upp till en gemensam förälder-component så att flera barn kan dela på samma data. Läs mer: [Component patterns](09-component-patterns.md)

## Link / NavLink

Components från `react-router` som skapar navigation utan sidladdning. `NavLink` ger extra styling-möjligheter för aktiva länkar. Läs mer: [React Router](07-react-router.md)

## map

Array-metod i JavaScript som används i React för att rendera en lista av element. Returnerar en ny array med JSX-element. Läs mer: [Listor och conditional rendering](04-listor-conditional-rendering.md)

## Nested routes

Routes som definieras inuti andra routes. Barn-routes renderas via `Outlet` i förälder-routens component. Läs mer: [React Router](07-react-router.md)

## Outlet

Component från `react-router` som markerar var barn-routes ska renderas i en layout-component. Läs mer: [React Router](07-react-router.md)

## Prop drilling

När props skickas genom flera nivåer av components för att nå en djupt nästlad component som behöver datan. Kan lösas med t.ex. global state eller composition. Läs mer: [Component patterns](09-component-patterns.md)

## Props

Data som skickas från en förälder-component till en barn-component. Props är `read-only` — en component kan inte ändra sina egna props. Läs mer: [Components och props](02-components-props.md)

## React

Ett JavaScript-bibliotek för att bygga användargränssnitt med components. Skapat av Meta (Facebook). Läs mer: [Introduktion till React och JSX](01-introduktion-react-jsx.md)

## React Router

Bibliotek för client-side routing i React (v7+, paketet `react-router`). Gör det möjligt att navigera mellan sidor utan att ladda om hela sidan. Läs mer: [React Router](07-react-router.md)

## Re-render

När React kör en components funktion igen och uppdaterar det som visas på skärmen. Sker automatiskt när state eller props ändras. Läs mer: [State och events](03-state-events.md)

## Route

En mapping mellan en URL-path och en component i React Router. Definieras med `<Route path="..." element={...} />`. Läs mer: [React Router](07-react-router.md)

## Selector (Zustand)

En funktion som väljer ut en specifik del av state från ett Zustand store. Förhindrar onödiga re-renders genom att bara prenumerera på det som behövs. Läs mer: [Zustand](08-zustand.md)

## SPA (Single Page Application)

En webbapplikation som laddar en HTML-sida och sedan uppdaterar innehållet dynamiskt med JavaScript, utan att ladda om sidan. Läs mer: [React Router](07-react-router.md)

## State

Data som en component äger och kan ändra över tid. När state ändras renderas componenten om automatiskt. Läs mer: [State och events](03-state-events.md)

## Store (Zustand)

Ett centralt objekt som håller global state och actions. Skapas med `create()` och kan användas av vilken component som helst. Läs mer: [Zustand](08-zustand.md)

## useEffect

En hook som kör side effects i en component — t.ex. hämta data, starta timers eller prenumerera på events. Läs mer: [useEffect och data fetching](05-useeffect-data-fetching.md)

## useNavigate

Hook från `react-router` som returnerar en funktion för programmatisk navigation, t.ex. efter en formulärinlämning. Läs mer: [React Router](07-react-router.md)

## useParams

Hook från `react-router` som ger tillgång till URL-parametrar, t.ex. `:id` i `/products/:id`. Läs mer: [React Router](07-react-router.md)

## useState

React hook som lägger till state i en functional component. Returnerar ett värde och en setter-funktion: `const [count, setCount] = useState(0)`. Läs mer: [State och events](03-state-events.md)

## Vite

Ett snabbt build tool för moderna webbprojekt. Vi använder Vite för att skapa och köra våra React-projekt. Läs mer: [Introduktion till React och JSX](01-introduktion-react-jsx.md)

## Zustand

Ett lättviktigt state management-bibliotek för React. Kräver inga providers eller context — bara en hook. Läs mer: [Zustand](08-zustand.md)
