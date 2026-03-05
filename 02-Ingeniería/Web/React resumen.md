# React + TypeScript

## Componentes

- Functional component — forma estándar hoy
    
    - `const App = (): JSX.Element => <div>Hola</div>`
    - O sin anotar retorno (TS lo infiere): `const App = () => <div>Hola</div>`
    - `React.FC` — evitar, oculta el tipo de retorno y tiene quirks
        - `const App: React.FC = () => <div/>` → no recomendado
- Tipar props con `type`
    
    - `type Props = { nombre: string; edad: number }`
    - `const Usuario = ({ nombre, edad }: Props) => <p>{nombre}</p>`
- Props opcionales
    
    - `type Props = { nombre: string; subtitulo?: string }`
- Props con valor default
    
    - `const Btn = ({ texto = "Click" }: { texto?: string }) => <button>{texto}</button>`
- `children` — tipar contenido anidado
    
    - `type Props = { children: React.ReactNode }` → cualquier cosa renderizable
    - `type Props = { children: React.ReactElement }` → solo un elemento JSX
    - `type Props = { children: string }` → solo texto
- Extender props de elementos HTML nativos
    
    - `type Props = React.ButtonHTMLAttributes<HTMLButtonElement> & { variante: "primary" | "danger" }`
    - El componente hereda todos los atributos del botón nativo (`onClick`, `disabled`, etc.)
- `React.ComponentProps<T>` — extraer props de un componente existente
    
    - `type MisProps = React.ComponentProps<typeof MiComponente>`

---

## Hooks

### useState

- Tipo inferido automáticamente
    
    - `const [count, setCount] = useState(0)` → tipo `number`
    - `const [nombre, setNombre] = useState("")` → tipo `string`
- Tipo explícito cuando el inicial es null o ambiguo
    
    - `const [user, setUser] = useState<User | null>(null)`
    - `const [items, setItems] = useState<string[]>([])`
- Actualizar con función (cuando depende del estado previo)
    
    - `setCount(prev => prev + 1)`

### useEffect

- Sin tipo especial, pero el callback no puede ser async directo
    
    - `useEffect(() => { fetchData() }, [id])` → ok
    - `useEffect(async () => { ... }, [])` → evitar, usar función interna
- Cleanup — retornar función de limpieza
    
    - `useEffect(() => { const id = setInterval(...); return () => clearInterval(id) }, [])`
- Dependencias — TS no valida el array, ESLint sí
    
    - Usar plugin `eslint-plugin-react-hooks` para validar deps

### useRef

- Ref a elemento DOM — inicializar con `null`
    
    - `const ref = useRef<HTMLInputElement>(null)`
    - `ref.current?.focus()` → acceso seguro con optional chaining
- Ref como valor mutable (sin re-render)
    
    - `const contador = useRef<number>(0)`
    - `contador.current++` → no dispara re-render

### useContext

- Crear contexto con tipo
    
    - `const TemaCtx = createContext<"claro" | "oscuro">("claro")`
    - `const tema = useContext(TemaCtx)` → tipo `"claro" | "oscuro"`
- Contexto con objeto complejo
    
    - `type AuthCtx = { user: User | null; logout: () => void }`
    - `const AuthContext = createContext<AuthCtx | null>(null)`
    - En el consumer: `const auth = useContext(AuthContext)!` o verificar null

### useReducer

- Tipar estado y acciones con union discriminada
    - `type Estado = { count: number; loading: boolean }`
    - `type Accion = { type: "incrementar" } | { type: "setLoading"; payload: boolean }`
    - `function reducer(estado: Estado, accion: Accion): Estado { ... }`
    - `const [state, dispatch] = useReducer(reducer, { count: 0, loading: false })`
    - `dispatch({ type: "setLoading", payload: true })`

### useMemo / useCallback

- `useMemo` — memorizar valor calculado
    
    - `const total = useMemo(() => items.reduce((a, b) => a + b, 0), [items])`
    - Tipo inferido del retorno de la función
- `useCallback` — memorizar función (útil para pasar como prop)
    
    - `const handleClick = useCallback((id: number) => deleteItem(id), [deleteItem])`
    - Tipo inferido automáticamente

### useId / useTransition / useDeferredValue (modernos)

- `useId` — generar id único accesible
    
    - `const id = useId()` → tipo `string`
- `useTransition` — marcar updates como no urgentes
    
    - `const [isPending, startTransition] = useTransition()`
    - `isPending` → `boolean` / `startTransition(() => setState(...))`
- `useDeferredValue` — diferir re-render de un valor
    
    - `const deferred = useDeferredValue(busqueda)` → mismo tipo que `busqueda`

---

## Eventos

- Tipos de eventos más comunes
    
    - Input: `React.ChangeEvent<HTMLInputElement>`
        - `const handleChange = (e: React.ChangeEvent<HTMLInputElement>) => setValue(e.target.value)`
    - Click: `React.MouseEvent<HTMLButtonElement>`
        - `const handleClick = (e: React.MouseEvent<HTMLButtonElement>) => e.preventDefault()`
    - Submit: `React.FormEvent<HTMLFormElement>`
        - `const handleSubmit = (e: React.FormEvent<HTMLFormElement>) => { e.preventDefault() }`
    - Teclado: `React.KeyboardEvent<HTMLInputElement>`
        - `if (e.key === "Enter") submit()`
    - Drag: `React.DragEvent<HTMLDivElement>`
- Tipar el handler como tipo separado
    
    - `type InputHandler = React.ChangeEventHandler<HTMLInputElement>`
    - `const handleChange: InputHandler = (e) => setValue(e.target.value)`

---

## Props Patterns

- Render props — pasar función que retorna JSX
    
    - `type Props = { render: (nombre: string) => React.ReactNode }`
    - `<Lista render={(item) => <p>{item}</p>} />`
- Componente polimórfico con `as` prop
    
    - `type Props<T extends React.ElementType> = { as?: T; children: React.ReactNode } & React.ComponentPropsWithoutRef<T>`
- Discriminated union props — props que cambian según variante
    
    - `type Props = { variante: "link"; href: string } | { variante: "boton"; onClick: () => void }`
- Forwarding refs — pasar ref al elemento interno
    
    - `const Input = React.forwardRef<HTMLInputElement, Props>((props, ref) => <input ref={ref} {...props} />)`
- `React.ComponentPropsWithoutRef<"button">` — props de elemento HTML sin ref
    
- `React.ComponentPropsWithRef<"input">` — props de elemento HTML con ref
    

---

## Genéricos en Componentes

- Componente genérico — cuando el tipo depende de los datos
    
    - `type Props<T> = { items: T[]; renderItem: (item: T) => React.ReactNode }`
    - `const Lista = <T,>({ items, renderItem }: Props<T>) => <ul>{items.map(renderItem)}</ul>`
    - La coma en `<T,>` evita confusión con JSX en archivos `.tsx`
- Ejemplo uso: `<Lista items={usuarios} renderItem={(u) => <li>{u.nombre}</li>} />`
    

---

## Custom Hooks

- Nombrar siempre con `use` al inicio
    
- Retornar tupla o objeto tipado
    
- Hook que retorna tupla
    
    - `function useToggle(inicial = false): [boolean, () => void]`
    - `const [abierto, toggleAbierto] = useToggle()`
- Hook que retorna objeto
    
    - `function useContador(inicial: number) { ... return { count, incrementar, decrementar } }`
- Hook con genérico
    
    - `function useLocalStorage<T>(key: string, inicial: T): [T, (val: T) => void]`
- Hook de fetch tipado
    
    - `function useFetch<T>(url: string): { data: T | null; loading: boolean; error: string | null }`

---

## Context + Reducer Pattern (estado global)

- Patrón completo para estado global sin librería externa
    - Definir tipo de estado: `type Estado = { user: User | null; tema: "claro" | "oscuro" }`
    - Definir acciones con union discriminada
    - Crear reducer puro tipado
    - Crear contexto con el estado y dispatch
    - Exportar hook personalizado: `export const useApp = () => useContext(AppContext)!`

---

## JSX & Tipos de Retorno

- `JSX.Element` — un solo elemento JSX
- `React.ReactElement` — equivalente a JSX.Element
- `React.ReactNode` — todo lo renderizable (string, number, null, array, JSX)
- `React.ReactFragment` — fragmento `<></>`
- `null` — componente que no renderiza nada
- Retorno preferido en componentes: dejar que TS infiera, o usar `JSX.Element`

---

## Tipos de Utilidad de React

- `React.ElementType` — cualquier componente o tag HTML (`"div"`, `typeof MiComp`)
- `React.ComponentType<P>` — componente funcional o de clase con props P
- `React.FC<P>` — functional component (evitar en código nuevo)
- `React.PropsWithChildren<P>` — agrega `children?: ReactNode` a tus props
    - `type Props = React.PropsWithChildren<{ titulo: string }>`
- `React.CSSProperties` — tipo para estilos inline
    - `const estilo: React.CSSProperties = { color: "red", fontSize: 16 }`
- `React.HTMLAttributes<HTMLElement>` — atributos HTML genéricos
- `React.AriaAttributes` — atributos de accesibilidad

---

## Lazy & Suspense

- Lazy loading de componentes
    - `const Dashboard = React.lazy(() => import("./Dashboard"))`
    - `<Suspense fallback={<Spinner />}><Dashboard /></Suspense>`
    - El import dinámico debe exportar default

---

## Error Boundaries

- Solo se pueden implementar como clases (aún no hay hook equivalente)
    - `class ErrorBoundary extends React.Component<Props, { hasError: boolean }>`
    - `static getDerivedStateFromError(error: Error) { return { hasError: true } }`
    - `componentDidCatch(error: Error, info: React.ErrorInfo) { logError(error, info) }`

---

## Configuración TSConfig para React

- `"jsx": "react-jsx"` — no necesita importar React en cada archivo (React 17+)
- `"jsx": "preserve"` — para bundlers que transforman JSX (Vite, Next.js)
- Archivos `.tsx` — componentes con JSX
- Archivos `.ts` — lógica pura sin JSX (hooks, utils, tipos)
- `"lib": ["ES2020", "DOM"]` — necesario para tipos del browser
- `"strict": true` — siempre activado