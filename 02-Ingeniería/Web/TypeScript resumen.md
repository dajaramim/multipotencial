---

## markmap: colorFreezeLevel: 2

# TypeScript

## Variables y Tipos Primitivos

- Primitivos básicos
    
    - string — `const nombre: string = "Daniel"`
    - number — `const edad: number = 29`
    - boolean — `const activo: boolean = true`
    - bigint — `const n: bigint = 9007199254740991n`
    - symbol — `const s: symbol = Symbol("id")`
- Tipos especiales
    
    - any — desactiva el tipado, evitar
        - `let x: any = "hola"; x = 42` sin error
    - unknown — como any pero obliga a verificar antes de usar
        - `if (typeof x === "string") x.toUpperCase()`
    - never — valor que nunca ocurre
        - `function error(msg: string): never { throw new Error(msg) }`
    - void — función que no retorna nada
        - `function log(msg: string): void { console.log(msg) }`
- Inferencia de tipos
    
    - TS infiere sin anotación explícita
    - `const x = 42` TS infiere number
    - `const arr = [1, 2, 3]` infiere number[]
- const vs let
    
    - `let nombre = "Daniel"` tipo string amplio
    - `const nombre = "Daniel"` tipo literal "Daniel" estrecho
    - `const config = { env: "prod" } as const` env es "prod" no string
- null y undefined
    
    - Con strictNullChecks son tipos distintos
    - `let x: string | null = null` ok
    - `let x: string = null` error

## Funciones

- Declaración clásica
    
    - `function suma(a: number, b: number): number { return a + b }`
- Arrow function — más usada hoy
    
    - `const suma = (a: number, b: number): number => a + b`
    - Sin anotar retorno si TS lo infiere — `const doble = (n: number) => n * 2`
- Parámetros opcionales
    
    - `function saludar(nombre: string, titulo?: string) {}`
    - El parámetro opcional siempre va al final
- Parámetros con valor default
    
    - `function saludar(nombre = "mundo") { return "Hola " + nombre }`
- Rest params
    
    - `function sumar(...nums: number[]): number { return nums.reduce((a, b) => a + b, 0) }`
- Overloads — múltiples firmas para una misma función
    
    - `function format(x: string): string`
    - `function format(x: number): string`
    - `function format(x: any): string { return String(x) }`
- Funciones genéricas
    
    - `const identity = <T>(arg: T): T => arg`
    - `identity("hola")` tipo string
    - `identity(42)` tipo number
- Tipo de función como variable
    
    - `type Operacion = (a: number, b: number) => number`
    - `const multiplicar: Operacion = (a, b) => a * b`

## type vs interface

- type — más flexible, usar por defecto
    
    - Unión — `type ID = string | number`
    - Intersección — `type Admin = Usuario & { permisos: string[] }`
    - Alias de primitivo — `type Nombre = string`
    - Tupla — `type Punto = [number, number]`
    - Tipo condicional — `type EsString<T> = T extends string ? true : false`
    - Mapped type — `type Opcional<T> = { [K in keyof T]?: T[K] }`
- interface — para contratos y clases
    
    - `interface Usuario { nombre: string; edad: number }`
    - Extender — `interface Admin extends Usuario { permisos: string[] }`
    - Implementar — `class UserService implements IUserService {}`
    - Declaration merging — extender tipos externos
        - `interface Window { miProp: string }`
        - Segunda declaración se fusiona automáticamente
- Regla práctica
    
    - type para apps, lógica, uniones, genéricos complejos
    - interface para contratos de clases y librerías públicas

## Objetos

- Objeto literal tipado inline
    
    - `const p: { nombre: string; edad: number } = { nombre: "Daniel", edad: 29 }`
- Propiedad opcional
    
    - `type User = { nombre: string; apellido?: string }`
- Propiedad readonly
    
    - `type Config = { readonly host: string }`
    - `config.host = "otro"` error en compilación
- Excess property checking
    
    - Asignación directa falla si hay props extra
        - `const u: { nombre: string } = { nombre: "D", edad: 29 }` error
    - Via variable intermedia no falla
        - `const obj = { nombre: "D", edad: 29 }; const u: { nombre: string } = obj` ok
- Index signatures — claves dinámicas
    
    - `type Diccionario = { [clave: string]: number }`
    - `const d: Diccionario = { uno: 1, dos: 2 }`
- Record utility type
    
    - `const d: Record<string, number> = { uno: 1, dos: 2 }`
    - `const roles: Record<"admin" | "user", boolean> = { admin: true, user: false }`

## Genericos

- Función genérica básica
    
    - `const primero = <T>(arr: T[]): T => arr[0]`
    - `primero([1, 2, 3])` tipo number
    - `primero(["a", "b"])` tipo string
- Constraints con extends
    
    - `function longitud<T extends { length: number }>(x: T): number { return x.length }`
    - Acepta strings y arrays pero no numbers
- Múltiples parámetros
    
    - `function get<T, K extends keyof T>(obj: T, key: K): T[K] { return obj[key] }`
    - `get({ nombre: "D", edad: 29 }, "nombre")` tipo string
- Default type
    
    - `type Respuesta<T = string> = { data: T; error: null | string }`
- Utility types built-in
    
    - Partial — todas las props opcionales
        - `type UserOpcional = Partial<User>` resulta en `{ nombre?: string; edad?: number }`
    - Required — todas las props requeridas
    - Readonly — todas readonly
    - Pick — subconjunto de props
        - `type Solo = Pick<User, "nombre">` resulta en `{ nombre: string }`
    - Omit — excluir props
        - `type SinEdad = Omit<User, "edad">` resulta en `{ nombre: string }`
    - Exclude — excluir de unión
        - `Exclude<string | null | number, null>` resulta en `string | number`
    - Extract — extraer de unión
        - `Extract<string | number | boolean, string>` resulta en `string`
    - NonNullable — quita null y undefined
        - `NonNullable<string | null>` resulta en `string`
    - ReturnType — tipo que retorna una función
        - `ReturnType<typeof suma>` resulta en `number`
    - Parameters — tipos de los parámetros
        - `Parameters<typeof suma>` resulta en `[number, number]`
    - Awaited — tipo resuelto de una Promise
        - `Awaited<Promise<string>>` resulta en `string`

## Uniones e Intersecciones

- Unión — puede ser uno u otro
    
    - `type ID = string | number`
    - `function print(id: string | number) { console.log(id) }`
- Union discriminada — narrowing seguro con propiedad literal común
    
    - `type Circulo = { tipo: "circulo"; radio: number }`
    - `type Cuadrado = { tipo: "cuadrado"; lado: number }`
    - `type Figura = Circulo | Cuadrado`
    - `if (f.tipo === "circulo") return Math.PI * f.radio ** 2`
- Intersección — combina dos tipos
    
    - `type AdminUser = User & { permisos: string[] }`
- Type narrowing — reducir el tipo dentro de un bloque
    
    - typeof — `if (typeof x === "string") x.toUpperCase()`
    - instanceof — `if (x instanceof Date) x.getFullYear()`
    - in — `if ("nombre" in obj) obj.nombre`

## Clases

- Modificadores de acceso
    
    - public — accesible desde cualquier lugar, es el default
    - private — solo dentro de la clase
    - protected — clase y subclases
- Constructor shorthand — declara y asigna en un paso
    
    - `constructor(private nombre: string, public readonly id: number) {}`
- readonly — asignable solo en constructor
    
    - `readonly id: number`
- abstract — clase base que no se puede instanciar
    
    - `abstract class Animal { abstract hablar(): string }`
    - `class Perro extends Animal { hablar() { return "Guau" } }`
- implements — clase que cumple un contrato de interface
    
    - `interface Serializable { serialize(): string }`
    - `class User implements Serializable { serialize() { return JSON.stringify(this) } }`
- extends — herencia
    
    - `class Admin extends Usuario { constructor(...args) { super(...args) } }`
- Getters y setters
    
    - `get valor() { return this._valor }`
    - `set valor(v: number) { if (v >= 0) this._valor = v }`
- Static members — pertenecen a la clase no a instancias
    
    - `static contadorInstancias = 0`
    - `Usuario.contadorInstancias++`

## Enums

- Numeric enum — evitar, ambiguo en runtime
    
    - `enum Direccion { Arriba, Abajo }` Arriba=0, Abajo=1
- String enum — preferido si usas enums
    
    - `enum Estado { Activo = "ACTIVO", Inactivo = "INACTIVO" }`
    - `const e: Estado = Estado.Activo` vale "ACTIVO"
- Const enum — se compila a literales, sin objeto en runtime
    
    - `const enum Rol { Admin = "ADMIN", User = "USER" }`
- Alternativa moderna recomendada — union de literales
    
    - `type Estado = "activo" | "inactivo" | "pendiente"`
    - Más simple, sin overhead, totalmente type-safe

## Tipos Avanzados

- Tipos condicionales
    
    - `type EsArray<T> = T extends any[] ? true : false`
    - `EsArray<string[]>` da true / `EsArray<string>` da false
- infer — extraer un tipo dentro de condicional
    
    - `type ElementoDeArray<T> = T extends (infer E)[] ? E : never`
    - `ElementoDeArray<string[]>` da string
- Mapped types — transformar cada propiedad de un tipo
    
    - `type Nullable<T> = { [K in keyof T]: T[K] | null }`
    - `Nullable<User>` da `{ nombre: string | null; edad: number | null }`
- Template literal types — tipos con strings dinámicos
    
    - Sintaxis: backtick con interpolacion igual que template strings pero en tipos
    - EventName es cualquier string que empiece con "on"
    - `Getter<"nombre">` da "getNombre" usando Capitalize
- Recursive types
    
    - `type JSON = string | number | boolean | null | JSON[] | { [key: string]: JSON }`

## Modulos

- Named exports — preferidos
    
    - `export const suma = ...` se importa con `import { suma } from "./utils"`
- Default export
    
    - `export default class App {}` se importa con `import App from "./App"`
- export type e import type — solo tipos, sin código en runtime
    
    - `export type { User }` se importa con `import type { User } from "./types"`
    - Útil para evitar imports circulares y optimizar bundles
- Ambient declarations .d.ts — declarar tipos de librerías sin tipos
    
    - `declare module "mi-lib" { export function fn(): void }`
- Module augmentation — extender tipos de librerías externas
    
    - `declare module "express" { interface Request { usuario?: User } }`

## Type Assertions y Guards

- as — forzar un tipo, usar con cuidado
    
    - `const input = document.getElementById("nombre") as HTMLInputElement`
- Non-null assertion ! — decirle a TS que no es null
    
    - `const val = mapa.get("key")!` asumes que existe
- satisfies — TS 4.9, valida sin widening del tipo
    
    - `const config = { host: "localhost", port: 3000 } satisfies Record<string, string | number>`
    - config.host sigue siendo string no string | number
- User-defined type guard — función que afina el tipo
    
    - `function esString(x: unknown): x is string { return typeof x === "string" }`
    - `if (esString(valor)) valor.toUpperCase()` TS sabe que es string
- as const — convierte a tipos literales readonly
    
    - `const roles = ["admin", "user"] as const`
    - Tipo es `readonly ["admin", "user"]` no `string[]`

## Async y Await

- Función async siempre retorna Promise
    
    - `async function getData(): Promise<string> { return "hola" }`
- Tipar el resultado de fetch
    
    - `const res = await fetch("/api/users/1")`
    - `const user = await res.json() as User`
- Promise.all — tipos inferidos automáticamente
    
    - `const [usuario, posts] = await Promise.all([getUser(1), getPosts(1)])`
- Error handling — catch no tiene tipo, verificar con instanceof
    
    - `try { await getData() } catch (e) { if (e instanceof Error) console.log(e.message) }`
- Awaited — extraer el tipo resuelto
    
    - `Awaited<Promise<string>>` da string
    - `Awaited<Promise<Promise<number>>>` da number

## Decoradores

- Requieren experimentalDecorators true en tsconfig
    
- Muy usados en NestJS y Angular
    
- Class decorator — modifica o reemplaza la clase
    
    - `function Sellada(constructor: Function) { Object.seal(constructor) }`
    - `@Sellada class MiClase {}`
- Method decorator — envuelve un método
    
    - Recibe target, propertyKey, descriptor
    - Usado para logging, validación, caché
- Property decorator
    
    - Recibe target y propertyKey
- Parameter decorator
    
    - Recibe target, propertyKey, parameterIndex
    - Base de @Body() y @Param() en NestJS

## Configuracion tsconfig

- strict true — activa todas las verificaciones, usar siempre
- strictNullChecks true — null y undefined son tipos distintos
- noImplicitAny true — prohíbe any implícito
- target ES2020 — versión de JS de salida
- module ESNext — sistema de módulos
- moduleResolution Bundler — resolución moderna para Vite y similares
- paths — aliases de imports
    - "@/_" apunta a "./src/_" para usar `import { fn } from "@/utils"`
- lib ES2020 DOM — librerías de tipos incluidas
- esModuleInterop true — compatibilidad con módulos CommonJS
- skipLibCheck true — ignora errores en .d.ts de node_modules

## Novedades Modernas

- satisfies — TS 4.9, validar forma sin perder tipo literal, ver Type Assertions
    
- const type parameters — TS 5.0, inferir como literal dentro de genérico
    
    - `function fn<const T>(x: T): T { return x }`
    - `fn(["a", "b"])` tipo es `["a", "b"]` no `string[]`
- Variadic tuple types — TS 4.0, spreads en tuplas
    
    - `type Concat<A extends any[], B extends any[]> = [...A, ...B]`
    - `Concat<[1, 2], [3, 4]>` da `[1, 2, 3, 4]`
- Template literal types — TS 4.1, ver sección Tipos Avanzados
    
- using y await using — TS 5.2, resource management automático
    
    - `using conn = getConn()` llama dispose al salir del bloque
    - Útil para conexiones a DB, file handles, locks